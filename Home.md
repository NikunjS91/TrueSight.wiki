# 🔍 TrueSight Wiki

![TrueSight Banner](https://raw.githubusercontent.com/NikunjS91/TrueSight/main/docs/images/truesight-banner.png)

---

## Problem Statement

In 2026, AI-generated images are indistinguishable from real photographs. Tools like Midjourney, DALL-E, and Stable Diffusion can create photorealistic images in seconds, while sophisticated editing software enables seamless manipulation of authentic photos. This technological advancement has created a crisis in media authenticity across journalism, legal proceedings, scientific research, and social media.

Misinformation spreads faster than ever—a single manipulated image can go viral within minutes, influencing public opinion, disrupting markets, and damaging reputations before fact-checkers can respond. Courts struggle to verify digital evidence, news organizations face difficulty authenticating source images, and individuals become victims of deepfake technology used for fraud and defamation. Current verification methods rely on manual expert analysis, which is time-consuming, expensive, and cannot scale to meet the volume of content created daily.

The need for automated, reliable, and fast image authenticity verification has never been more critical. TrueSight addresses this challenge by combining multiple detection methods—perceptual hashing, neural embeddings, and cryptographic provenance—to provide a comprehensive trust score that helps users distinguish real images from manipulated or AI-generated content.

---

## Project Description

**TrueSight** is an AI-powered image authenticity verification system designed to detect manipulated and AI-generated images through a multi-layered detection approach. The system enables users to register original images with cryptographic fingerprints and analyze suspicious images to determine if they have been altered.

### How TrueSight Works

TrueSight employs three complementary detection methods, each addressing different types of manipulation:

#### Method 1: Perceptual Hashing (pHash)
Creates a visual fingerprint of images using Discrete Cosine Transform (DCT) techniques. This 64-bit hash captures the essential visual structure of an image, allowing detection of pixel-level modifications such as compression, cropping, color adjustments, and filters. Images are compared using Hamming distance—the number of differing bits between two hashes—with a threshold of 15 bits indicating potential manipulation.

#### Method 2: CLIP Neural Embeddings
Leverages OpenAI's CLIP (Contrastive Language-Image Pre-training) model, which was trained on 400 million image-text pairs to understand semantic content. CLIP converts images into 512-dimensional vector embeddings that represent their meaning rather than raw pixels. This method catches sophisticated manipulations that pHash might miss, such as background replacements, object insertions, or style transfers. Similarity is measured using cosine similarity, with a threshold of 0.85 indicating matching content.

#### Method 3: Merkle Tree Ledger
Implements a cryptographic audit trail where every registration and analysis is recorded with SHA-256 hashing. Each ledger entry is mathematically linked to all previous entries, creating an immutable chain that proves when images were registered and prevents tampering with historical records. This establishes provenance—verifiable proof of an image's origin and modification history.

### Trust Score Calculation

TrueSight combines all three methods into a weighted trust score (0-100):
```
Trust Score = (CLIP Similarity × 50%) + (pHash Similarity × 30%) + 
              (Ledger Presence × 10%) + (Age Factor × 10%)
```

Based on this score, the system returns one of four verdicts:
- **Authentic (>85):** High confidence the image matches a registered original
- **Suspicious (70-85):** Possible minor edits or compression artifacts
- **Manipulated (<70):** Significant differences from registered original
- **Unregistered:** No matching original found in the system

---

## User Personas

TrueSight is designed to serve three primary user groups, each with distinct needs and use cases:

- 👤 [**Persona 1: Sarah Chen** - Digital Content Moderator](Persona-1-Sarah-Chen)
- 👤 [**Persona 2: Dr. Alex Kim** - Cybersecurity Researcher](Persona-2-Dr-Alex-Kim)
- 👤 [**Persona 3: Mark Jones** - News Media Fact-Checker](Persona-3-Mark-Jones)

---

## Research Question

**Primary Research Question:**  
How effectively does a hybrid approach combining perceptual hashing and CLIP neural embeddings detect image manipulation compared to either method used alone?

**Sub-questions:**
1. Does the combined pHash + CLIP approach outperform individual methods in terms of accuracy, precision, and recall?
2. What types of image manipulation does each method fail to detect, and how do their limitations complement each other?

**Evaluation Method:**  
The research will be validated using the CIFAKE dataset (60,000 real + 60,000 AI-generated images) with metrics including Accuracy, Precision, Recall, and F1-score across three configurations: pHash alone, CLIP alone, and the combined hybrid approach.

---

## Technology Stack

### Backend
- **Python 3.13** - Runtime environment
- **FastAPI 0.110.3** - Modern, fast web framework with automatic API documentation
- **OpenCLIP 2.26.1** - CLIP model implementation for neural embeddings
- **PyTorch 2.5.1** - Deep learning framework for model inference
- **Pillow 11.0.0** - Image processing and manipulation
- **NumPy 2.2.1** - Numerical operations for similarity calculations
- **SQLite 3.x** - Lightweight database for MVP phase

### Frontend
- **React 18.3.1** - Component-based UI framework
- **Vite 5.4.21** - Next-generation frontend build tool
- **JavaScript (ES2022)** - Modern JavaScript with latest features
- **CSS3** - Styling with glassmorphism design system

### AI/ML
- **CLIP ViT-B-32** - Vision Transformer model (600MB)
- **512-dimensional embeddings** - Semantic image representation
- **Perceptual hashing (pHash)** - DCT-based visual fingerprinting
- **Cosine similarity** - Vector comparison metric for embeddings
- **Hamming distance** - Bit-level comparison for hashes

### DevOps & Infrastructure
- **Docker** - Containerization for consistent environments
- **Docker Compose** - Multi-container orchestration
- **Nginx** - Production web server for static file serving
- **Uvicorn** - ASGI server for FastAPI applications
- **Git & GitHub** - Version control and collaboration

### Security & Cryptography
- **SHA-256** - Cryptographic hashing for Merkle tree
- **Merkle Tree** - Tamper-proof audit trail implementation
- **JSON Web Tokens (JWT)** - Planned for future authentication

---

## System Architecture

**Jump to diagram:** [High-Level Architecture](#high-level-architecture-diagram) · [Context Diagram](#context-diagram) · [ER Diagram](#er-diagram) · [Sequence Diagram](#sequence-diagram) · [State Diagram](#state-diagram) · [Class Diagram](#class-diagram) · [Deployment Architecture](#deployment-architecture)

### High-Level Architecture Diagram

```mermaid
graph TB
    subgraph Frontend["Frontend Layer - React 18 + Vite + Nginx"]
        UI[User Interface<br/>• Drag-and-drop image upload<br/>• Trust score visualization<br/>• Results dashboard<br/>• Analysis history<br/>• Real-time status]
    end
    
    subgraph Backend["Backend Layer - FastAPI + Uvicorn + Python 3.13"]
        API[API Endpoints<br/>POST /register<br/>POST /analyze<br/>GET /registrations<br/>GET /analyses<br/>GET /export&#123;type&#125;<br/>GET /health]
        
        subgraph Detection["Detection Methods"]
            CLIP[CLIP Model ViT-B-32<br/>• Load model<br/>• Extract 512D vector<br/>• Cosine similarity<br/>• Threshold: 0.85]
            PHASH[pHash Generator<br/>• Resize 32x32<br/>• Grayscale<br/>• DCT transform<br/>• 64-bit hash<br/>• Hamming distance<br/>• Threshold: 15 bits]
            MERKLE[Merkle Ledger SHA-256<br/>• Record events<br/>• Link previous hash<br/>• Calculate root<br/>• Verify integrity<br/>• Immutable history]
        end
        
        DB[(SQLite Database<br/><br/>registrations table:<br/>id, phash, clip_embed, timestamp<br/><br/>analyses table:<br/>id, trust_score, verdict<br/>clip_sim, phash_sim, matched_id<br/><br/>ledger table:<br/>id, event_type, event_id<br/>hash, prev_hash, timestamp)]
    end
    
    subgraph Storage["Persistent Storage"]
        FILES[backend/storage/<br/>truesight.db<br/>ledger.jsonl<br/>merkle_root.txt]
    end
    
    UI -->|HTTP REST API<br/>Port 8000<br/>JSON| API
    API --> CLIP
    API --> PHASH
    API --> MERKLE
    CLIP --> DB
    PHASH --> DB
    MERKLE --> DB
    DB --> FILES
```

### Data Flow: Image Registration

```mermaid
flowchart TD
    A[User uploads image via frontend] --> B[Frontend sends POST /register with image file]
    B --> C[Backend receives image]
    C --> D[Generate pHash - 64-bit fingerprint]
    D --> E[Generate CLIP embedding - 512 dimensions]
    E --> F[Store in registrations table]
    F --> G[Record event in Merkle ledger]
    G --> H[Calculate new Merkle root]
    H --> I[Return registration ID to frontend]
    I --> J[Frontend displays success with ID]
```

### Data Flow: Image Analysis

```mermaid
flowchart TD
    A[User uploads suspicious image via frontend] --> B[Frontend sends POST /analyze with image file]
    B --> C[Backend receives image]
    C --> D[Generate pHash and CLIP embedding for uploaded image]
    D --> E[Query database for all registered images]
    E --> F[Compare pHash using Hamming distance]
    F --> G[Compare CLIP embeddings using cosine similarity]
    G --> H[Calculate weighted trust score<br/>CLIP × 50% + pHash × 30% + Ledger × 10% + Age × 10%]
    H --> I[Determine verdict based on score<br/>>85: Authentic<br/>70-85: Suspicious<br/><70: Manipulated<br/>No match: Unregistered]
    I --> J[Store analysis in database]
    J --> K[Record event in Merkle ledger]
    K --> L[Return results to frontend]
    L --> M[Frontend displays trust score, verdict, and breakdown]
```

### Deployment Architecture

```mermaid
graph TB
    subgraph Docker["Docker Compose Orchestration - docker-compose.yml"]
        subgraph Frontend_Container["Frontend Service"]
            FE[build: ./frontend<br/>ports: 5173:80<br/>nginx serves static files]
        end
        
        subgraph Backend_Container["Backend Service"]
            BE[build: ./backend<br/>ports: 8000:8000<br/>uvicorn runs FastAPI<br/>volumes: ./backend/storage:/storage]
        end
        
        Network[truesight-network]
    end
    
    Frontend_Container -.->|network| Network
    Backend_Container -.->|network| Network
```

---

## Architecture Diagrams

### Context Diagram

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

### ER Diagram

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

### Sequence Diagram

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

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> Uploaded : User uploads image

    Uploaded --> Registering : POST /register
    Registering --> Registered : pHash + CLIP stored
    Registering --> RegistrationFailed : Invalid file or error

    Uploaded --> Analyzing : POST /analyze
    Registered --> Analyzing : POST /analyze (known image)

    Analyzing --> Authentic : Trust score > 85
    Analyzing --> Suspicious : Trust score 70-85
    Analyzing --> Manipulated : Trust score < 70
    Analyzing --> Unregistered : No match found
    Analyzing --> AnalysisFailed : Error or timeout

    Authentic --> [*]
    Suspicious --> [*]
    Manipulated --> [*]
    Unregistered --> [*]
    RegistrationFailed --> [*]
    AnalysisFailed --> [*]
```

---

### Class Diagram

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

## Team Members

| Photo | Name | Role | Email | GitHub |
|-------|------|------|-------|--------|
| <img src="https://github.com/user-attachments/assets/41f303b8-ce6e-4805-ad26-dfae9fa35632" width="80" style="border-radius: 50%;" /> | **Parth Desai** | Project Lead / Frontend Developer / UI/UX | parth.pb28@gmail.com | [@ParthDesaiiiiii](https://github.com/ParthDesaiiiiii) |
| <img src="https://github.com/user-attachments/assets/4679fc02-0386-412c-9e8c-62072b595f0c" width="80" style="border-radius: 50%;" /> | **Deepesh Katudia** | ML/AI Engineer / Model Integration | deepeshkatudia6201@gmail.com | [@Deepesh-Katudia](https://github.com/Deepesh-Katudia) |
| <img src="https://github.com/user-attachments/assets/0f9a797f-1c36-4ff7-9f69-df1231b74f75" width="80" style="border-radius: 50%;" /> | **Ayush Gehlot** | Backend Developer / Research | ayushgehlot100@gmail.com | [@ayush-05-ggl](https://github.com/ayush-05-ggl) |
| <img src="https://github.com/user-attachments/assets/acd038d7-1a26-4392-b567-356223a13a95" width="80" style="border-radius: 50%;" /> | **Manas Mahendra Manker** | Full-Stack Developer / Testing | manasmahendra5@gmail.com | [@mankarmanas](https://github.com/mankarmanas) |
| <img src="https://github.com/user-attachments/assets/d9e29893-8a2b-4267-abd5-f5135feb2074" width="80" style="border-radius: 50%;" /> | **Nikunj Shetye** | Backend Developer / DevOps | ns96462n@pace.edu | [@NikunjS91](https://github.com/NikunjS91) |

---

**Project Advisor:** Professor Kshitij Sharma  
**Course:** CS691 - Capstone Project  
**Institution:** Pace University  
**Semester:** Spring 2026  
**Expected Completion:** May 2026

---

## Quick Links

- 📂 [GitHub Repository](https://github.com/NikunjS91/TrueSight)
- 📊 [Project Board](https://github.com/NikunjS91/TrueSight/projects)
- 📝 [Issues](https://github.com/NikunjS91/TrueSight/issues)
- 🔧 [Pull Requests](https://github.com/NikunjS91/TrueSight/pulls)

---

## Presentations

### Sprint 0 Presentation
- 🎤 [View Presentation Slides on Canva](https://www.canva.com/design/DAHBhpsfwsU/HtSv_fP32VCUrcH3HU244A/edit?utm_content=DAHBhpsfwsU&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
- 📹 [Watch Sprint 0 Presentation Video on YouTube](https://youtu.be/ZSFKHRr8qwY)
- 📋 [Sprint Status and Deliverables](https://github.com/NikunjS91/TrueSight/wiki/Sprint-0)

### Sprint 1 Presentation
- 🎤 [View Presentation Slides on Canva](https://www.canva.com/design/DAHDYUmR4Eg/NU70HWq22L1khh17l4OY3A/edit)
- 📹 [Watch Sprint 1 Presentation Video on YouTube](#)
- 📋 [Sprint Status and Deliverables](https://github.com/NikunjS91/TrueSight/wiki/Sprint-1)

### Sprint 2 Presentation
> 🔄 In Progress — March 18 – April 1, 2026

- 🎤 Presentation Slides — Coming Soon
- 📹 Presentation Video — Coming Soon
- 📋 [Sprint Status and Deliverables](https://github.com/NikunjS91/TrueSight/wiki/Sprint-2)

---

**Repository:** https://github.com/NikunjS91/TrueSight  
**Wiki Home:** https://github.com/NikunjS91/TrueSight/wiki

---

## Project Information

**Repository:** https://github.com/NikunjS91/TrueSight  
**Wiki Home:** https://github.com/NikunjS91/TrueSight/wiki  
**Live Demo:** [Coming Soon]  

**Contact:**  
📧 Project Lead: parth.pb28@gmail.com (Parth Desai)  
📧 Professor: kshitij.sharma@pace.edu (Professor Kshitij Sharma)

**Academic Information:**  
🎓 **Course:** CS691 - Capstone Project  
🏫 **Institution:** Pace University, Seidenberg School of Computer Science  
📅 **Semester:** Spring 2026  
📆 **Expected Completion:** May 2026  

**License & Usage:**  
This project is developed for educational purposes as part of the CS691 Capstone course at Pace University. All code and documentation are subject to academic integrity policies.

---

*🔍 TrueSight - AI-Powered Image Authenticity Verification*  
*Combating deepfakes and misinformation through multi-layered detection*  

*Last Updated: March 11, 2026 | Sprint 2 - In Progress*  
*Page maintained by: TrueSight Development Team*