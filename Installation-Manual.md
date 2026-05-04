# 📖 Installation Manual

This guide walks through setting up TrueSight locally for development. For production deployment, see the [Deployment Manual](docs/manuals/TrueSight-Deployment-Manual.docx).

---

## Prerequisites

| Tool | Minimum Version | Purpose |
|------|-----------------|---------|
| Python | 3.13 | Backend runtime |
| Node.js | 18.x | Frontend build tool |
| npm | 9.x | Frontend package manager |
| Git | 2.30+ | Source control |
| Disk Space | ~1 GB | OpenCLIP weights (~150 MB) + dependencies |
| RAM | 4 GB minimum, 8 GB recommended | CLIP model inference |

---

## 1. Clone the Repository

```bash
git clone https://github.com/NikunjS91/TrueSight.git
cd TrueSight
```

---

## 2. Backend Setup

### 2.1 Create a virtual environment

```bash
cd backend
python -m venv .venv
```

Activate it:

| OS | Command |
|----|---------|
| macOS / Linux | `source .venv/bin/activate` |
| Windows (PowerShell) | `.\.venv\Scripts\Activate.ps1` |
| Windows (cmd) | `.\.venv\Scripts\activate.bat` |

### 2.2 Install dependencies

For local development with full CLIP support:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

For Render Free tier (lightweight RGB fallback, no PyTorch):

```bash
pip install -r requirements-render.txt
```

> **First run note:** The first `/analyze` or `/register` call downloads OpenCLIP ViT-B-32 weights (~150 MB). Subsequent runs use the local cache.

### 2.3 Run the backend

```bash
python -m uvicorn app:app --reload --port 8000
```

Access points:
- API root: <http://localhost:8000>
- Swagger UI: <http://localhost:8000/docs>
- Health check: <http://localhost:8000/health>

---

## 3. Frontend Setup

In a **separate terminal**:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Open <http://localhost:5173> in your browser.

### Environment variables

The frontend reads `VITE_API_URL` from `.env`. The default value points to `http://localhost:8000`. To point at a deployed backend:

```bash
echo "VITE_API_URL=https://truesight-backend-lw79.onrender.com" > .env
```

---

## 4. Verify the Installation

Run the smoke test:

1. Open <http://localhost:5173> in the browser.
2. Drag-and-drop any JPG/PNG into the **Register** area → expect `status: registered`.
3. Drag the same image into the **Analyze** area → expect verdict `exact_match` with both similarities ≈ 1.0.
4. Click **History** → both Registrations and Analyses tabs should populate.
5. Upload a `.txt` file renamed to `.jpg` → expect a 400 error toast.

---

## 5. Run Backend Tests

```bash
cd backend
python -m pytest test_render_fallback.py -v
```

All tests should pass. The `test_render_fallback.py` suite verifies the lightweight RGB embedding fallback used when OpenCLIP is unavailable.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `ModuleNotFoundError: torch` | Wrong requirements file | Use `requirements.txt`, not `requirements-render.txt` |
| Frontend can't reach backend | CORS or wrong `VITE_API_URL` | Check `.env`, restart `npm run dev` |
| `OpenCLIP` cold-start hangs | First-time model download | Wait 60–90 sec; check network |
| Port 8000 already in use | Another process bound | `lsof -ti:8000 \| xargs kill` (macOS/Linux) |
| `sqlite3.OperationalError` | DB schema mismatch | Delete `backend/storage/truesight.db` and restart |

---

## Next Steps

- 👥 [User Guide](User-Guide) — how to register and analyze images
- 🚀 [Deployment Manual](docs/manuals/TrueSight-Deployment-Manual.docx) — Vercel + Render setup
- 🏠 [Home](Home)
