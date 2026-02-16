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

*Last Updated: February 16, 2026*  
*Sprint 0 - Initial Setup Phase*