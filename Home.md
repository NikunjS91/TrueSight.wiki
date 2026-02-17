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

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                          Frontend Layer                          │
│              (React 18 + Vite → Nginx on Docker)                │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  • Drag-and-drop image upload interface                    │ │
│  │  • Trust score visualization with breakdown                │ │
│  │  • Results dashboard (Authentic/Suspicious/Manipulated)    │ │
│  │  • Analysis history with search and filtering              │ │
│  │  • Real-time status updates                                │ │
│  └────────────────────────────────────────────────────────────┘ │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 │ HTTP REST API (Port 8000)
                 │ JSON Request/Response
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                         Backend Layer                            │
│          (FastAPI + Uvicorn on Python 3.13 Docker)              │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │                    API Endpoints                            │ │
│  │  POST /register  →  Register original image                │ │
│  │  POST /analyze   →  Analyze suspicious image               │ │
│  │  GET  /registrations → List all registered images          │ │
│  │  GET  /analyses  →  View analysis history                  │ │
│  │  GET  /export/{type} → Export forensic reports (CSV)       │ │
│  │  GET  /health    →  System health check                    │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │
│  │              │  │              │  │                      │ │
│  │  CLIP Model  │  │    pHash     │  │   Merkle Ledger      │ │
│  │  (ViT-B-32)  │  │  Generator   │  │   (SHA-256 Chain)    │ │
│  │              │  │              │  │                      │ │
│  │ • Load model │  │ • Resize 32x32│ │ • Record events      │ │
│  │ • Extract    │  │ • Grayscale  │  │ • Link previous hash │ │
│  │   512D vector│  │ • DCT transform│ │ • Calculate root    │ │
│  │ • Cosine sim │  │ • 64-bit hash│  │ • Verify integrity   │ │
│  │ • Threshold: │  │ • Hamming dist│ │ • Immutable history │ │
│  │   0.85       │  │ • Threshold: │  │                      │ │
│  │              │  │   15 bits    │  │                      │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────────────┘ │
│         │                  │                  │                  │
│         └──────────────────┴──────────────────┘                  │
│                            │                                     │
│                    ┌───────▼─────────┐                          │
│                    │                 │                          │
│                    │   SQLite DB     │                          │
│                    │                 │                          │
│                    │ Tables:         │                          │
│                    │ • registrations │                          │
│                    │   - id          │                          │
│                    │   - phash       │                          │
│                    │   - clip_embed  │                          │
│                    │   - timestamp   │                          │
│                    │                 │                          │
│                    │ • analyses      │                          │
│                    │   - id          │                          │
│                    │   - trust_score │                          │
│                    │   - verdict     │                          │
│                    │   - clip_sim    │                          │
│                    │   - phash_sim   │                          │
│                    │   - matched_id  │                          │
│                    │   - timestamp   │                          │
│                    │                 │                          │
│                    │ • ledger        │                          │
│                    │   - id          │                          │
│                    │   - event_type  │                          │
│                    │   - event_id    │                          │
│                    │   - hash        │                          │
│                    │   - prev_hash   │                          │
│                    │   - timestamp   │                          │
│                    └─────────────────┘                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘

                    Storage (Persistent)
┌─────────────────────────────────────────────────────────────────┐
│  backend/storage/                                                │
│  ├── truesight.db        (SQLite database file)                 │
│  ├── ledger.jsonl        (JSON Lines backup of ledger)          │
│  └── merkle_root.txt     (Current Merkle root hash)             │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow: Image Registration

```
1. User uploads image via frontend
       ↓
2. Frontend sends POST /register with image file
       ↓
3. Backend receives image
       ↓
4. Generate pHash (64-bit fingerprint)
       ↓
5. Generate CLIP embedding (512 dimensions)
       ↓
6. Store in registrations table
       ↓
7. Record event in Merkle ledger
       ↓
8. Calculate new Merkle root
       ↓
9. Return registration ID to frontend
       ↓
10. Frontend displays success with ID
```

