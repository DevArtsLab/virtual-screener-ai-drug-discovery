---
title: VirtualScreener
emoji: 🧬
colorFrom: blue
colorTo: purple
sdk: docker
app_port: 8000
pinned: false
---

# VirtualScreener — AI Drug Discovery Platform

AI-powered virtual screening: upload a protein PDB + compound library → ranked
binding-affinity predictions via a 3-tier ML + physics pipeline.

## Screenshots

![Home](docs/screenshots/Screenshot%202026-05-08%20at%203.31.08%E2%80%AFPM.png)
![Results](docs/screenshots/Screenshot%202026-10-29%20at%2012.59.59%E2%80%AFAM.png)

## Live deployment

- **Hugging Face Spaces:** https://amirolyaei-virtualscreener.hf.space
  (Docker SDK, `amirolyaei/virtualscreener`). Free tier hibernates after ~48h idle;
  first request wakes it (~1-2 min cold start).
- Moving the Space under the `devartslab` org is blocked: HF requires a
  Team/Enterprise plan for orgs to run Docker Spaces.
- **Railway:** project `keen-adventure` (backend deploy). Trial expired —
  deploy blocked pending a paid plan; would also need `HF_STATIC=1` to serve
  the SPA plus the public domain pointed at port 8000.

## Try it without files

The Home page has a **Run demo dataset** button: it instantly shows the results
of the full pipeline on a bundled sample — KEAP1 Kelch domain (PDB 4L7B), the
sensor that switches on cellular antioxidant defenses, vs a 12-compound library
of dietary NRF2 activators (sulforaphane, resveratrol, curcumin, EGCG, and
friends) — and lands on the same results view as a real upload. Results are
precomputed
(`backend/app/sample_data/sample_results.json`) so the demo costs zero compute;
if that file is removed, `POST /api/sample/screen` falls back to running the
live pipeline. API: `GET /api/sample` (metadata), `POST /api/sample/screen`.

## Pipeline

| Tier  | Tool                                   | Task                                                |
| ----- | -------------------------------------- | --------------------------------------------------- |
| **1** | RDKit                                  | Lipinski Ro5 + PAINS filter, 2D SVG rendering       |
| **2** | Chemprop D-MPNN + DeepChem AttentiveFP | ML binding affinity (pIC50), MC-Dropout uncertainty |
| **3** | AutoDock Vina                          | Physics-based docking, 3D pose generation           |

ML checkpoints are optional: without `models/chemprop_bindingdb.pt` and
`models/attentivefp/`, tier 2 falls back to a fingerprint-similarity heuristic
and tier 3 still runs real Vina docking.

## Input formats

| File             | Format                   | Notes                            |
| ---------------- | ------------------------ | -------------------------------- |
| Protein          | `.pdb`                   | From RCSB or AlphaFold           |
| Compound library | `.smi` / `.txt` / `.csv` | One `SMILES name` per line       |
| Compound library | `.sdf`                   | Standard SDF with molecule names |

Upload caps: 25 MB protein, 50 MB library, 5,000 molecules per job
(`MAX_*` env vars in `app/core/config.py`).

Example `library.smi`:

```
CC(=O)Oc1ccccc1C(=O)O aspirin
CN1C=NC2=C1C(=O)N(C(=O)N2C)C caffeine
CC(C)Cc1ccc(cc1)C(C)C(=O)O ibuprofen
```

## Model checkpoints

- **Chemprop D-MPNN:** `backend/models/chemprop_bindingdb.pt` — a real MPNN
  trained on ~1.5k ChEMBL binding activities (val_loss 0.57). Gitignored on
  GitHub; deployed to the HF Space via git-LFS. Mount `backend/models/` as a
  volume locally (compose does) — without it tier 2 falls back to the
  fingerprint heuristic. Retrain: `chemprop train -i data.csv -s smiles
--target-columns pic50`.
- **DeepChem AttentiveFP:** checkpoints load from
  `backend/models/attentivefp/` when present.

## Stack

- **Backend:** FastAPI on Python 3.11 (DeepChem caps the stack at 3.11).
  Latest-stable pins — fastapi 0.162, chemprop 2.3.1, deepchem 2.8.0,
  rdkit 2026.03.x, meeko 0.8 + gemmi, scipy 1.17.1.
