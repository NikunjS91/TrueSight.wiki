# Sequence Diagram

> Step-by-step flow of a `POST /analyze` request through the TrueSight system.

**← [Back to System Architecture](Home#system-architecture)**

---

```mermaid
sequenceDiagram
    actor User
    participant FE as React Frontend
    participant API as FastAPI Backend
    participant PHASH as pHash Service
    participant CLIP as CLIP Service
    participant DB as SQLite Database
    participant LEDGER as Merkle Ledger

    User->>FE: Upload suspicious image
    FE->>API: POST /analyze (multipart/form-data)
    API->>PHASH: compute_phash(image)
    PHASH-->>API: 64-bit hash
    API->>CLIP: compute_embedding(image)
    CLIP-->>API: 512-dim vector
    API->>DB: SELECT * FROM registrations
    DB-->>API: All registered images
    API->>API: Hamming distance comparison
    API->>API: Cosine similarity comparison
    API->>API: Calculate weighted trust score
    API->>DB: INSERT INTO analyses
    API->>LEDGER: record_event(analysis_id)
    LEDGER-->>API: ledger_hash + merkle_root
    API-->>FE: JSON response (trust_score, verdict, breakdown)
    FE-->>User: Display results dashboard
```

---

## Step-by-Step Breakdown

| Step | Actor | Action |
|------|-------|--------|
| 1 | User | Uploads image via drag-and-drop in the React UI |
| 2 | Frontend → API | `POST /analyze` with `multipart/form-data` payload |
| 3 | API → pHash | Compute 64-bit perceptual hash of the image |
| 4 | API → CLIP | Extract 512-dimensional embedding via ViT-B-32 |
| 5 | API → DB | Fetch all registered image hashes and embeddings |
| 6 | API (internal) | Compute Hamming distance vs every registration |
| 7 | API (internal) | Compute cosine similarity vs every registration |
| 8 | API (internal) | Combine scores → weighted trust score (0–100) |
| 9 | API → DB | Persist analysis result in ANALYSES table |
| 10 | API → Ledger | Append audit event to Merkle ledger |
| 11 | API → Frontend | Return JSON: `trust_score`, `verdict`, `breakdown`, `ledger_hash` |
| 12 | Frontend → User | Render trust score gauge, verdict badge, and breakdown panel |

---

## Navigation

- [← Home](Home)
- [Context Diagram](Context-Diagram)
- [ER Diagram](ER-Diagram)
- [State Diagram](State-Diagram)
- [Class Diagram](Class-Diagram)
