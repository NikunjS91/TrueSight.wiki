# Context Diagram

> Shows TrueSight in the context of its users and external systems.

**← [Back to System Architecture](Home#system-architecture)**

---

```mermaid
graph TB
    User1["👤 Sarah Chen\nContent Moderator"]
    User2["👤 Dr. Alex Kim\nCybersecurity Researcher"]
    User3["👤 Mark Jones\nFact-Checker"]

    subgraph TrueSight["TrueSight System"]
        FE["React Frontend\nPort 5173"]
        BE["FastAPI Backend\nPort 8000"]
    end

    subgraph External["External Systems"]
        CLIP["OpenAI CLIP\nViT-B-32 Model"]
        DB[("SQLite Database")]
        Docker["Docker Compose\nOrchestration"]
    end

    User1 -->|Upload & verify images| FE
    User2 -->|API integration & research| BE
    User3 -->|Fact-check suspicious media| FE
    FE -->|REST API calls| BE
    BE -->|Inference| CLIP
    BE -->|Read / Write| DB
    Docker -->|Orchestrates| TrueSight
```

---

## Description

| Actor / System | Role |
|----------------|------|
| **Sarah Chen** | Content Moderator — uploads suspected manipulated images through the React UI |
| **Dr. Alex Kim** | Cybersecurity Researcher — integrates directly with the FastAPI backend via REST API |
| **Mark Jones** | Fact-Checker — uses the UI to verify suspicious media before publication |
| **React Frontend** | Browser-based SPA; drag-and-drop upload, trust score visualization, analysis history |
| **FastAPI Backend** | Core API server; orchestrates pHash, CLIP, SQLite, and Merkle ledger |
| **OpenAI CLIP (ViT-B-32)** | Generates 512-dimensional embeddings for semantic image comparison |
| **SQLite Database** | Persists registrations, analyses, and the Merkle ledger |
| **Docker Compose** | Orchestrates Frontend and Backend containers on a shared network |

---

## Navigation

- [← Home](Home)
- [ER Diagram](ER-Diagram)
- [Sequence Diagram](Sequence-Diagram)
- [State Diagram](State-Diagram)
- [Class Diagram](Class-Diagram)
