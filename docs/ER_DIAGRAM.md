# GraphRAG — ER Diagram & Data Model Documentation

This document describes the data model used by the GraphRAG system across its
two storage backends:

1. **PostgreSQL** (with the `pgvector`, `uuid-ossp`, and `pg_trgm` extensions) —
   stores the raw documents, vector-indexed chunks, chat sessions, and
   conversation messages.
2. **Neo4j** (managed via the [Graphiti](https://github.com/getzep/graphiti)
   framework) — stores the temporal knowledge graph of episodes, entities, and
   relationships extracted from the ingested documents.

Both stores are populated by the ingestion pipeline (`ingestion/ingest.py`) and
queried at runtime by the agent (`agent/agent.py`) via `agent/db_utils.py`
(SQL) and `agent/graph_utils.py` (Cypher / Graphiti).

---

## 1. PostgreSQL — Relational Schema

### 1.1 ER Diagram

```mermaid
erDiagram
    DOCUMENTS ||--o{ CHUNKS : "has"
    SESSIONS  ||--o{ MESSAGES : "contains"

    DOCUMENTS {
        uuid        id PK "uuid_generate_v4()"
        text        title
        text        source
        text        content
        jsonb       metadata "default '{}'"
        timestamptz created_at
        timestamptz updated_at
    }

    CHUNKS {
        uuid        id PK "uuid_generate_v4()"
        uuid        document_id FK "REFERENCES documents(id) ON DELETE CASCADE"
        text        content
        vector      embedding "vector(1536) — pgvector"
        integer     chunk_index
        jsonb       metadata
        integer     token_count
        timestamptz created_at
    }

    SESSIONS {
        uuid        id PK "uuid_generate_v4()"
        text        user_id
        jsonb       metadata
        timestamptz created_at
        timestamptz updated_at
        timestamptz expires_at
    }

    MESSAGES {
        uuid        id PK "uuid_generate_v4()"
        uuid        session_id FK "REFERENCES sessions(id) ON DELETE CASCADE"
        text        role "CHECK IN ('user','assistant','system')"
        text        content
        jsonb       metadata
        timestamptz created_at
    }
```

### 1.2 Entities (Tables)

| Entity        | Purpose                                                                              | Source                |
| ------------- | ------------------------------------------------------------------------------------ | --------------------- |
| **documents** | Original ingested documents (e.g. ICMR clinical guidelines parsed from PDF/Markdown) | `sql/schema.sql:14`   |
| **chunks**    | Document chunks with 1536-dim OpenAI embeddings used for vector & hybrid retrieval   | `sql/schema.sql:27`   |
| **sessions**  | Chat sessions for conversation continuity between a user and the agent               | `sql/schema.sql:43`   |
| **messages**  | Individual user / assistant / system messages within a session                       | `sql/schema.sql:55`   |

### 1.3 Relationships (Cardinality)

| From        | To         | Cardinality | FK Column              | On Delete |
| ----------- | ---------- | ----------- | ---------------------- | --------- |
| documents   | chunks     | 1 — N       | `chunks.document_id`   | CASCADE   |
| sessions    | messages   | 1 — N       | `messages.session_id`  | CASCADE   |

### 1.4 Indexes

| Index                       | Table     | Columns / Method                             | Purpose                              |
| --------------------------- | --------- | -------------------------------------------- | ------------------------------------ |
| `idx_documents_metadata`    | documents | GIN(metadata)                                | JSONB metadata filters               |
| `idx_documents_created_at`  | documents | (created_at DESC)                            | Recency listing                      |
| `idx_chunks_embedding`      | chunks    | IVFFlat(embedding vector_cosine_ops)         | ANN vector search                    |
| `idx_chunks_document_id`    | chunks    | (document_id)                                | Join + retrieve all chunks of a doc  |
| `idx_chunks_chunk_index`    | chunks    | (document_id, chunk_index)                   | Ordered chunk reconstruction         |
| `idx_chunks_content_trgm`   | chunks    | GIN(content gin_trgm_ops)                    | Fuzzy text search                    |
| `idx_sessions_user_id`      | sessions  | (user_id)                                    | Per-user session lookup              |
| `idx_sessions_expires_at`   | sessions  | (expires_at)                                 | Expired-session cleanup              |
| `idx_messages_session_id`   | messages  | (session_id, created_at)                     | Ordered message history              |

### 1.5 Stored Functions, Triggers, and Views

| Object                         | Type     | Purpose                                                                                     |
| ------------------------------ | -------- | ------------------------------------------------------------------------------------------- |
| `match_chunks(...)`            | Function | Cosine-similarity vector search over `chunks` joined with `documents` (`schema.sql:66`)     |
| `hybrid_search(...)`           | Function | Combined vector + full-text (`tsvector`) ranking with weighted score (`schema.sql:99`)      |
| `get_document_chunks(doc_id)`  | Function | Returns all chunks of a document ordered by `chunk_index` (`schema.sql:163`)                |
| `update_updated_at_column()`   | Trigger fn | Maintains `updated_at` on `documents` and `sessions` row updates (`schema.sql:185`)       |
| `document_summaries`           | View     | Per-document chunk count, total tokens, avg tokens/chunk (`schema.sql:199`)                 |

### 1.6 PostgreSQL Extensions Used

| Extension     | Used For                                       |
| ------------- | ---------------------------------------------- |
| `vector`      | `vector(1536)` column type + ANN index         |
| `uuid-ossp`   | `uuid_generate_v4()` default for primary keys  |
| `pg_trgm`     | `gin_trgm_ops` index for fuzzy content search  |

---

## 2. Neo4j — Knowledge Graph Schema (via Graphiti)

The graph is constructed by `ingestion/graph_builder.py`, which feeds each
document chunk into Graphiti as an **episode**. Graphiti then uses an LLM to
extract **entities** and **relationships** from the episode text and persists
them as nodes and edges in Neo4j. Medical entities surfaced by the rule-based
extractor in `ingestion/medical_entities.py` (conditions, medications, tests,
organizations, symptoms, procedures, values) are the typical entity types that
end up in the graph.

### 2.1 Graph Schema Diagram

```mermaid
erDiagram
    EPISODIC ||--o{ MENTIONS : "from"
    ENTITY   ||--o{ MENTIONS : "to"
    ENTITY   ||--o{ RELATES_TO : "from"
    ENTITY   ||--o{ RELATES_TO : "to"
    COMMUNITY ||--o{ HAS_MEMBER : "from"
    ENTITY    ||--o{ HAS_MEMBER : "to"

    EPISODIC {
        uuid        uuid PK
        string      name "episode_id e.g. <source>_<chunk_index>_<ts>"
        string      source "EpisodeType.text"
        string      source_description "Document: <title> (Chunk: <index>)"
        text        content "chunk content (truncated to ~6000 chars)"
        timestamptz valid_at "reference_time of episode"
        timestamptz created_at
        vector      name_embedding
    }

    ENTITY {
        uuid        uuid PK
        string      name "extracted entity surface form"
        string[]    labels "e.g. Condition, Medication, Test, Organization, Symptom"
        text        summary "LLM-generated summary of the entity"
        vector      name_embedding "1536-dim OpenAI embedding"
        timestamptz created_at
    }

    COMMUNITY {
        uuid        uuid PK
        string      name "auto-generated cluster label"
        text        summary "LLM summary of the community"
        vector      name_embedding
        timestamptz created_at
    }

    MENTIONS {
        uuid        uuid PK
        timestamptz created_at
    }

    RELATES_TO {
        uuid        uuid PK
        text        fact "natural-language fact / edge label"
        vector      fact_embedding
        timestamptz valid_at "when fact became true"
        timestamptz invalid_at "when fact ceased (bi-temporal)"
        timestamptz created_at
        timestamptz expired_at
    }

    HAS_MEMBER {
        uuid        uuid PK
        timestamptz created_at
    }
```

> Note: Graphiti is schema-flexible. The node labels and edge types above
> reflect the standard Graphiti model used by this project; concrete entity
> sub-labels (e.g. `Condition`, `Medication`, `Test`) come from the LLM
> extraction guided by the rule-based vocabulary in
> `ingestion/medical_entities.py`.

### 2.2 Node Labels

| Label         | Purpose                                                                                          |
| ------------- | ------------------------------------------------------------------------------------------------ |
| **Episodic**  | A unit of source text ingested into the graph. One episode per document chunk.                   |
| **Entity**    | A named entity extracted from one or more episodes (Condition, Medication, Test, Org, etc.).     |
| **Community** | A Graphiti-clustered community of related entities (created by the community-build step).        |

### 2.3 Relationship Types

| Type           | From       | To       | Meaning                                                                                |
| -------------- | ---------- | -------- | -------------------------------------------------------------------------------------- |
| **MENTIONS**   | Episodic   | Entity   | The episode text mentions / references this entity                                     |
| **RELATES_TO** | Entity     | Entity   | A semantic relationship (LLM-extracted fact) between two entities, with bi-temporal validity (`valid_at` / `invalid_at`) |
| **HAS_MEMBER** | Community  | Entity   | The entity belongs to this community/cluster                                           |

### 2.4 Typical Medical Entity Sub-Categories

Surfaced by `ingestion/graph_builder.py` (`extract_entities_from_chunks`) and
the vocabulary in `ingestion/medical_entities.py`:

- **Condition** — e.g. *Type 2 diabetes*, *hypertension*, *CKD*
- **Medication** — e.g. *metformin*, *atorvastatin*, *ACE inhibitor*
- **Test** — e.g. *HbA1c*, *fundoscopy*, *ECG*
- **Organization** — e.g. *ICMR*, *WHO*, *ADA*
- **Symptom** — e.g. *polyuria*, *chest pain*
- **Procedure** — e.g. *insulin injection*, *angioplasty*
- **Value** — e.g. *HbA1c <7%*, *BP <140/90 mmHg*

### 2.5 Indexes & Constraints (Created by Graphiti)

`GraphitiClient.initialize()` calls `graphiti.build_indices_and_constraints()`
(`agent/graph_utils.py:110`), which provisions:

- Uniqueness constraints on `uuid` for all node labels.
- Range indexes on `name`, `created_at`, `valid_at`, `invalid_at`.
- Vector indexes on `name_embedding` (Entity, Community) and `fact_embedding`
  (RELATES_TO) for semantic search.

---

## 3. Cross-Store Linkage

The two databases are **logically linked but not physically referenced**:

```mermaid
flowchart LR
    subgraph Postgres["PostgreSQL (relational)"]
        D[(documents)]
        C[(chunks<br/>vector 1536)]
    end

    subgraph Neo4j["Neo4j (Graphiti)"]
        E((Episodic))
        EN((Entity))
        COM((Community))
    end

    D -- "1 : N" --> C
    C -- "ingested as" --> E
    E -- "MENTIONS" --> EN
    EN -- "RELATES_TO" --> EN
    COM -- "HAS_MEMBER" --> EN
```

The bridge between the two stores is encoded in the episode metadata produced
by `GraphBuilder.add_document_to_graph` (`ingestion/graph_builder.py:112`):

| Episode field         | Maps to PostgreSQL                        |
| --------------------- | ----------------------------------------- |
| `name` (episode_id)   | `<documents.source>_<chunks.chunk_index>_<ts>` |
| `source_description`  | `documents.title` + `chunks.chunk_index`  |
| `metadata.document_source` | `documents.source`                   |
| `metadata.chunk_index`     | `chunks.chunk_index`                 |

This allows the agent to (a) retrieve relevant chunks from PostgreSQL via
vector / hybrid search, and (b) enrich answers with facts from Neo4j by
searching the knowledge graph for related entities.

---

## 4. Data Flow Summary

```mermaid
flowchart TD
    PDF[PDFs / Markdown<br/>in documents/] --> CHUNK[Chunker<br/>ingestion/chunker.py]
    CHUNK --> EMB[OpenAI Embedder<br/>text-embedding-3-small]
    EMB --> PG[(PostgreSQL<br/>documents + chunks)]
    CHUNK --> ENT[Entity Extractor<br/>ingestion/medical_entities.py]
    ENT --> GB[GraphBuilder<br/>ingestion/graph_builder.py]
    GB --> NEO[(Neo4j via Graphiti<br/>Episodic / Entity / Community)]

    USER[User query] --> AGENT[Agent<br/>agent/agent.py]
    AGENT --> PG
    AGENT --> NEO
    PG --> AGENT
    NEO --> AGENT
    AGENT --> RESP[Response with citations]
```

---

## 5. References to Source Files

| Concern                     | File                                               |
| --------------------------- | -------------------------------------------------- |
| PostgreSQL DDL              | `sql/schema.sql`                                   |
| PostgreSQL access layer     | `agent/db_utils.py`                                |
| Pydantic data models        | `agent/models.py`                                  |
| Neo4j / Graphiti client     | `agent/graph_utils.py`                             |
| Knowledge-graph builder     | `ingestion/graph_builder.py`                       |
| Medical entity vocabulary   | `ingestion/medical_entities.py`                    |
| Chunking pipeline           | `ingestion/chunker.py`                             |
| End-to-end ingestion        | `ingestion/ingest.py`                              |
