# 👥 User Guide

A walkthrough of the deployed TrueSight application — how to register original images, analyze suspicious ones, and interpret the results.

**Live App:** <https://frontend-lac-eight-77.vercel.app>

---

## What TrueSight Does

TrueSight verifies whether an uploaded image matches a previously registered original. It runs two independent similarity checks (perceptual hash + CLIP neural embedding), combines them into a hybrid score, and returns a verdict.

The system is designed for journalists, content moderators, fact-checkers, and researchers who need to verify image authenticity quickly.

---

## 1. Registering an Original Image

Use **Register** when you have an authentic image you want to remember as the "ground truth."

### Steps
1. Open the live app: <https://frontend-lac-eight-77.vercel.app>
2. Click the **Register** tab (or scroll to the Register card).
3. Drag-and-drop a JPG or PNG file into the upload area, OR click to browse.
4. Wait 1–3 seconds for processing.
5. The result card displays:
   - ✅ Registration status (`registered` or `already_registered`)
   - Content SHA-256 (cryptographic fingerprint)
   - pHash (64-bit perceptual hash)
   - Embedding backend used (`open_clip_vit_b_32` or `fallback`)

### What gets stored
- The image file (in `backend/storage/images/<sha256>.jpg`)
- A 64-bit perceptual hash
- A 512-dimensional CLIP semantic embedding
- A timestamped entry in the Merkle ledger

> **Privacy note:** Images registered on the public demo are stored on the Render Free tier server. Do not register sensitive or confidential images on the public deployment.

---

## 2. Analyzing a Suspicious Image

Use **Analyze** when you have an image and want to know if it matches anything previously registered.

### Steps
1. Click the **Analyze** tab.
2. Upload an image the same way you did for registration.
3. Wait 1–3 seconds (longer on the first request after the Render Free tier wakes up — up to 30 seconds cold-start).
4. The result card shows the verdict and four signals.

### Reading the result card

The card displays the following side-by-side:

| Field | What It Means |
|-------|---------------|
| **Verdict** | The final classification — see [Verdict Tiers](#verdict-tiers) below |
| **Trust Score** | Calibrated 0–1 confidence shown to the user |
| **pHash similarity** | Structural / pixel-level match (0–1) |
| **CLIP similarity** | Semantic / content match (0–1) |
| **Hybrid score** | `0.55 × pHash + 0.45 × CLIP` |
| **Best match** | SHA-256 of the closest registered image |
| **Tags** | Auto-generated descriptors (e.g. `near_duplicate`, `structural_match`) |

### Verdict tiers

The verdict is determined by threshold rules in this priority order:

| Condition | Verdict | What It Means |
|-----------|---------|---------------|
| No registrations exist in DB | `not_registered` | The system has nothing to compare against |
| pHash ≥ 0.98 AND CLIP ≥ 0.98 | `exact_match` | This is the same image (or a pixel-identical copy) |
| hybrid ≥ 0.88 OR pHash ≥ 0.90 | `near_duplicate` | Likely the same image with minor edits (resized, compressed, recolored) |
| CLIP ≥ 0.85 | `semantically_similar` | Different image but same scene/subject (e.g. another photo of the same building) |
| Otherwise | `different` | No meaningful match in the registered images |

---

## 3. Viewing History

Click the **History** tab to see paginated lists of recent activity.

### Two history views
- **Registrations** — every image that has been registered, with timestamp and SHA-256
- **Analyses** — every analysis run, with verdict, trust score, and best-match SHA-256

Use this to:
- Audit what's been compared
- Re-find a registration you did earlier
- Verify that a chain of analyses behaved as expected

---

## 4. Interpreting Edge Cases

### Same photo, different file format
JPG vs PNG of the same picture → expect `exact_match` or `near_duplicate` (high pHash, high CLIP).

### Cropped or resized version
Crop or resize → expect `near_duplicate` (pHash drops, CLIP stays high).

### Heavily edited (filters, color shifts)
Heavy filtering → expect `near_duplicate` or `semantically_similar` (pHash drops, CLIP often stays high).

### Different photo of the same subject
Two photos of the Eiffel Tower from different angles → expect `semantically_similar` (low pHash, high CLIP).

### Completely unrelated image
Random different photo → expect `different` (low everywhere).

### AI-generated image of the same subject
A Midjourney "Eiffel Tower" vs the real photo → CLIP often catches the semantic match; pHash will not. Verdict typically `semantically_similar`.

---

## 5. API Access

For programmatic use, the same operations are available via REST:

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `POST` | `/register` | Register an image (multipart upload) |
| `POST` | `/analyze` | Analyze an image (multipart upload) |
| `GET` | `/history/registrations` | Paginated registrations |
| `GET` | `/history/analyses` | Paginated analyses |
| `GET` | `/health` | Health + embedding backend + count |

Interactive Swagger UI: <https://truesight-backend-lw79.onrender.com/docs>

### Example: analyze via curl

```bash
curl -X POST https://truesight-backend-lw79.onrender.com/analyze \
  -F "file=@my-image.jpg"
```

---

## Common Issues

| Problem | What to Try |
|---------|-------------|
| First request takes 30+ seconds | Render Free tier cold-start — normal, will be fast on next request |
| "Invalid file type" error | Use only JPG or PNG (no GIF, WEBP, BMP, HEIC) |
| Verdict feels wrong | Check the individual pHash and CLIP scores — the verdict is rule-based; the raw signals are the source of truth |
| Image too large to upload | The frontend accepts up to ~10 MB; resize larger images first |

---

## Next Steps

- 📖 [Installation Manual](Installation-Manual) — run TrueSight locally
- 📋 [Sprint 3 — Final Sprint](Sprint-3(Final-Sprint)) — full technical details of the shipped MVP
- 🏠 [Home](Home)