### Data Flow: Image Analysis

```
1. User uploads suspicious image via frontend
       ↓
2. Frontend sends POST /analyze with image file
       ↓
3. Backend receives image
       ↓
4. Generate pHash and CLIP embedding for uploaded image
       ↓
5. Query database for all registered images
       ↓
6. Compare pHash using Hamming distance
       ↓
7. Compare CLIP embeddings using cosine similarity
       ↓
8. Calculate weighted trust score:
   Trust Score = (CLIP × 50%) + (pHash × 30%) + 
                 (Ledger × 10%) + (Age × 10%)
       ↓
9. Determine verdict based on score:
   • >85: Authentic
   • 70-85: Suspicious
   • <70: Manipulated
   • No match: Unregistered
       ↓
10. Store analysis in database
       ↓
11. Record event in Merkle ledger
       ↓
12. Return results to frontend
       ↓
13. Frontend displays trust score, verdict, and breakdown
```

### Deployment Architecture

```
Docker Compose Orchestration
┌─────────────────────────────────────┐
│  docker-compose.yml                 │
│                                     │
│  Services:                          │
│  ┌───────────────────────────────┐ │
│  │  frontend:                    │ │
│  │    build: ./frontend          │ │
│  │    ports: 5173:80            │ │
│  │    nginx serves static files  │ │
│  └───────────────────────────────┘ │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  backend:                     │ │
│  │    build: ./backend           │ │
│  │    ports: 8000:8000          │ │
│  │    uvicorn runs FastAPI      │ │
│  │    volumes:                   │ │
│  │      - ./backend/storage:/storage│
│  └───────────────────────────────┘ │
│                                     │
│  networks:                          │
│    - truesight-network             │
└─────────────────────────────────────┘
```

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

## Success Criteria (MVP Definition)

The TrueSight Minimum Viable Product will be considered successful when the following criteria are met:

### Core Functionality Requirements

**Image Registration:**
- ✅ System accepts JPG and PNG images up to 10MB
- ✅ Generates 64-bit pHash fingerprint for each image
- ✅ Generates 512-dimensional CLIP embedding for each image
- ✅ Stores registration with timestamp in database
- ✅ Records event in Merkle ledger with cryptographic proof
- ✅ Returns unique registration ID to user

**Image Analysis:**
- ✅ System accepts suspicious images for verification
- ✅ Compares against all registered images using pHash and CLIP
- ✅ Calculates weighted trust score (0-100)
- ✅ Returns verdict: Authentic / Suspicious / Manipulated / Unregistered
- ✅ Provides detailed breakdown showing:
  - CLIP similarity score
  - pHash similarity score
  - Matched original (if found)
  - Ledger confirmation
- ✅ Analysis completes in under 10 seconds per image

**Cryptographic Provenance:**
- ✅ Merkle ledger maintains tamper-proof audit trail
- ✅ Every registration and analysis is recorded
- ✅ Merkle root hash verifies ledger integrity
- ✅ Historical records cannot be modified without detection

**User Interface:**
- ✅ Drag-and-drop image upload interface
- ✅ Real-time progress indicators during processing
- ✅ Clear visual display of trust score and verdict
- ✅ Detailed breakdown of detection methods
- ✅ Analysis history with search functionality
- ✅ CSV export for forensic reporting

### Research Validation Requirements

**Quantitative Metrics:**
- ✅ **Accuracy:** Combined approach achieves >80% accuracy on CIFAKE dataset
- ✅ **Precision:** System correctly identifies manipulated images >85% of the time
- ✅ **Recall:** System catches >80% of all manipulated images in test set
- ✅ **F1-Score:** Balanced score >0.82 demonstrating overall effectiveness

**Comparative Analysis:**
- ✅ Combined pHash + CLIP approach outperforms pHash alone by >10%
- ✅ Combined approach outperforms CLIP alone by >5%
- ✅ Results demonstrate complementary strengths of both methods
- ✅ Documented analysis of failure cases and limitations

