# langchainjs-postgres

[![Release Notes](https://img.shields.io/github/release/videoq-jp/langchainjs-postgres)](https://github.com/videoq-jp/langchainjs-postgres/releases)
[![CI](https://github.com/videoq-jp/langchainjs-postgres/actions/workflows/ci.yml/badge.svg)](https://github.com/videoq-jp/langchainjs-postgres/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Twitter](https://img.shields.io/twitter/url/https/twitter.com/langchainai.svg?style=social&label=Follow%20%40LangChainAI)](https://twitter.com/langchainai)
[![](https://dcbadge.vercel.app/api/server/6adMQxSpJS?compact=true&style=flat)](https://discord.gg/6adMQxSpJS)
[![Open Issues](https://img.shields.io/github/issues-raw/videoq-jp/langchainjs-postgres)](https://github.com/videoq-jp/langchainjs-postgres/issues)

The `@videoq-jp/langchainjs-postgres` package implements core LangChain abstractions using `Postgres`.
It is an **unofficial TypeScript port** of
[`langchain-postgres`](https://github.com/langchain-ai/langchain-postgres) for LangChain.js.
It is not affiliated with or endorsed by LangChain. For the official LangChain.js
Postgres integration, see [`@langchain/community`](https://www.npmjs.com/package/@langchain/community).

The package is released under the MIT license.

Feel free to use the abstraction as provided or else modify them / extend them as appropriate for your own application.

## Requirements

The package supports the [`pg`](https://www.npmjs.com/package/pg) (`node-postgres`) driver,
Node.js >=20 and Postgres with [pgvector](https://github.com/pgvector/pgvector).
`initVectorstoreTable` runs `CREATE EXTENSION IF NOT EXISTS vector` automatically.
Python’s `asyncpg` and `psycopg3` drivers are replaced by `pg` in this port.

## Installation

```bash
npm install @videoq-jp/langchainjs-postgres @langchain/core pg langsmith@0.10.9
```

ESM and CommonJS are supported with TypeScript declarations. Use `NodeNext` for
strict dependency checking. LangSmith 0.10.10/0.10.11 have incomplete declarations;
the command above selects 0.10.9. `Node16` dependency checks require `skipLibCheck`.
See [installation compatibility and pnpm/yarn commands](docs/TYPESCRIPT.md#installation).

## Vectorstore

> [!WARNING]
> In the Python package v0.0.14+, `PGVector` is deprecated. Please migrate to `PGVectorStore`
> for improved performance and manageability.
> This port retains the legacy schema; use
> [`migratePgvectorCollection`](docs/TYPESCRIPT.md#legacy-pgvector) to migrate in TypeScript.
> See the upstream Python [migration guide](https://github.com/langchain-ai/langchain-postgres/blob/main/examples/migrate_pgvector_to_pgvectorstore.ipynb) for details on how to migrate from `PGVector` to `PGVectorStore`.

### Documentation

- [Quickstart](#example) — TypeScript example below
- [Python quickstart](https://github.com/langchain-ai/langchain-postgres/blob/main/examples/pg_vectorstore.ipynb)
- [How-to](docs/TYPESCRIPT.md#metadata-filters) — TypeScript filters, indexes and database-side embeddings
- [Python how-to](https://github.com/langchain-ai/langchain-postgres/blob/main/examples/pg_vectorstore_how_to.ipynb)

> [!TIP]
> For developing, debugging, and deploying AI agents and LLM applications, see [LangSmith](https://docs.langchain.com/langsmith/home).

### Example

```typescript
import { Document } from "@langchain/core/documents";
import { SyntheticEmbeddings } from "@langchain/core/utils/testing";
import { PGEngine, PGVectorStore } from "@videoq-jp/langchainjs-postgres";

// Replace the connection string with your own Postgres connection string.
const CONNECTION_STRING =
  "postgresql://langchain:langchain@localhost:6024/langchain";
const engine = PGEngine.fromConnectionString(CONNECTION_STRING);

// Replace the synthetic test embeddings with your own embedding service.
const VECTOR_SIZE = 768;
const embedding = new SyntheticEmbeddings({ vectorSize: VECTOR_SIZE });
const TABLE_NAME = "my_doc_collection";

await engine.initVectorstoreTable(TABLE_NAME, VECTOR_SIZE);
const store = await PGVectorStore.initialize(engine, embedding, TABLE_NAME);

const docs = [
  new Document({ pageContent: "Apples and oranges" }),
  new Document({ pageContent: "Cars and airplanes" }),
  new Document({ pageContent: "Train" }),
];
await store.addDocuments(docs);

const query = "I'd like a fruit.";
const results = await store.similaritySearch(query);
console.log(results);
await engine.close();
```

> [!TIP]
> All methods in this TypeScript port are asynchronous. Python’s separate
> `PGVectorStore` / `AsyncPGVectorStore` classes are represented by one
> Promise-based `PGVectorStore`, without `a`-prefixed method names.

### Hybrid Search with PGVectorStore

With PGVectorStore you can use hybrid search for more comprehensive and relevant search results.

```typescript
import {
  HybridSearchConfig,
  reciprocalRankFusion,
} from "@videoq-jp/langchainjs-postgres";

// Use the same engine, embedding and TABLE_NAME as in the example above,
// before closing the engine.
const vectorStore = await PGVectorStore.initialize(
  engine,
  embedding,
  TABLE_NAME,
  {
    hybridSearchConfig: new HybridSearchConfig({
      fusionFunction: reciprocalRankFusion,
    }),
  },
);
await vectorStore.applyHybridSearchIndex();
const hybridDocs = await vectorStore.similaritySearch("products", 5);
```

For a detailed guide on how to use hybrid search, see the [TypeScript guide](docs/TYPESCRIPT.md#hybrid-search-with-pgvectorstore) and [upstream Python documentation](https://github.com/langchain-ai/langchain-postgres/blob/main/examples/pg_vectorstore_how_to.ipynb#hybrid-search-with-pgvectorstore).

## ChatMessageHistory

The chat message history abstraction helps to persist chat message history
in a postgres table.

PostgresChatMessageHistory is parameterized using a `tableName` and a `sessionId`.

The `tableName` is the name of the table in the database where
the chat messages will be stored.

The `sessionId` is a unique identifier for the chat session. It can be assigned
by the caller using `crypto.randomUUID()`.

```typescript
import {
  SystemMessage,
  AIMessage,
  HumanMessage,
} from "@langchain/core/messages";
import { PostgresChatMessageHistory } from "@videoq-jp/langchainjs-postgres";
import { Pool } from "pg";

// Fill in your Postgres connection string.
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

// Create the table schema (only needs to be done once).
const tableName = "chat_history";
await PostgresChatMessageHistory.createTables(pool, tableName);
const sessionId = crypto.randomUUID();

const chatHistory = new PostgresChatMessageHistory({
  tableName,
  sessionId,
  pool,
});
await chatHistory.addMessages([
  new SystemMessage("Meow"),
  new AIMessage("woof"),
  new HumanMessage("bark"),
]);
console.log(await chatHistory.getMessages());
await pool.end();
```

## Google Cloud Integrations

The following is upstream guidance for **Python** packages; these are separate
projects, not integrations bundled into this TypeScript package.

[Google Cloud](https://python.langchain.com/docs/integrations/providers/google/) provides Vector Store, Chat Message History, and Data Loader integrations for [AlloyDB](https://cloud.google.com/alloydb) and [Cloud SQL](https://cloud.google.com/sql) for PostgreSQL databases via the following PyPi packages:

- [`langchain-google-alloydb-pg`](https://github.com/googleapis/langchain-google-alloydb-pg-python)

- [`langchain-google-cloud-sql-pg`](https://github.com/googleapis/langchain-google-cloud-sql-pg-python)

Using the Google Cloud integrations provides the following benefits:

- **Enhanced Security**: Securely connect to Google Cloud databases utilizing IAM for authorization and database authentication without needing to manage SSL certificates, configure firewall rules, or enable authorized networks.
- **Simplified and Secure Connections:** Connect to Google Cloud databases effortlessly using the instance name instead of complex connection strings. The integrations creates a secure connection pool that can be easily shared across your application using the `engine` object.

| Vector Store              | Metadata filtering | Async support | Schema Flexibility | Improved metadata handling | Hybrid Search |
| ------------------------- | ------------------ | ------------- | ------------------ | -------------------------- | ------------- |
| Google AlloyDB            | ✓                  | ✓             | ✓                  | ✓                          | ✗             |
| Google Cloud SQL Postgres | ✓                  | ✓             | ✓                  | ✓                          | ✗             |

## TypeScript port notes

The [TypeScript guide](docs/TYPESCRIPT.md) preserves advanced usage, including
metadata filters, vector indexes, database-side embeddings and the SQL parameter
safety requirements, legacy migration, the complete export map and known gaps.
The translator supports only the comparators in LangChain.js’s structured-query
IR, and migration batches run sequentially; see [known gaps](docs/TYPESCRIPT.md#known-gaps-vs-upstream).

See [development and integration tests](docs/TYPESCRIPT.md#development),
[automatic releases](.github/releases.md),
[dependency automation](.github/dependency-automation.md) and
[upstream sync and Python release baseline](docs/TYPESCRIPT.md#staying-in-sync-with-upstream).
npm uses independent SemVer; the `0.3.2` reference is Python `0.0.19` at
`4b72d765c6d663f30db9823f7caac148adac0d58`. npm releases use OIDC Trusted Publishing.

The package is now `@videoq-jp/langchainjs-postgres`; replace previous
`@yukiharada1228/langchain-postgres` dependencies and imports with this name.
