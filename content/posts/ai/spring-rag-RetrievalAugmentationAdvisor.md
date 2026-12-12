+++
title = "Create RAG with Spring AI - Modular RAG with RetrievalAugmentationAdvisor"
series = ["Spring AI"]
date = "2026-12-08"
+++

In the [previous article](../spring-rag-conversation), we added conversations to our RAG application: a `MessageChatMemoryAdvisor` loads the history of the conversation and passes it to the model along with each new question. Retrieval itself was still handled by `QuestionAnswerAdvisor`, introduced in the [first article](../spring-rag) of the series.

```java
@Bean
ChatClient defaultChatClient(ChatClient.Builder builder, VectorStore vectorStore, ChatMemory chatMemory) {
    return builder
        .defaultAdvisors(
            MessageChatMemoryAdvisor.builder(chatMemory).build(),
            QuestionAnswerAdvisor.builder(vectorStore)...build()
        )
        .build();
}
```

This setup works well for the first question of a conversation, but it breaks down on follow-up questions. In this article, we explain why and replace `QuestionAnswerAdvisor` with `RetrievalAugmentationAdvisor`, which lets us rewrite the question before searching the vector store.

## Problem with QuestionAnswerAdvisor

`QuestionAnswerAdvisor` runs the similarity search on the **last user message only**. The history loaded by the memory advisor goes to the LLM, but it is never used by the retriever.

In a conversation, people rarely repeat the full context of their question. Consider this exchange:

> **User:** What is the vacation policy for new employees?
>
> **Assistant:** New employees get 25 days of paid leave per year...
>
> **User:** And for part-time workers?

The second question makes sense to a human, and to the LLM, which sees the whole history. But the vector store only receives the text `"And for part-time workers?"`. That text says nothing about vacations, so the search either:

- returns chunks about part-time work in general, which are unrelated to the actual question, or
- returns nothing above the `0.5` similarity threshold.

Either way, the model gets the wrong context and, since our prompt tells it to answer **only** from that context, it replies that it does not know, even though the answer is in our documents.

What we need is to turn the follow-up into a standalone question before the search, for example `"What is the vacation policy for part-time employees?"`. This is called **query rewriting** (or query compression), and `QuestionAnswerAdvisor` does not support it.

## RetrievalAugmentationAdvisor

