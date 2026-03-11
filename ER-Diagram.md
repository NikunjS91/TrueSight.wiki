# ER Diagram

> Entity-Relationship diagram showing the TrueSight database schema.

**← [Back to System Architecture](Home#system-architecture)**

---

```mermaid
erDiagram
    REGISTRATIONS {
        int id PK
        string sha256 UK
        string phash
        bytes clip_embedding
        datetime registered_at
    }
    ANALYSES {
        int id PK
        string sha256
        float trust_score
        string verdict
        float clip_similarity
        float phash_similarity
        int matched_registration_id FK
        datetime analyzed_at
    }
    LEDGER {
        int id PK
        string event_type
        int event_id
        string sha256_hash
        string prev_hash
        string merkle_root
        datetime timestamp
    }

    REGISTRATIONS ||--o{ ANALYSES : "matched by"
    REGISTRATIONS ||--o{ LEDGER : "recorded in"
    ANALYSES ||--o{ LEDGER : "recorded in"
```

---

## Table Descriptions

### REGISTRATIONS
Stores every image submitted via `POST /register`.

| Column | Type | Description |
|--------|------|-------------|
| `id` | PK | Auto-increment primary key |
| `sha256` | UK | SHA-256 hash of the raw image bytes (deduplication key) |
| `phash` | string | 64-bit perceptual hash (hex string) |
| `clip_embedding` | bytes | 512-dim CLIP vector stored as binary |
| `registered_at` | datetime | UTC timestamp of registration |

### ANALYSES
Stores every image submitted via `POST /analyze`.

| Column | Type | Description |
|--------|------|-------------|
| `id` | PK | Auto-increment primary key |
| `sha256` | string | SHA-256 of the submitted image |
| `trust_score` | float | Weighted score 0–100 |
| `verdict` | string | Authentic / Suspicious / Manipulated / Unregistered |
| `clip_similarity` | float | Cosine similarity vs best match |
| `phash_similarity` | float | Normalised Hamming similarity vs best match |
| `matched_registration_id` | FK → REGISTRATIONS | Best matching registration (null if unregistered) |
| `analyzed_at` | datetime | UTC timestamp of analysis |

### LEDGER
Append-only Merkle ledger recording every significant event.

| Column | Type | Description |
|--------|------|-------------|
| `id` | PK | Auto-increment primary key |
| `event_type` | string | `registration` or `analysis` |
| `event_id` | int | FK to the corresponding table |
| `sha256_hash` | string | SHA-256 of the image involved |
| `prev_hash` | string | SHA-256 of the previous ledger entry |
| `merkle_root` | string | Merkle root at time of this event |
| `timestamp` | datetime | UTC timestamp |

---

## Navigation

- [← Home](Home)
- [Context Diagram](Context-Diagram)
- [Sequence Diagram](Sequence-Diagram)
- [State Diagram](State-Diagram)
- [Class Diagram](Class-Diagram)
