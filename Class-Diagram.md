# Class Diagram

> Object-oriented structure of the TrueSight FastAPI backend.

**← [Back to System Architecture](Home#system-architecture)**

---

```mermaid
classDiagram
    class FastAPIApp {
        +register_image(file: UploadFile) RegistrationResponse
        +analyze_image(file: UploadFile) AnalysisResponse
        +get_analyses(limit: int) List~Analysis~
        +get_registrations(limit: int) List~Registration~
        +export_ledger() LedgerExport
        +health_check() dict
    }

    class PHashService {
        -DCT_SIZE: int
        +compute_phash(image: Image) str
        +hamming_distance(hash1: str, hash2: str) int
        +are_similar(hash1: str, hash2: str, threshold: int) bool
    }

    class CLIPService {
        -model: CLIP
        -preprocess: Transform
        -device: str
        +load_model() void
        +compute_embedding(image: Image) ndarray
        +cosine_similarity(vec1: ndarray, vec2: ndarray) float
    }

    class MerkleService {
        -ledger_path: str
        +record_event(event_type: str, event_id: int, sha256: str) LedgerEntry
        +compute_merkle_root(entries: List) str
        +verify_integrity() bool
        +export_ledger() List~LedgerEntry~
    }

    class DatabaseService {
        -db_path: str
        +store_registration(phash: str, embedding: bytes, sha256: str) int
        +store_analysis(result: AnalysisResult) int
        +get_all_registrations() List~Registration~
        +get_analyses(limit: int) List~Analysis~
    }

    class TrustScoreCalculator {
        +calculate(clip_sim: float, phash_sim: float, in_ledger: bool, age_days: int) float
        +get_verdict(score: float) str
    }

    FastAPIApp --> PHashService : uses
    FastAPIApp --> CLIPService : uses
    FastAPIApp --> MerkleService : uses
    FastAPIApp --> DatabaseService : uses
    FastAPIApp --> TrustScoreCalculator : uses
```

---

## Class Descriptions

### `FastAPIApp`
The main application router. Exposes all HTTP endpoints and delegates work to the service layer.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `register_image` | `POST /register` | Accept image, compute fingerprints, store registration |
| `analyze_image` | `POST /analyze` | Compute fingerprints, compare vs DB, return trust verdict |
| `get_analyses` | `GET /analyses` | Paginated list of past analyses |
| `get_registrations` | `GET /registrations` | Paginated list of registered images |
| `export_ledger` | `GET /export/{type}` | Export Merkle ledger as JSON or CSV |
| `health_check` | `GET /health` | Liveness probe |

### `PHashService`
Perceptual hashing using DCT-based 64-bit hashes. Detects near-duplicate images via Hamming distance (threshold: 15 bits).

### `CLIPService`
Wraps OpenAI CLIP ViT-B-32. Generates 512-dimensional embeddings on startup; computes cosine similarity for semantic comparison (threshold: 0.85).

### `MerkleService`
Append-only tamper-evident ledger. Each entry hashes the previous entry to form a chain; `compute_merkle_root` builds the binary Merkle tree over all entries.

### `DatabaseService`
SQLite abstraction. Manages `REGISTRATIONS`, `ANALYSES`, and `LEDGER` tables with parameterised queries.

### `TrustScoreCalculator`
Stateless utility. Combines `clip_sim`, `phash_sim`, ledger presence, and image age into a 0–100 weighted trust score, then maps it to a verdict string.

---

## Navigation

- [← Home](Home)
- [Context Diagram](Context-Diagram)
- [ER Diagram](ER-Diagram)
- [Sequence Diagram](Sequence-Diagram)
- [State Diagram](State-Diagram)
