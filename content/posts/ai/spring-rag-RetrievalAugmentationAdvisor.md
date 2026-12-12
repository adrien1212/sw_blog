+++
title = "Create RAG with Spring AI - Modular RAG with RetrievalAugmentationAdvisor"
series = ["Spring AI"]
date = "2026-12-08"
+++


{{< notice tip >}} 
GitHub project (modular-rag branch) : [https://github.com/adrien1212/RAG-springai-poc/tree/modular-rag](https://github.com/adrien1212/RAG-springai-poc/tree/modular-rag)
{{< /notice >}} 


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

This setup works well for the first question of a conversation, but it breaks down on follow-up questions. Fixing it means changing how the retrieval works, and `QuestionAnswerAdvisor` does not let us do that. In this article, we replace it with `RetrievalAugmentationAdvisor`, a **modular** RAG advisor: the RAG flow is split into steps, and each step is a component we can replace, extend or observe on its own.

## Why a modular RAG matters

### The problem: a single block

`QuestionAnswerAdvisor` is a single block. You can only change its settings (`topK`, threshold, prompt). How it searches, what it searches with, and what it does with the results are fixed inside.

```text
question ──▶ [ QuestionAnswerAdvisor: search + prompt ] ──▶ LLM
                  (only settings are adjustable)
```

Our conversations show the limit of this design. `QuestionAnswerAdvisor` runs the similarity search on the **last user message only**. The history loaded by the memory advisor goes to the LLM, but it is never used by the retriever.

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

What we need is to turn the follow-up into a standalone question before the search, for example `"What is the vacation policy for part-time employees?"`. This is called **query rewriting** (or query compression). With a single block, there is no place to insert this step.

### The solution: a chain of slots

`RetrievalAugmentationAdvisor` is a chain of slots, each defined by an interface. Any class that implements the interface can go in the slot. Here is the full chain, with what we put in each slot in this article:

```text
question ─▶ [QueryTransformer]* ─▶ [QueryExpander] ─▶ [DocumentRetriever] ─▶ [DocumentJoiner] ─▶ [DocumentPostProcessor]* ─▶ [QueryAugmenter] ─▶ LLM
             Compression ✔          (empty)           VectorStore + log ✔   (default)           Top 3 ✔                   Contextual ✔

* = a list: you can chain several.
```

The `QueryExpander` turns one query into several, and the `DocumentJoiner` merges the documents retrieved for each of them (by default, `ConcatenationDocumentJoiner` simply concatenates them and removes duplicates). We do not use them in this article.

### The benefits

**1. Replace one piece without breaking the rest.** Adding hybrid search (vector + full-text), for example, means writing one class that implements `DocumentRetriever` and putting it in place of `VectorStoreDocumentRetriever`. The query rewriting and the prompt stay the same, because each piece only knows the interface of its neighbours.

**2. Add a stage gradually.** Query rewriting can be added without touching the search or the prompt. A post-processing step is just one more line: `.documentPostProcessors(...)`. Each improvement is small and separate, so it is easy to undo if it does not help.

**3. Observe and debug each stage.** Below, we wrap the retriever in a logging lambda. This only works because `DocumentRetriever` is an interface we can wrap. It shows what comes in (the rewritten question) and what goes out (chunks and scores) at one precise point. When an answer is wrong, these logs tell you whether the problem comes from retrieval or from generation.

**4. Evaluate each stage separately.** You can measure retrieval alone ("is the expected chunk in the results?") without calling the LLM, then measure generation separately. A bad score then points to the stage to fix.

**5. Use a different model per piece.** The rewriting step uses its own `ChatClient.Builder`. It can use a small, fast model at temperature 0, while the answer uses a bigger one.

**6. Go beyond a straight line.** The [Modular RAG paper](https://arxiv.org/abs/2407.21059) argues that modern RAG is not just "search then generate": a pipeline can route a question to different sources, run several searches and merge the results. In Spring AI, `QueryExpander` (several queries) and `DocumentJoiner` (merging) already make this possible. You could, for example, plug a second retriever on another data source and merge its results with the ones from pgvector.

## The 4 steps of RetrievalAugmentationAdvisor

[`RetrievalAugmentationAdvisor`](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html#_retrievalaugmentationadvisor) lives in its own module:

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-rag</artifactId>
</dependency>
```

It groups its slots into four steps:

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

We now build one component per step. All the snippets below live inside the `defaultChatClient` bean method, and we put them together in the last subsection.

### 1. Pre-retrieval: the query transformer

For our use case, the interesting piece is the `CompressionQueryTransformer`: it sends the conversation history and the follow-up question to an LLM and asks it to produce a standalone query. That standalone query is then used for the similarity search.

```java
// Clone the builder BEFORE adding advisors: the rewrite client must stay "bare"
ChatClient.Builder rewriteBuilder = builder.clone();

QueryTransformer queryTransformer = CompressionQueryTransformer.builder()
        .chatClientBuilder(rewriteBuilder)
        .build();
```

`CompressionQueryTransformer` needs its own `ChatClient.Builder` to call the LLM. We use `builder.clone()` **before** calling `defaultAdvisors(...)` on the original builder, for a good reason: if the rewrite client had the same advisors, the rewrite call would itself go through the memory advisor (polluting the conversation history with internal prompts) and through the RAG advisor (triggering a new rewrite, and so on).

The transformer needs the history to do its job. It gets it from the prompt: `MessageChatMemoryAdvisor` has a higher precedence than `RetrievalAugmentationAdvisor`, so by the time the RAG advisor runs, the history has already been added to the request.

{{< notice tip >}}
The rewrite is an extra LLM call for every question. Since it is a simple task, you can configure the cloned builder with a cheaper model and a low temperature, for example `rewriteBuilder.defaultOptions(...)`, so the rewriting stays fast and deterministic.
{{< /notice >}}

### 2. Retrieval: the document retriever

The retriever searches pgvector with the rewritten question. To make this step visible, we wrap it in a small logging retriever.

```java
// The real retriever: vector search in pgvector
DocumentRetriever vectorRetriever = VectorStoreDocumentRetriever.builder()
        .vectorStore(vectorStore)
        .topK(5)
        .similarityThreshold(0.5)
        .build();

// Wrapper: delegates to the real one, then logs what came back
DocumentRetriever loggingRetriever = query -> {
    List<Document> docs = vectorRetriever.retrieve(query);
    log.info("Rewritten query: {} -> {} chunk(s)", query.text(), docs.size());
    docs.forEach(d -> log.info("  score={} {}", d.getScore(),
            d.getText().substring(0, Math.min(80, d.getText().length())).replace('\n', ' ')));
    return docs;
};
```

`VectorStoreDocumentRetriever` takes the same `topK` and `similarityThreshold` settings as the `SearchRequest` we used with `QuestionAnswerAdvisor`, so the search behaviour is unchanged. The only difference is the query it receives.

`DocumentRetriever` is a functional interface (`List<Document> retrieve(Query query)`), so we can wrap the real retriever in a lambda. Since query transformers run **before** retrieval, `query.text()` in the wrapper is the rewritten query, not the user's original question. This log is the easiest way to check that the rewriting works.

### 3. Post-retrieval: the document post-processor

The retriever returns up to 5 chunks above the threshold. Before building the prompt, we can clean up this list. Here we keep only the 3 best-scored chunks, so the prompt stays short and focused.

```java
DocumentPostProcessor keepTop3 = (query, documents) -> documents.stream()
        .sorted(Comparator.comparing(Document::getScore, Comparator.reverseOrder()))
        .limit(3)
        .toList();
```

`DocumentPostProcessor` is also a functional interface (`List<Document> process(Query query, List<Document> documents)`). This simple lambda is a placeholder for the real thing: a reranker, for example, would call a dedicated model to score each chunk against the query, and keep the best ones. Swapping one for the other does not change anything else in the pipeline.

### 4. Generation: the query augmenter

The last step builds the prompt sent to the LLM, from the retrieved chunks and the user's question.

```java
QueryAugmenter queryAugmenter = ContextualQueryAugmenter.builder()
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
        .build();
```

`ContextualQueryAugmenter` plays the role of the `promptTemplate` from `QuestionAnswerAdvisor`. Be careful when migrating: the placeholders are not the same.

| Advisor | Context placeholder | Question placeholder |
|---|---|---|
| `QuestionAnswerAdvisor` | `{question_answer_context}` | `{query}` |
| `ContextualQueryAugmenter` | `{context}` | `{query}` |

`emptyContextPromptTemplate` is used when the retriever returns no document. Note that it is not the answer returned to the user: it **replaces the prompt** sent to the LLM. It should therefore be written as an instruction to the model ("tell the user that..."), not as the final answer itself. By default, `ContextualQueryAugmenter` does not allow an empty context (`allowEmptyContext(false)`), which prevents the model from answering from its own knowledge when nothing relevant was found.

### Putting it all together

We now plug the four components into `RetrievalAugmentationAdvisor`, and replace `QuestionAnswerAdvisor` in the `ChatClient` bean.

```java
@Bean
ChatClient defaultChatClient(ChatClient.Builder builder, VectorStore vectorStore, ChatMemory chatMemory) {
    // Clone the builder BEFORE adding advisors: the rewrite client must stay "bare"
    ChatClient.Builder rewriteBuilder = builder.clone();

    // 1. Pre-retrieval: turn the follow-up into a standalone question
    QueryTransformer queryTransformer = CompressionQueryTransformer.builder()
            .chatClientBuilder(rewriteBuilder)
            .build();

    // 2. Retrieval: search pgvector with the rewritten question, and log the results
    DocumentRetriever vectorRetriever = VectorStoreDocumentRetriever.builder()
            .vectorStore(vectorStore)
            .topK(5)
            .similarityThreshold(0.5)
            .build();

    DocumentRetriever loggingRetriever = query -> {
        List<Document> docs = vectorRetriever.retrieve(query);
        log.info("Rewritten query: {} -> {} chunk(s)", query.text(), docs.size());
        docs.forEach(d -> log.info("  score={} {}", d.getScore(),
                d.getText().substring(0, Math.min(80, d.getText().length())).replace('\n', ' ')));
        return docs;
    };

    // 3. Post-retrieval: keep the 3 best chunks
    DocumentPostProcessor keepTop3 = (query, documents) -> documents.stream()
            .sorted(Comparator.comparing(Document::getScore, Comparator.reverseOrder()))
            .limit(3)
            .toList();

    // 4. Generation: build the final prompt
    QueryAugmenter queryAugmenter = ContextualQueryAugmenter.builder()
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
            .build();

    return builder
            .defaultAdvisors(
                    MessageChatMemoryAdvisor.builder(chatMemory).build(),   // load history, save the raw question
                    RetrievalAugmentationAdvisor.builder()
                            .queryTransformers(queryTransformer)
                            .documentRetriever(loggingRetriever)
                            .documentPostProcessors(keepTop3)
                            .queryAugmenter(queryAugmenter)
                            .build()
            )
            .build();
}
```

Each step is now a named component, and the advisor itself is just the assembly. Changing one step means changing one variable.

At runtime, the two advisors and the components work together like this:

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
    RAG->>RAG: DocumentPostProcessor: keep the 3 best chunks
    RAG->>LLM: ContextualQueryAugmenter: history + context + question
    LLM-->>RAG: answer
    RAG-->>Memory: answer
{{</mermaid>}}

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

## Conclusion

`QuestionAnswerAdvisor` is a good starting point, but it is a single block: it searches the vector store with the raw user message, and there is no place to change that. This fails as soon as a follow-up question depends on the conversation.

`RetrievalAugmentationAdvisor` splits RAG into four steps (pre-retrieval, retrieval, post-retrieval and generation), each one filled by a component behind an interface. We used this to add a `CompressionQueryTransformer` that rewrites each follow-up into a standalone question, a logging wrapper around the retriever, and a post-processor that keeps the best chunks, without any of them knowing about the others.

The cost is one extra LLM call per question for the rewriting. In exchange, the pipeline is easy to extend: translating queries with `TranslationQueryTransformer`, generating several variants with `MultiQueryExpander`, plugging a hybrid retriever, or replacing our top-3 filter with a real reranker.
