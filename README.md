# README — AI Chat Module (Expense Splitting App)

## Overview
This module adds a conversational AI assistant to the expense-splitting app. It answers questions about a group's expenses, balances, settlements, and members in Moroccan Darija, Arabic, French, or English — grounded strictly in real data from the database.

---

## Workflow

**1. Request entry — `chat.js`**
- Express route `POST /api/chat/group/:groupId/stream`, protected by session auth and a rate limiter (10 req/min per user).
- Validates the question, opens an SSE stream, and instantiates `RagEngine`.

**2. Data loading — `dataSource.js`**
- Fetches the group, its members, the last 200 expenses, and the last 200 settlements from MongoDB (with access control).
- Converts each entity into a structured text document (`user:`, `group:`, `balances:summary`, `expenses:summary`, `expense:<id>`, `settlement:<id>`).
- Computes balances per member from expenses and settlements.

**3. Caching — `cacheManager.js`**
- SHA-256 hashes document text to detect changes.
- Stores chunks and embedding vectors per group in local JSON files, reused when hashes are unchanged.

**4. Chunking — `chunker.js`**
- Splits each document into ~200-char chunks with 50-char overlap, preferring newline or sentence boundaries.

**5. Embeddings — `embeddingsClient.js`**
- Calls the Jina embeddings API in batches of 20 to vectorize chunks.
- If no API key is configured, the engine falls back to lexical-only retrieval.

**6. Indexing — `ragEngine.js`**
- `ensure()` builds the chunk + vector index, reusing cached data where possible.

**7. Retrieval — `retriever.js`**
- Scores chunks against the query embedding using cosine similarity.
- Filters out scores below 0.4 and returns the top 15.

**8. Prompt construction — `promptBuilder.js`**
- Builds a strict system prompt: answer only from context, never invent data, plain text only, match user's language.

**9. Generation — `llmClient.js`**
- Streams tokens from Groq's API with automatic fallback across 4 models.
- Tokens are forwarded to the client live via SSE.

**10. Response — `chat.js`**
- Sends `token` events during streaming, then `sources`, then `done`.

---

## Key design choices
- **Grounded answers only** — the prompt forbids guessing; missing data is stated explicitly.
- **Streaming** — low latency, natural chat feel.
- **Caching by hash** — avoids re-embedding unchanged documents.
- **Graceful degradation** — works without embeddings; falls back to first chunks if retrieval yields nothing.
- **Multi-model fallback** — retries on 429/404 errors before failing.

---

## Files I own
| File | Role |
|---|---|
| `chat.js` | SSE endpoint, rate limiting |
| `ragEngine.js` | Orchestration (ensure → ask) |
| `dataSource.js` | DB → documents, balance calculation |
| `chunker.js` | Text splitting |
| `embeddingsClient.js` | Jina embeddings API |
| `retriever.js` | Cosine similarity search |
| `promptBuilder.js` | Prompt template |
| `llmClient.js` | Groq streaming client |
| `cacheManager.js` | Hash-based JSON cache |
