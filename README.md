# RAG Document Q&A

A NestJS and TypeScript backend for asking questions about a document collection and tracing answers back to their sources. The application uses Ollama for local inference and embeddings. The companion [React frontend](https://github.com/Oleksandr-Kazachkov-dev/RAG-front) lives in a separate repository.

## How it works

1. **Ingest.** Upload a document, extract its text, split it into chunks, and index embeddings in Qdrant.
2. **Retrieve.** Combine vector similarity and BM25 keyword search. Retrieval options include query expansion, reranking, and optional Neo4j context.
3. **Answer.** Generate an answer from the retrieved context. Clients can request a JSON response or read a server-sent event stream.
4. **Verify.** Citation tracking identifies the supporting context. The grounding policy rejects low-confidence answers, and offline evaluation tracks grounded rate, citation coverage, and answer score.

## Run the checks

Use Node.js 20 as configured in [GitHub Actions](.github/workflows/ci.yml).

```bash
npm ci
npm run test:ci
```

Good starting points in the code are the [document API](src/rag/presentation/controllers/rag-documents.controller.ts), the [grounding policy tests](test/answer-grounding.policy.test.js), and the [offline evaluation tests](test/golden-eval.harness.test.js).

## API and local services

From a fresh clone with Docker and Docker Compose v2 installed, run:

```bash
docker compose up --build -d
docker compose logs -f ollama-init api
```

On the first run, Ollama needs network access and enough disk space for the configured chat, embedding, and vision models. Compose waits for the model downloads and PostgreSQL readiness. The API container applies the [Prisma migrations](prisma/migrations) before starting NestJS.

The local API is available at `http://localhost:3000` and Swagger at `http://localhost:3000/api`. Compose publishes ports on loopback and allows requests from the companion Vite frontend on port 5173. This configuration is for local evaluation with synthetic documents.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health` | Check API availability |
| POST | `/rag/documents/upload` | Upload a document as multipart field `file` |
| POST | `/rag/documents/retrieve` | Inspect retrieval independently of generation |
| POST | `/rag/documents/ask` | Get a JSON answer |
| POST | `/rag/documents/ask/stream` | Stream the answer over SSE |

Once the API is running, try it with synthetic data:

```bash
printf '# Support hours\nSupport is open Monday to Friday, 09:00 to 17:00.\n' > support-hours.md

curl --fail-with-body -F 'file=@support-hours.md' \
  http://localhost:3000/rag/documents/upload

curl --fail-with-body -H 'Content-Type: application/json' \
  -d '{"question":"What are the support hours?","includeSources":true}' \
  http://localhost:3000/rag/documents/ask
```

If you configured `RAG_API_KEY`, send it in `X-API-Key` on document requests. Production requires both `RAG_API_KEY` and an explicit `ALLOWED_ORIGINS` setting.