Spring AI provides a second, modular RAG advisor: [`RetrievalAugmentationAdvisor`](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html#_retrievalaugmentationadvisor). Instead of a single block doing everything, it splits the RAG flow into steps, and each step is a component you can replace:

| Step | Component | Role |
|---|---|---|
| Pre-retrieval | `QueryTransformer` | Rewrites the user query (compression, translation, rewriting...) |
| Retrieval | `DocumentRetriever` | Fetches the relevant documents, e.g. from a `VectorStore` |
| Post-retrieval | `DocumentPostProcessor` | Filters or reorders the retrieved documents (optional) |
| Generation | `QueryAugmenter` | Injects the documents into the prompt sent to the LLM |

Applied to our follow-up question, the flow looks like this:

```text
"And for part-time workers?"
        │
        ▼
┌───────────────────┐   PRE-RETRIEVAL: improve the question
│ rewrite / expand  │   → "What is the vacation policy for part-time employees?"
└───────────────────┘
        │
        ▼
┌───────────────────┐   RETRIEVAL: search
│ similarity search │   → 5 chunks with a score ≥ 0.5
└───────────────────┘
        │
        ▼
┌───────────────────┐   POST-RETRIEVAL: clean up the results
│ rerank / filter   │   → keep the 3 that really answer
└───────────────────┘
        │
        ▼
   GENERATION: prompt = rules + chunks + question → LLM
```

In this article we only fill the pre-retrieval, retrieval and generation steps. Post-retrieval is optional and stays empty for now.

It lives in its own module:

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-rag</artifactId>
</dependency>
```

For our use case, the interesting piece is the `CompressionQueryTransformer`: it sends the conversation history and the follow-up question to an LLM and asks it to produce a standalone query. That standalone query is then used for the similarity search.

{{<mermaid>}}
sequenceDiagram
    autonumber
    participant Memory as MessageChatMemoryAdvisor
    participant RAG as RetrievalAugmentationAdvisor
    participant Rewrite as LLM (rewrite)
    participant DB as PostgreSQL (vector_store)
    participant LLM as LLM (answer)

    Memory->>RAG: history + "And for part-time workers?"
    RAG->>Rewrite: CompressionQueryTransformer: history + question
    Rewrite-->>RAG: "What is the vacation policy for part-time employees?"
    RAG->>DB: similarity search with the rewritten query
    DB-->>RAG: relevant chunks
    RAG->>LLM: ContextualQueryAugmenter: history + context + question
    LLM-->>RAG: answer
    RAG-->>Memory: answer
{{</mermaid>}}

## Configuration

We now replace `QuestionAnswerAdvisor` in the `ChatClient` bean. To make each step visible, the document retriever is built separately and wrapped in a small logging retriever.

```java
@Bean
ChatClient defaultChatClient(ChatClient.Builder builder, VectorStore vectorStore, ChatMemory chatMemory) {
    // Clone the builder BEFORE adding advisors: the rewrite client must stay "bare"
    ChatClient.Builder rewriteBuilder = builder.clone();

    // 1. The real retriever: vector search in pgvector
    DocumentRetriever vectorRetriever = VectorStoreDocumentRetriever.builder()
            .vectorStore(vectorStore)
            .topK(5)
            .similarityThreshold(0.5)
            .build();

    // 2. Wrapper: delegates to the real one, then logs what came back
    DocumentRetriever loggingRetriever = query -> {
        List<Document> docs = vectorRetriever.retrieve(query);
        log.info("Rewritten query: {} -> {} chunk(s)", query.text(), docs.size());
        docs.forEach(d -> log.info("  score={} {}", d.getScore(),
                d.getText().substring(0, Math.min(80, d.getText().length())).replace('\n', ' ')));
        return docs;
    };

    return builder
            .defaultAdvisors(
                    MessageChatMemoryAdvisor.builder(chatMemory).build(),   // load history, save the raw question
                    RetrievalAugmentationAdvisor.builder()
                            // Pre-retrieval: turn the follow-up into a standalone question
                            .queryTransformers(CompressionQueryTransformer.builder()
                                    .chatClientBuilder(rewriteBuilder)
                                    .build())
                            // Retrieval: search pgvector with the rewritten question
                            .documentRetriever(loggingRetriever)
                            // Generation: build the final prompt
                            .queryAugmenter(ContextualQueryAugmenter.builder()
                                    .promptTemplate(new PromptTemplate("""
                                            Contexte:
                                            ---------------------
                                            {context}
                                            ---------------------

                                            Question: {query}

                                            Tu réponds UNIQUEMENT à partir du contexte fourni.
                                            Si le contexte ne contient pas la réponse, dis-le explicitement.
                                            Réponds en français."""))
                                    .emptyContextPromptTemplate(new PromptTemplate("""
                                            La question de l'utilisateur ne porte pas sur les documents disponibles.
                                            Indique-lui poliment que tu ne trouves pas la réponse dans les documents.
                                            Réponds en français."""))
                                    .build())
                            .build()
            )
            .build();
}
```

Let's go through each part.

### The retriever

`VectorStoreDocumentRetriever` takes the same `topK` and `similarityThreshold` settings as the `SearchRequest` we used with `QuestionAnswerAdvisor`, so the search behaviour is unchanged. The only difference is the query it receives.

`DocumentRetriever` is a functional interface (`List<Document> retrieve(Query query)`), so we can wrap the real retriever in a lambda. Since query transformers run **before** retrieval, `query.text()` in the wrapper is the rewritten query, not the user's original question. This log is the easiest way to check that the rewriting works.

### The query transformer

`CompressionQueryTransformer` needs its own `ChatClient.Builder` to call the LLM. We use `builder.clone()` **before** calling `defaultAdvisors(...)` on the original builder, for a good reason: if the rewrite client had the same advisors, the rewrite call would itself go through the memory advisor (polluting the conversation history with internal prompts) and through the RAG advisor (triggering a new rewrite, and so on).

The transformer needs the history to do its job. It gets it from the prompt: `MessageChatMemoryAdvisor` has a higher precedence than `RetrievalAugmentationAdvisor`, so by the time the RAG advisor runs, the history has already been added to the request.

{{< notice tip >}}
The rewrite is an extra LLM call for every question. Since it is a simple task, you can configure the cloned builder with a cheaper model and a low temperature, for example `rewriteBuilder.defaultOptions(...)`, so the rewriting stays fast and deterministic.
{{< /notice >}}

### The query augmenter

`ContextualQueryAugmenter` plays the role of the `promptTemplate` from `QuestionAnswerAdvisor`. Be careful when migrating: the placeholders are not the same.

| Advisor | Context placeholder | Question placeholder |
|---|---|---|
| `QuestionAnswerAdvisor` | `{question_answer_context}` | `{query}` |
| `ContextualQueryAugmenter` | `{context}` | `{query}` |

`emptyContextPromptTemplate` is used when the retriever returns no document. Note that it is not the answer returned to the user: it **replaces the prompt** sent to the LLM. It should therefore be written as an instruction to the model ("tell the user that..."), not as the final answer itself. By default, `ContextualQueryAugmenter` does not allow an empty context (`allowEmptyContext(false)`), which prevents the model from answering from its own knowledge when nothing relevant was found.

## Result

Let's replay the same exchange within one conversation, and look at the logs of our `loggingRetriever` after each question (illustrative output).

**Question 1:** `"What is the vacation policy for new employees?"`

The conversation is empty, so there is nothing to compress: the question is already standalone and reaches the vector store almost unchanged.

```text
Rewritten query: What is the vacation policy for new employees? -> 2 chunk(s)
  score=0.84 Vacation policy. All employees accrue paid leave from their first...
  score=0.71 New employees get 25 days of paid leave per year, starting from...
```

**Question 2:** `"And for part-time workers?"`

This time, the `CompressionQueryTransformer` receives the history and the follow-up question, and asks the LLM to combine them into a single standalone query:

```text
History:
  USER:      What is the vacation policy for new employees?
  ASSISTANT: New employees get 25 days of paid leave per year...
Follow-up:   And for part-time workers?
                     │
                     ▼
Standalone:  What is the vacation policy for part-time employees?
```

The subject of the conversation ("vacation policy") comes from the history, and the new criterion ("part-time workers") comes from the follow-up. The retriever logs show that the search ran on this rewritten query:

```text
Rewritten query: What is the vacation policy for part-time employees? -> 3 chunk(s)
  score=0.81 Part-time employees are entitled to paid leave in proportion to...
  score=0.74 Vacation policy. All employees accrue paid leave from their first...
  score=0.62 Requests for leave must be submitted at least two weeks before...
```

Without the transformer, the vector store would have received only `"And for part-time workers?"`. With it, the vector store receives a complete question, finds the relevant chunks, and the model can answer the follow-up correctly.

The rewritten query is used only for retrieval. The conversation history stored in `spring_ai_chat_memory` still contains the user's original questions, and the final prompt sent to the LLM uses the original question too (`{query}` in the template).

## Why a modular RAG matters

Fixing follow-up questions was our reason to switch, but the main benefit of `RetrievalAugmentationAdvisor` is more general: you can change one piece of the RAG without touching the others.

### One block vs a chain of slots

`QuestionAnswerAdvisor` is a single block. You can only change its settings (`topK`, threshold, prompt). How it searches, what it searches with, and what it does with the results are fixed inside.

```text
question ──▶ [ QuestionAnswerAdvisor: search + prompt ] ──▶ LLM
                  (only settings are adjustable)
```

`RetrievalAugmentationAdvisor` is a chain of slots, each defined by an interface. Any class that implements the interface can go in the slot. Here is the full chain, with what we put in each slot in this article:

```text
question ─▶ [QueryTransformer]* ─▶ [QueryExpander] ─▶ [DocumentRetriever] ─▶ [DocumentJoiner] ─▶ [DocumentPostProcessor]* ─▶ [QueryAugmenter] ─▶ LLM
             Compression ✔          (empty)           VectorStore + log ✔   (default)           (empty)                   Contextual ✔

* = a list: you can chain several.
```

The `QueryExpander` turns one query into several, and the `DocumentJoiner` merges the documents retrieved for each of them (by default, `ConcatenationDocumentJoiner` simply concatenates them and removes duplicates).

### The benefits

**1. Replace one piece without breaking the rest.** Adding hybrid search (vector + full-text), for example, means writing one class that implements `DocumentRetriever` and putting it in place of `VectorStoreDocumentRetriever`. The query rewriting and the prompt stay the same, because each piece only knows the interface of its neighbours.

**2. Add a stage gradually.** We added query rewriting without touching the search or the prompt. Reranking would just be one more line: `.documentPostProcessors(...)`. Each improvement is small and separate, so it is easy to undo if it does not help.

**3. Observe and debug each stage.** Our logging lambda only works because `DocumentRetriever` is an interface we can wrap. It shows what comes in (the rewritten question) and what goes out (chunks and scores) at one precise point. When an answer is wrong, these logs tell you whether the problem comes from retrieval or from generation.

**4. Evaluate each stage separately.** You can measure retrieval alone ("is the expected chunk in the results?") without calling the LLM, then measure generation separately. A bad score then points to the stage to fix.

**5. Use a different model per piece.** The rewriting uses its own `ChatClient.Builder` (the `clone()`). As mentioned in the tip above, it can use a small, fast model at temperature 0, while the answer uses a bigger one.

**6. Go beyond a straight line.** The [Modular RAG paper](https://arxiv.org/abs/2407.21059) argues that modern RAG is not just "search then generate": a pipeline can route a question to different sources, run several searches and merge the results. In Spring AI, `QueryExpander` (several queries) and `DocumentJoiner` (merging) already make this possible. You could, for example, plug a second retriever on another data source and merge its results with the ones from pgvector.

## Conclusion

`QuestionAnswerAdvisor` is a good starting point for single questions, but it searches the vector store with the raw user message, which fails as soon as a follow-up question depends on the conversation. `RetrievalAugmentationAdvisor` splits RAG into separate steps, and lets us add a `CompressionQueryTransformer` that rewrites each follow-up into a standalone question before retrieval.

The cost is one extra LLM call per question. In exchange, the advisor's modular design makes it easy to add other steps later: translating queries with `TranslationQueryTransformer`, generating several variants with `MultiQueryExpander`, or reranking results with a `DocumentPostProcessor`.
