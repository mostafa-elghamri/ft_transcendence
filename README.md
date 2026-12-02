# 🤖 AI Assistant Module — README

## Overview
A conversational AI assistant (RAG) added to the expense-splitting app. It answers questions about a group's expenses, balances, settlements, and members, grounded strictly in real database data — in Moroccan Darija, Arabic, French, or English.

---

## Workflow (Pipeline)

**1. Request Entry — `chat.js`**
- Protected route with session auth + rate limiting (10 req/min per user).
- Validates the question, opens an SSE stream, and instantiates `RagEngine`.

**2. Data Loading — `dataSource.js`**
- Fetches the group, its members, the last 200 expenses, and the last 200 settlements (with access control).
- Converts entities into structured text documents (`user:`, `group:`, `balances:summary`, `expenses:summary`, `expense:<id>`, `settlement:<id>`).
- Computes balances per member from expenses and settlements.

**3. Caching — `cacheManager.js`**
- SHA-256 hashes document text to detect changes.
- Stores chunks and embedding vectors per group in local JSON files, reused when hashes are unchanged.

**4. Chunking — `chunker.js`**
- Splits each document into ~200-char chunks with 50-char overlap, preferring newline or sentence boundaries.

**5. Embeddings — `embeddingsClient.js`**
- Calls the Jina embeddings API in batches of 20.
- If no API key is configured, falls back to lexical-only retrieval.

**6. Indexing — `ragEngine.js`**
- `ensure()` builds the chunk + vector index, reusing cached data where possible.

**7. Retrieval — `retriever.js`**
- Scores chunks against the query embedding using cosine similarity.
- Filters out scores below 0.4 and returns the top 15.

**8. Prompt Construction — `promptBuilder.js`**
- Builds a strict prompt: answer only from context, never invent data, plain text only, match the user's language.

**9. Generation — `llmClient.js`**
- Streams tokens from Groq's API with automatic fallback across 4 models.

**10. Response — `chat.js`**
- Sends `token` events during streaming, then `sources`, then `done`.
