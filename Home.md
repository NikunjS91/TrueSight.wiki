# 🔍 TrueSight Wiki

![TrueSight Banner](https://via.placeholder.com/800x200/6366f1/ffffff?text=TrueSight+-+AI-Powered+Image+Authenticity+Verification)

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

## Research Question

**Primary Research Question:**  
How effectively does a hybrid approach combining perceptual hashing and CLIP neural embeddings detect image manipulation compared to either method used alone?

**Sub-questions:**
1. Does the combined pHash + CLIP approach outperform individual methods in terms of accuracy, precision, and recall?
2. What types of image manipulation does each method fail to detect, and how do their limitations complement each other?

**Evaluation Method:**  
The research will be validated using the CIFAKE dataset (60,000 real + 60,000 AI-generated images) with metrics including Accuracy, Precision, Recall, and F1-score across three configurations: pHash alone, CLIP alone, and the combined hybrid approach.

---

## Team Members

### Nikunj Shetye
**Email:** ns96462n@pace.edu  
**GitHub:** [@NikunjS91](https://github.com/NikunjS91)  
**Role:** Project Lead / Backend Developer / DevOps

### Ayush Gehlot  
**Email:** ayushgehlot100@gmail.com  
**GitHub:** [@ayush-05-ggl](https://github.com/ayush-05-ggl)  
**Role:** Backend Developer / Research

### Parth Desai
**Email:** parth.pb28@gmail.com  
**GitHub:** [@ParthDesaiiiiii](https://github.com/ParthDesaiiiiii)  
**Role:** Frontend Developer / UI/UX

### Deepesh Katudia
**Email:** deepeshkatudia29@gmail.com  
**GitHub:** [Pending]  
**Role:** ML/AI Engineer / Model Integration

### Manas Mahendra Manker
**Email:** [Pending]  
**GitHub:** [Pending]  
**Role:** Full-Stack Developer / Testing

---

**Project Advisor:** Professor Kshitij Sharma  
**Course:** CS691 - Capstone Project  
**Institution:** Pace University  
**Semester:** Spring 2026  
**Expected Completion:** May 2026

---

## Technology Stack

### Backend
- **Python 3.13** - Runtime environment
- **FastAPI 0.110.3** - Modern web framework
- **OpenCLIP 2.26.1** - CLIP model for neural embeddings
- **PyTorch 2.5.1** - Deep learning framework
- **Pillow 11.0.0** - Image processing
- **NumPy 2.2.1** - Numerical operations
- **SQLite 3.x** - Database (MVP phase)

### Frontend
- **React 18.3.1** - UI framework
- **Vite 5.4.21** - Build tool and dev server
- **JavaScript (ES2022)** - Programming language
- **CSS3** - Styling with glassmorphism design

### AI/ML
- **CLIP ViT-B-32** - Vision Transformer model (600MB)
- **512-dimensional embeddings** - Semantic representation
- **Perceptual hashing** - DCT-based visual fingerprinting

### DevOps & Infrastructure
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration
- **Nginx** - Production web server
- **Uvicorn** - ASGI server for FastAPI

---

## Project Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Frontend                             │
│  (React + Vite → Nginx on Docker)                           │
│  • Drag-and-drop image upload                               │
│  • Trust score visualization                                │
│  • Results dashboard with breakdown                         │
│  • Analysis history tracking                                │
└────────────────┬────────────────────────────────────────────┘
                 │ HTTP REST API (Port 8000)
                 ▼
┌─────────────────────────────────────────────────────────────┐
│                         Backend                              │
│  (FastAPI + Uvicorn on Python 3.13)                         │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ CLIP ViT-B-32│  │    pHash     │  │  Merkle Tree │     │
│  │ (512D embed) │  │  (64-bit)    │  │  (SHA-256)   │     │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘     │
│         │                  │                  │              │
│         └──────────────────┴──────────────────┘              │
│                            │                                 │
│                    ┌───────▼────────┐                       │
│                    │  SQLite DB     │                       │
│                    │  • registrations│                       │
│                    │  • analyses    │                       │
│                    │  • ledger      │                       │
│                    └────────────────┘                       │
└─────────────────────────────────────────────────────────────┘
```

---

## Sprint 0 Status

**Current Phase:** Project Setup & Planning  
**Sprint Duration:** [Start Date] - February 16, 2026

### Completed ✅
- Project team formation (5 members)
- Project proposal and professor approval
- Research question definition
- Technology stack selection
- GitHub repository creation
- Project Wiki initialization
- Scope refinement based on professor feedback

### In Progress 🚧
- Team working agreement documentation
- Initial repository structure setup
- Development environment configuration

### Next Sprint Goals 🎯
- Implement basic FastAPI backend structure
- Set up Docker development environment
- Integrate CLIP model for image embedding generation
- Create React frontend scaffolding
- Implement pHash generation logic
- Database schema design and implementation

---

## Quick Links

- 📂 [GitHub Repository](https://github.com/NikunjS91/TrueSight)
- 📊 [Project Board](https://github.com/NikunjS91/TrueSight/projects)
- 📝 [Issues](https://github.com/NikunjS91/TrueSight/issues)
- 🔧 [Pull Requests](https://github.com/NikunjS91/TrueSight/pulls)
- 📧 **Contact:** ns96462n@pace.edu

---

**Repository:** https://github.com/NikunjS91/TrueSight  
**Wiki Home:** https://github.com/NikunjS91/TrueSight/wiki

---

*Last Updated: February 16, 2026*  
*Sprint 0 - Initial Setup Phase*