**Dataset Validation:**
- ✅ Tested on CIFAKE dataset (minimum 400 images: 200 real + 200 AI-generated)
- ✅ Results reproducible with documented random seed
- ✅ Evaluation metrics calculated and reported in research paper
- ✅ Confusion matrix showing true/false positives and negatives

### Technical Requirements

**Backend:**
- ✅ FastAPI backend runs without errors
- ✅ All API endpoints return proper HTTP status codes
- ✅ Error handling for invalid inputs (wrong file type, too large, corrupted)
- ✅ API documentation auto-generated at /docs endpoint
- ✅ Health check endpoint returns system status

**Frontend:**
- ✅ React application loads without console errors
- ✅ Responsive design works on desktop (1920x1080) and tablet (1024x768)
- ✅ Image upload validates file type before submission
- ✅ Loading states display during API calls
- ✅ Error messages are user-friendly and actionable

**DevOps:**
- ✅ `docker-compose up --build` starts entire system successfully
- ✅ Frontend accessible at http://localhost:5173
- ✅ Backend API accessible at http://localhost:8000
- ✅ Both containers communicate over Docker network
- ✅ Persistent storage maintains data across container restarts
- ✅ CLIP model (600MB) downloads on first start and caches properly

**Testing:**
- ✅ Unit tests for pHash generation
- ✅ Unit tests for trust score calculation
- ✅ Integration tests for /register and /analyze endpoints
- ✅ Test coverage >70% for core backend logic
- ✅ Manual testing checklist completed with screenshots

### Documentation Requirements

- ✅ README.md with setup instructions and quickstart guide
- ✅ API documentation accessible via FastAPI /docs
- ✅ Wiki with complete project description and team information
- ✅ Architecture diagrams showing system design
- ✅ Research paper documenting methodology and results
- ✅ Installation manual for running locally and with Docker
- ✅ User guide explaining how to register and analyze images

### Demonstration Requirements

**Live Demo Must Show:**
1. ✅ Registering an original image and receiving confirmation
2. ✅ Analyzing the same image → receiving "Authentic" verdict
3. ✅ Analyzing a modified version → receiving "Manipulated" or "Suspicious"
4. ✅ Analyzing an AI-generated image → detecting as fake or "Unregistered"
5. ✅ Viewing analysis history with past results
6. ✅ Exporting results as CSV forensic report

**Pre-recorded Backup:**
- ✅ Video demonstration (3-5 minutes) showing all core features
- ✅ Fallback in case live demo encounters technical issues
- ✅ Demonstrates system with narration explaining each step

### Timeline Constraints

- ✅ MVP completed by: **April 30, 2026** (2 weeks before final submission)
- ✅ Testing and validation: **May 1-10, 2026**
- ✅ Final presentation preparation: **May 11-15, 2026**
- ✅ Final submission: **May 16, 2026**

### Definition of "Done"

A feature is considered complete when:
- [ ] Code is written and follows project style guide
- [ ] Unit tests are written and passing
- [ ] Code review completed and approved by at least one teammate
- [ ] Changes merged to main branch via Pull Request
- [ ] Documentation updated (README, Wiki, API docs)
- [ ] Feature tested in Docker environment
- [ ] No regressions in existing functionality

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

**Repository:** https://github.com/NikunjS91/TrueSight  
**Wiki Home:** https://github.com/NikunjS91/TrueSight/wiki

---

## Project Information

**Repository:** https://github.com/NikunjS91/TrueSight  
**Wiki Home:** https://github.com/NikunjS91/TrueSight/wiki  
**Live Demo:** [Coming Soon]  

**Contact:**  
📧 Project Lead: ns96462n@pace.edu (Nikunj Shetye)  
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

*Last Updated: February 17, 2026 | Sprint 0 - Initial Setup Phase*  
*Page maintained by: TrueSight Development Team*