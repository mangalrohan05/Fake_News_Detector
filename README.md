# FaN-De: Fake News Detector

Fake-news detection and fact-verification web application combining **Sentence-BERT (`all-mpnet-base-v2`)** semantic embeddings, **scikit-learn (SVC)** classification, **trusted-fact cosine similarity RAG features**, live **Google News (`gnews`)** retrieval, and a **FastAPI** backend serving the static frontend UI.

## How It Works

1. **Preprocessing & Embeddings:** Input news text is normalized (`backend/app/predictor.py`) and encoded with `SentenceTransformer("all-mpnet-base-v2")`.
2. **Trusted-Fact RAG Features:** Computes semantic similarity statistics (max, mean, top-3 mean) against stored verified statements (`trusted_facts.pkl` + `fact_embeddings.pkl`).
3. **Classification + Live Verification:** Evaluates article authenticity with `model.pkl` + `label_encoder.pkl` and optionally queries Google News (`gnews`) per extracted claim (`POST /api/analyze`).

## Tech Stack

| Component | Technology |
| :--- | :--- |
| API & Static UI Server | FastAPI + Uvicorn (`backend/app/main.py`) |
| Frontend UI | Vanilla HTML / CSS / JavaScript (`backend/static/`) |
| Embeddings | `sentence-transformers` (`all-mpnet-base-v2`) |
| Classifier | `scikit-learn` (`model.pkl` / `label_encoder.pkl`) |
| Live News Retrieval | `gnews`, `feedparser`, `beautifulsoup4` |

## Setup and Running Locally

> Run commands from the **repository root** (`Fake_News_Detector/`), because `backend/app/main.py` imports `backend.app.*` modules and reads `.pkl` artifacts in the root directory.

```bash
git clone https://github.com/mangalrohan05/Fake_News_Detector.git
cd Fake_News_Detector

python -m venv venv
# Windows:
.\venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

pip install -r backend/requirements.txt

# Launch FastAPI API + static web UI on http://localhost:8000
uvicorn backend.app.main:app --reload --port 8000
```

- **Web App:** [http://localhost:8000](http://localhost:8000)
- **Interactive API Docs:** [http://localhost:8000/docs](http://localhost:8000/docs)
- **API Status:** `GET /api/status`, `POST /api/analyze`, `GET/POST /api/trusted-facts`, `GET /api/live-search?q=...`

### Optional: Retrain Classifier & Embeddings

```bash
python -m backend.app.train
```

## Repository Structure

```text
Fake_News_Detector/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI endpoints & static UI mount
│   │   ├── predictor.py         # Sentence-BERT + trusted-fact RAG & gnews inference
│   │   ├── train.py             # Training & .pkl artifact generator
│   │   └── config.py            # Paths, model config & default trusted facts
│   ├── static/                  # HTML/CSS/JS single-page UI served at /
│   └── requirements.txt         # Python dependencies
├── Fake_News_Detection.ipynb    # Experimentation notebook
├── fake_or_real_news.csv        # Training dataset
├── model.pkl                    # Pre-trained classifier
├── label_encoder.pkl            # Class label encoder
├── fact_embeddings.pkl          # Pre-computed trusted-fact vectors
└── trusted_facts.pkl            # Stored reference facts
```
