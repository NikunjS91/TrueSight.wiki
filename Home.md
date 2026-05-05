# TrueSight Wiki

![TrueSight Banner](https://raw.githubusercontent.com/NikunjS91/TrueSight/main/docs/images/truesight-banner.png)

---

## Pending Assets

The following items require external content and are tracked here as the single source of truth for what remains before final submission:

| Item | Location in Wiki | Status |
| --- | --- | --- |
| Final MVP demonstration video (3–5 min walkthrough) | Home.md (around line 16) | Pending |
| Sprint 2 demonstration video URL | Home.md (around line 316) | Pending |
| Sprint 3 presentation video URL | Home.md (around line 323) | Pending |
| Sprint 3 demonstration video URL | Home.md (around line 324) | Pending |
| Deployed result-card screenshot (showing pHash, CLIP, hybrid score, verdict, tags) | Home.md (around line 20) | Pending |

All other wiki content is finalized.

---

## Final MVP — Delivered

**Status:** Sprint 3 complete · 100% completion rate across all four sprints · 75 story points delivered (4 + 21 + 26 + 28 minus the Sprint 0 task-count) · 58 test cases passing

| Resource | Link |
| --- | --- |
| Live Frontend (Vercel) | <https://frontend-lac-eight-77.vercel.app> |
| Live Backend API (Render) | <https://truesight-backend-lw79.onrender.com/health> |
| Interactive API Docs (Swagger) | <https://truesight-backend-lw79.onrender.com/docs> |
| Final MVP Demo Video | TODO_FINAL_MVP_DEMO_URL <!-- TODO: Record a 3–5 min walkthrough showing register → analyze (exact match) → analyze (different) → history view --> |
| Source Repository | <https://github.com/NikunjS91/TrueSight> |
| Final Sprint Wiki | [Sprint 3 — Provenance, Auditability & Final MVP](https://github.com/NikunjS91/TrueSight/wiki/Sprint-3(Final-Sprint)) |

> **TODO:** Add one screenshot of the deployed analysis-results card here, showing pHash sim, CLIP sim, hybrid score, verdict, and tags side-by-side. Commit the screenshot to `docs/images/screenshots/` in the main repo and reference via `raw.githubusercontent.com/...`.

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

TrueSight produces a hybrid score combining structural and semantic similarity:

```
hybrid_score = 0.55 × pHash_similarity + 0.45 × CLIP_similarity
```

Every `/analyze` response surfaces four signals so the score is fully explainable:

| Signal | Source | What It Captures |
| --- | --- | --- |
| **pHash similarity** | DCT-based perceptual hash | Structural / pixel-level similarity |
| **CLIP similarity** | OpenCLIP ViT-B-32 cosine similarity | Semantic / content-level similarity |
| **Hybrid score** | `0.55 × pHash + 0.45 × CLIP` | Combined confidence (0–1) |
| **Verdict** | Threshold rules over the signals above | Final classification (see below) |

The Merkle ledger records every registration and analysis with SHA-256, providing a tamper-evident audit trail; it is not a weighted input to the score itself.

Verdicts are assigned by threshold rules in this priority order:

| Condition | Verdict |
| --- | --- |
| No registrations exist in database | `not_registered` |
| pHash ≥ 0.98 AND CLIP ≥ 0.98 | `exact_match` |
| hybrid ≥ 0.88 OR pHash ≥ 0.90 | `near_duplicate` |
| CLIP ≥ 0.85 | `semantically_similar` |
| Otherwise | `different` |

---

## User Personas

TrueSight is designed to serve three primary user groups, each with distinct needs and use cases:

- [**Persona 1: Sarah Chen** - Digital Content Moderator](Persona-1-Sarah-Chen)
- [**Persona 2: Dr. Alex Kim** - Cybersecurity Researcher](Persona-2-Dr-Alex-Kim)
- [**Persona 3: Mark Jones** - News Media Fact-Checker](Persona-3-Mark-Jones)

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

**Jump to diagram:** [High-Level Architecture](#high-level-architecture-diagram) · [Context Diagram](Context-Diagram) · [ER Diagram](ER-Diagram) · [Sequence Diagram](Sequence-Diagram) · [State Diagram](State-Diagram) · [Class Diagram](Class-Diagram) · [Deployment Architecture](#deployment-architecture)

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
  G --> H[Calculate hybrid score<br/>0.55 × pHash + 0.45 × CLIP]
  H --> I[Determine verdict by threshold rules<br/>pHash≥0.98 AND CLIP≥0.98: exact_match<br/>hybrid≥0.88 OR pHash≥0.90: near_duplicate<br/>CLIP≥0.85: semantically_similar<br/>otherwise: different<br/>no registrations: not_registered]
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

## Team Members

<!--
NOTE: The five team photos below already use the permanent
`github.com/user-attachments/assets/<uuid>` URL format — these do NOT expire,
unlike the older `private-user-images.githubusercontent.com/...?jwt=...` form.

To add or replace a photo in the future, follow the same pattern:
  1. Drag the image into a GitHub issue/comment text box. GitHub uploads it
  and inserts a `https://github.com/user-attachments/assets/<uuid>` URL.
  2. Copy that URL into the table cell below as the `<img src="...">`.
  3. Do NOT use `private-user-images.githubusercontent.com/...` URLs — they
  contain short-lived JWT tokens that expire and break the image.

Alternative: commit photos to `docs/images/team/` in the main repo and
reference via `https://raw.githubusercontent.com/NikunjS91/TrueSight/main/docs/images/team/<filename>`
(same pattern as the banner image at the top of this page).
-->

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

- [GitHub Repository](https://github.com/NikunjS91/TrueSight)
- [Project Board](https://github.com/NikunjS91/TrueSight/projects)
- [Issues](https://github.com/NikunjS91/TrueSight/issues)
- [Pull Requests](https://github.com/NikunjS91/TrueSight/pulls)

---

## Documentation

| Document | Link |
| --- | --- |
| Installation Manual | [Installation-Manual](Installation-Manual) |
| User Guide | [User-Guide](User-Guide) |
|  API Documentation (Live) | <https://truesight-backend-lw79.onrender.com/docs> |
| Deployment Manual | [TrueSight-Deployment-Manual.docx](docs/manuals/TrueSight-Deployment-Manual.docx) |
| Technical Paper | [TrueSight-Technical-Paper.pdf](docs/papers/TrueSight-Technical-Paper.pdf) |
| Team Working Agreement | [Team-Working-Agreement](Team-Working-Agreement) |

---

## Presentations

### Sprint 0 Presentation
- [View Presentation Slides on Canva](https://www.canva.com/design/DAHBhpsfwsU/HtSv_fP32VCUrcH3HU244A/edit?utm_content=DAHBhpsfwsU&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
- [Watch Sprint 0 Presentation Video on YouTube](https://youtu.be/ZSFKHRr8qwY)
- [Sprint Status and Deliverables](https://github.com/NikunjS91/TrueSight/wiki/Sprint-0)

### Sprint 1 Presentation
- [View Presentation Slides on Canva](https://www.canva.com/design/DAHDYUmR4Eg/NU70HWq22L1khh17l4OY3A/edit)
- [Watch Sprint 1 Presentation Video on YouTube](https://youtu.be/WmrIO9wuIxM)
- [Sprint Status and Deliverables](https://github.com/NikunjS91/TrueSight/wiki/Sprint-1)
- [Watch Sprint 1 Demonstration on YouTube](https://youtu.be/hm0O3eyO1kk)

### Sprint 2 Presentation
> Completed — March 25 – April 7, 2026

- [View Presentation Slides on Canva](https://www.canva.com/design/DAHGASS2kEU/hxQzesJdpH6C6AZ0NoZYcQ/edit)
- [Watch Sprint 2 Presentation Video](assets/sprint2/videos/sprint-2-presentation.mp4)
- [Sprint Status and Deliverables](https://github.com/NikunjS91/TrueSight/wiki/Sprint-2)
<!-- TODO: Replace with the actual Sprint 2 demonstration video URL. The current link is a dupe of Sprint 1. -->
- [Watch Sprint 2 Demonstration on YouTube](TODO_SPRINT2_DEMO_VIDEO_URL)

### Sprint 3 Presentation (Final Sprint)
> Completed — Final MVP Delivered

- [Sprint Status and Deliverables](https://github.com/NikunjS91/TrueSight/wiki/Sprint-3(Final-Sprint))
- [View Presentation Slides on Canva](https://www.canva.com/design/DAHIwOTQtG8/dS74w2KpZEUh-_Ygp-aKMg/edit)
- [Watch Sprint 3 Presentation Video on YouTube](TODO_SPRINT3_PRESENTATION_VIDEO_URL) <!-- TODO: Add Sprint 3 presentation video URL -->
- [Watch Sprint 3 Demonstration on YouTube](TODO_SPRINT3_DEMO_VIDEO_URL) <!-- TODO: Add Sprint 3 demo video URL -->
- [Live Frontend](https://frontend-lac-eight-77.vercel.app)
- [Live Backend API](https://truesight-backend-lw79.onrender.com/health)
---

**Repository:** https://github.com/NikunjS91/TrueSight  
**Wiki Home:** https://github.com/NikunjS91/TrueSight/wiki

---

## Project Information

**Repository:** https://github.com/NikunjS91/TrueSight  
**Wiki Home:** https://github.com/NikunjS91/TrueSight/wiki  
**Live Demo:** [Frontend on Vercel](https://frontend-lac-eight-77.vercel.app) | [Backend Health Check](https://truesight-backend-lw79.onrender.com/health)  

**Contact:**  
 Project Lead: parth.pb28@gmail.com (Parth Desai)  
 Professor: kshitij.sharma@pace.edu (Professor Kshitij Sharma)

**Academic Information:**  
**Course:** CS691 - Capstone Project  
**Institution:** Pace University, Seidenberg School of Computer Science  
**Semester:** Spring 2026  
**Expected Completion:** May 2026  

**License & Usage:**  
This project is developed for educational purposes as part of the CS691 Capstone course at Pace University. All code and documentation are subject to academic integrity policies.

---

*TrueSight - AI-Powered Image Authenticity Verification*  
*Combating deepfakes and misinformation through multi-layered detection*  

*Last Updated: May 4, 2026 | Sprint 3 - Final MVP Delivered*  
*Page maintained by: TrueSight Development Team*