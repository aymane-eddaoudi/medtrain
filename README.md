# MedTrain AI

[![CI](https://github.com/aymane-eddaoudi/medtrain/actions/workflows/ci.yml/badge.svg)](https://github.com/aymane-eddaoudi/medtrain/actions/workflows/ci.yml)

A medical imaging training platform: professors upload raw image datasets, a machine learning pipeline labels
them automatically, and students practice diagnosing the images with feedback based on the model's confidence score.

Final-year engineering project (PFA) at ENSIAS, built by a team of two (Aymane Eddaoudi and Achraf).

## What the project does

- **Automated ETL pipeline:** a professor uploads a ZIP of raw images. A Celery task extracts, validates and
  transforms each image, runs ML inference to label it, then loads it into MinIO object storage (S3 compatible).
- **ML inference with pre-trained vision models:** Hugging Face Vision Transformers classify each image and
  return a confidence score used in student feedback. Grad-CAM heatmaps help explain predictions.
- **Analytics:** ETL audit logs, model performance metrics and per-exercise KPIs for professors and admins.
- **Training sessions:** students diagnose randomized image sets and receive a score with per-image feedback.

## ML models

| Domain | Hugging Face model | Status |
|---|---|---|
| Radiology (pneumonia) | `nickmuchi/vit-finetuned-chest-xray-pneumonia` | Working |
| Dermatology (melanoma) | `SeyedAli/Melanoma-Classification` | Working |
| Ophthalmology (diabetic retinopathy) | placeholder | No compatible model found yet |

Models run on CPU (PyTorch) and are loaded from a local cache, so inference works offline.

## Stack

| Layer | Tech |
|---|---|
| ML | PyTorch (CPU), Hugging Face Transformers, Grad-CAM |
| Data pipeline | Celery + Redis (async ETL), MinIO via boto3 |
| Backend API | Django + Django REST Framework |
| Database | PostgreSQL |
| Auth | JWT + OAuth2 (Google / Microsoft) |
| Frontend | React + Vite + Tailwind CSS |
| Quality | GitHub Actions CI (flake8 + pytest), 300+ automated tests, Locust load tests |
| Infrastructure | Docker + Docker Compose |

## Quick start (Docker)

```bash
# 1. Copy env template and fill in required values
cp .env.example .env

# 2. Start the full dev stack (Postgres, Redis, MinIO, Django, Celery)
docker compose up --build

# 3. Create a superuser
docker compose exec django python manage.py createsuperuser

# API is available at http://localhost:8000
# MinIO console at http://localhost:9001  (user/pass from .env)
```

## Running tests locally

```bash
cd backend
python -m pytest apps/ -q
```

## Project structure

```
medtrain/
├── backend/
│   ├── apps/        Django apps (datasets, exercises, results, analytics, ...)
│   ├── ml/          Model registry, adapters, predictor, Grad-CAM
│   └── tasks/       Celery tasks
├── frontend/        React app
├── locustfile.py    Load tests
└── docker-compose.yml
```

## API overview

| Endpoint | Description |
|---|---|
| `POST /api/auth/login/` | Email + password → JWT |
| `POST /api/auth/register/` | Create account |
| `GET  /api/exercises/` | List active exercises |
| `GET  /api/exercises/{id}/start/` | Get randomised image session |
| `POST /api/attempts/` | Submit answers → score |
| `GET  /api/attempts/{id}/feedback/` | Per-image breakdown + course recommendation |
| `GET  /api/results/me/` | Student progression history |
| `GET  /api/results/exercise/{id}/` | Professor exercise statistics |
| `GET  /api/badges/me/` | Earned + available badges |
| `POST /api/courses/upload/` | Upload course PDF / video |
| `GET  /api/courses/` | List courses (filterable by `?maladie=`) |
| `POST /api/datasets/upload/` | Upload image dataset (.zip) |
| `GET  /api/analytics/etl-logs/` | ETL pipeline audit log (admin) |
| `GET  /api/analytics/model-metrics/` | HuggingFace model performance (prof/admin) |
| `GET  /api/analytics/dashboard/prof/` | Per-exercise KPIs + confidence trends |
| `GET  /api/analytics/dashboard/admin/` | Global platform statistics |

---

## Performance tests (Locust)

The `locustfile.py` at the project root runs three weighted scenarios against a
live backend: student exercise sessions (60 %), professor dataset uploads (30 %),
and admin analytics polling (10 %).

**Target:** 50 concurrent users, p95 response time < 2 000 ms.

### Prerequisites

1. A running MedTrain backend (`docker compose up --build`)
2. Locust installed (`pip install locust>=2.24.0`)
3. Seed test users (run once):

```bash
cd backend
python manage.py shell -c "
from django.contrib.auth import get_user_model
User = get_user_model()
for email, role in [
    ('student@medtrain.local', 'etudiant'),
    ('prof@medtrain.local',    'prof'),
    ('admin@medtrain.local',   'admin'),
]:
    if not User.objects.filter(email=email).exists():
        u = User(email=email, username=email, role=role)
        u.set_password('testpass123')
        u.save()
print('Seed users ready.')
"
```

4. At least one active exercise with images (create via the admin panel or API).

### Running Locust

```bash
# Interactive web UI - open http://localhost:8089 and set users/spawn-rate
locust -f locustfile.py --host=http://localhost:8000

# Headless (CI/CD) - staged ramp-up via MedTrainLoadShape, 5-minute run
locust -f locustfile.py --host=http://localhost:8000 --headless

# Simple constant load (overrides the built-in shape)
locust -f locustfile.py --host=http://localhost:8000 \
       --users=50 --spawn-rate=5 --run-time=3m --headless

# Custom credentials
export LOCUST_STUDENT_EMAIL=myuser@example.com
export LOCUST_STUDENT_PASSWORD=mypassword
locust -f locustfile.py --host=http://localhost:8000 --headless
```

### Load shape (default)

| Phase | Duration | Users | Spawn rate |
|---|---|---|---|
| Ramp up (low) | 0 – 30 s | 0 → 10 | 2/s |
| Ramp up (mid) | 30 – 90 s | 10 → 30 | 4/s |
| Ramp up (full) | 90 – 150 s | 30 → 50 | 5/s |
| Steady state | 150 – 270 s | 50 | - |
| Cool down | 270 – 300 s | 50 → 0 | 10/s |

### Interpreting results

Key metrics to watch in the Locust report:

| Metric | Target |
|---|---|
| p95 response time | < 2 000 ms |
| Failure rate | < 1 % |
| `/api/attempts/` p95 | < 3 000 ms (includes ML inference) |
| `/api/datasets/upload/` p95 | < 5 000 ms (Celery async, returns immediately) |

A high p95 on `/api/attempts/` indicates that the HuggingFace model is not
cached and needs warm-up. Send a few requests before measuring steady-state
performance.