- **Compute:** `torch 2.15.0+cpu` / `torchvision` — CPU-only wheels via
  `download.pytorch.org/whl/cpu`; the image does not ship multi-GB CUDA deps.
- **Docking:** system `autodock-vina` binary + `openbabel` (apt), `meeko` ligand prep.
- **Frontend:** React 19 + Vite + Tailwind, NGL 3D viewer, nginx static serving.
- **Jobs:** async job store persisted to SQLite (`backend/data/jobs.db`, volume-
  mounted in compose) — `POST /api/screen` returns 202 + job_id, poll
  `GET /api/jobs/{id}`; results via `GET /api/molecules/{id}`, pose + CSV
  export endpoints. Jobs survive restarts; bounded at 100 jobs / 24 h TTL.
- **Rate limit:** compute endpoints (`POST /screen`, `POST /sample/screen`)
  are capped at 10 jobs/minute per IP (429 + `Retry-After`), and each IP may
  hold at most 2 simultaneously active jobs (`MAX_CONCURRENT_JOBS_PER_IP`).
  Upload caps (25 MB protein, 50 MB library, 5,000 molecules) still apply.

## Quick start (Docker)

```bash
docker compose up --build
```

- Frontend: http://localhost:3000 · Backend API docs: http://localhost:8000/docs

The root `Dockerfile` is the Hugging Face Spaces build (frontend built in-image,
FastAPI serves the SPA on :8000); `docker-compose.yml` runs the split
backend+frontend dev stack.

## Local development

### Backend

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
pnpm install
pnpm dev      # Vite dev server
```

## Operations

Regenerate the hash-locked Docker requirements after changing `backend/requirements.txt`:

```bash
cd backend
docker run --rm -v "$PWD:/work" -w /work python:3.11-slim sh -c 'python -m pip install --quiet pip-tools && pip-compile --allow-unsafe --generate-hashes --output-file requirements-lock.txt requirements.txt'
```

```bash
# Stack control (run from repo root)
docker compose ps                  # what's running
docker compose stop frontend       # stop one service
docker compose start frontend
docker compose restart backend
docker compose logs -f backend     # tail logs
docker compose down                # tear down whole stack
docker compose up -d --build       # rebuild + start

# UI iteration without Docker rebuilds
cd frontend && pnpm dev            # http://localhost:5173, hot reload,
                                   # /api proxies to the dockerized backend

# Disk cleanup
docker builder prune -af           # drop build cache (safe, slow next build)
docker image prune -a              # drop unused tagged images

# Offline backup / restore
docker save virtual-screener-ai-drug-discovery-backend \
  virtual-screener-ai-drug-discovery-frontend | gzip > virtualscreener-images.tar.gz
gunzip -c virtualscreener-images.tar.gz | docker load
```

Runtime needs no network. Rebuilds pull from Docker Hub, Debian mirrors, and
PyPI; the image tarball + repo is a fully offline restore path.

Env knobs (backend): `MAX_JOBS`, `JOB_TTL_HOURS`, `RATE_LIMIT_JOBS`,
`RATE_LIMIT_WINDOW_SECONDS`, `MAX_CONCURRENT_JOBS_PER_IP`, `MAX_MOLECULES`,
`MAX_PROTEIN_BYTES`, `MAX_LIBRARY_BYTES`, `VINA_EXHAUSTIVENESS`, `VINA_TOP_K`.

## Deployment notes

- **HF Spaces:** root Dockerfile rebuilds on push to `main` of
  `hf.co/spaces/amirolyaei/virtualscreener`. Fine-grained tokens may lack git
  push scope — the REST commit API
  (`POST /api/spaces/{id}/commit/main`, binaries via git-LFS) works instead.
- **Railway:** deploy from the repo Dockerfile or `backend/Dockerfile`. Railway
  supports always-on services (no execution ceiling; 15-min per-request cap,
  fine here since jobs are async-polled), persistent volumes, managed
  PostgreSQL/MySQL/Redis, and `railway ssh` container access.

## Repo layout

```
backend/            FastAPI app (routers, services, pipeline)
  app/sample_data/  bundled demo dataset (protein + library + precomputed results)
frontend/           React + Vite + Tailwind SPA
docs/screenshots/   UI screenshots
Dockerfile          HF Spaces all-in-one image
docker-compose.yml  local two-service dev stack
```
