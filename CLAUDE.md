# CLAUDE.md — MedTrain AI

> Ce fichier est le contexte principal du projet. Claude Code doit le lire à chaque session avant toute action.

---

## Vision du projet

**MedTrain AI** est une plateforme éducative de diagnostic médical par IA, destinée aux étudiants en médecine et aux professeurs universitaires.

- Les **professeurs** créent des exercices et des examens basés sur des datasets d'images médicales.
- Les **étudiants** s'entraînent à diagnostiquer des images, reçoivent un score et un feedback détaillé sur leurs erreurs.
- Trois domaines médicaux fixes : **Radiologie** (Pneumonie), **Dermatologie** (Mélanome), **Ophtalmologie** (Rétinopathie diabétique).
- Les modèles ML sont des modèles **pré-entraînés HuggingFace**, pas de fine-tuning custom.
- L'application existe en deux versions : **web** (Django + React) et **mobile** (Kotlin/Android).

---

## Stack technique

| Composant | Technologie |
|---|---|
| Backend | Django 5 + Django REST Framework |
| Base de données | PostgreSQL |
| Authentification | JWT (simplejwt) + OAuth2 institutionnel (django-allauth) |
| Stockage fichiers | MinIO (self-hosted) ou AWS S3 |
| Tâches async | Celery + Redis |
| IA / ML | HuggingFace Transformers + PyTorch (modèles pré-entraînés) |
| Base analytique | SQLite (logs ETL + métriques ML, séparée du transactionnel) |
| Frontend web | React + DM Sans / Syne (design SaaS épuré, palette teal) |
| Mobile | Kotlin / Android |
| DevOps | Docker + Docker Compose, CI/CD GitHub Actions |

---

## Structure du projet

```
medtrain/
├── CLAUDE.md                  ← CE FICHIER
├── docs/
│   ├── architecture.md
│   ├── models.md
│   ├── api_endpoints.md
│   ├── auth.md
│   ├── ai_pipeline.md
│   └── randomization.md
│
├── backend/
│   ├── config/
│   │   ├── settings/
│   │   │   ├── base.py
│   │   │   ├── dev.py
│   │   │   └── prod.py
│   │   ├── urls.py
│   │   └── celery.py
│   │
│   ├── apps/
│   │   ├── accounts/          # Auth, utilisateurs, rôles
│   │   ├── courses/           # Cours magistraux (PDF/vidéo)
│   │   ├── exercises/         # Exercices + randomisation images
│   │   ├── exams/             # Examens notés + tentatives
│   │   ├── datasets/          # Upload et traitement datasets
│   │   ├── ai_models/         # Modèles IA par maladie
│   │   ├── results/           # Scores, feedback, erreurs
│   │   └── badges/            # Gamification
│   │
│   ├── ml/
│   │   ├── trainer.py         # Pipeline fine-tuning
│   │   ├── predictor.py       # Inférence + Grad-CAM
│   │   └── registry.py        # Gestion modèles sauvegardés
│   │
│   └── tasks/
│       ├── training_tasks.py
│       └── notification_tasks.py
│
├── frontend/                  # React app
├── mobile/                    # Kotlin Android app
└── docker-compose.yml
```

---

## Rôles utilisateurs

| Rôle | Permissions |
|---|---|
| **Admin** | Gérer comptes, approuver profs, accès total |
| **Professeur** | Créer exercices/examens, uploader datasets, voir résultats étudiants |
| **Étudiant** | Accéder aux exercices/examens, voir sa progression, débloquer badges |

---

## Authentification

Deux modes coexistent dans le même système JWT :

1. **Email + Password classique**
   - Via DRF + simplejwt
   - Validation du domaine email optionnelle (ex. @ensias.ma uniquement)

2. **OAuth2 institutionnel** (Google Workspace / Microsoft Azure AD)
   - Via django-allauth
   - Le callback OAuth2 génère un JWT identique au mode classique
   - Aucune différence côté client après connexion

Endpoints :
```
POST /api/auth/login/           → email + password → JWT
POST /api/auth/refresh/         → refresh token
POST /api/auth/register/        → inscription classique
GET  /api/auth/oauth/google/    → redirect OAuth2
GET  /api/auth/oauth/callback/  → callback → JWT
```

---

## Modèles de données principaux

```python
# accounts/models.py
class User(AbstractUser):
    role = CharField(choices=['admin', 'prof', 'etudiant'])
    etablissement = CharField()
    avatar = ImageField()

# datasets/models.py
class Dataset(Model):
    prof = ForeignKey(User)
    maladie = CharField()
    fichier_zip = FileField()   # stocké S3/MinIO
    statut = CharField(choices=['uploaded', 'processing', 'ready', 'error'])
    created_at = DateTimeField()

class Image(Model):
    dataset = ForeignKey(Dataset)
    chemin = CharField()        # chemin S3
    label = CharField(choices=['malade', 'sain'])

# exercises/models.py
class Exercise(Model):
    prof = ForeignKey(User)
    maladie = CharField()
    dataset = ForeignKey(Dataset)
    difficulte = CharField(choices=['facile', 'moyen', 'difficile'])
    actif = BooleanField()
    cours = ForeignKey('courses.Course', null=True)  # cours lié optionnel

class ExamConfig(Model):
    exercise = ForeignKey(Exercise)
    est_examen = BooleanField()          # False = practice libre
    max_tentatives = IntegerField()      # null = illimité
    deadline = DateTimeField(null=True)
    duree_minutes = IntegerField()
    nb_images = IntegerField(default=10)

# results/models.py
class Attempt(Model):
    etudiant = ForeignKey(User)
    exercise = ForeignKey(Exercise)
    score = FloatField()
    mode = CharField(choices=['practice', 'exam'])
    date = DateTimeField()
    duree_reelle = IntegerField()        # secondes

class ImageResult(Model):
    attempt = ForeignKey(Attempt)
    image = ForeignKey(Image)
    reponse_etudiant = CharField()
    reponse_modele = CharField()
    correct = BooleanField()
    gradcam_path = CharField(null=True)  # chemin S3 image Grad-CAM

# ai_models/models.py
class DiseaseModel(Model):
    maladie = CharField()
    version = IntegerField()
    chemin_fichier = CharField()         # chemin S3 .pth
    accuracy = FloatField()
    mlflow_run_id = CharField()
    actif = BooleanField()
    date_entrainement = DateTimeField()

# badges/models.py
class Badge(Model):
    nom = CharField()
    description = CharField()
    icone_svg = TextField()
    condition_type = CharField()         # 'premier_exo', 'streak', 'score_parfait', etc.
    condition_seuil = IntegerField()

class UserBadge(Model):
    etudiant = ForeignKey(User)
    badge = ForeignKey(Badge)
    date_obtention = DateTimeField()
```

---

## Logique de randomisation des images

À chaque session d'exercice, le système génère un pool d'images en **évitant de répéter les images récemment vues** :

```python
def get_exercise_images(student, exercise, n=10):
    all_images = Image.objects.filter(dataset=exercise.dataset)
    
    # Récupérer les images vues dans les 3 dernières tentatives
    recent_ids = ImageResult.objects.filter(
        attempt__student=student,
        attempt__exercise=exercise
    ).order_by('-attempt__date')[:3 * n].values_list('image_id', flat=True)
    
    unseen = all_images.exclude(id__in=recent_ids)
    
    if unseen.count() >= n:
        return unseen.order_by('?')[:n]
    else:
        fresh = list(unseen)
        seen = list(all_images.filter(id__in=recent_ids).order_by('?')[:n - len(fresh)])
        return random.sample(fresh + seen, min(n, len(fresh + seen)))
```

Règle : images malade / sain **équilibrées** dans chaque session (50/50 par défaut).

---

## Pipeline ETL (Celery async)

3 domaines fixes avec modèles HuggingFace pré-chargés :

| Domaine | Pathologie | Modèle HuggingFace | Adaptateur |
|---|---|---|---|
| Radiologie | Pneumonie | nickmuchi/vit-finetuned-chest-xray-pneumonia | chest_adapter (256x256, gris) |
| Dermatologie | Mélanome | anonymous-german-shepherd/skin-cancer | skin_adapter (224x224, RGB) |
| Ophtalmologie | Rétinopathie | modèle HuggingFace équivalent | fundus_adapter (299x299, RGB) |

Étapes :
1. Prof uploade images (ZIP) → lié à un domaine fixe
2. Celery : Extract → Validate → Transform (adaptateur) → Load
3. PostgreSQL : images originales + préprocessées
4. SQLite : logs ETL structurés (pipeline_run_id, step, status, duration_ms)
5. Inférence HuggingFace à la demande (modèles en cache local ml_cache/)

---

## Endpoints API principaux

```
# Auth
POST   /api/auth/login/
POST   /api/auth/refresh/
POST   /api/auth/register/

# Exercises
GET    /api/exercises/                   → liste (filtrée par rôle)
POST   /api/exercises/                   → créer (prof)
PATCH  /api/exercises/{id}/
GET    /api/exercises/{id}/start/        → session avec images randomisées

# Attempts
POST   /api/attempts/                    → soumettre tentative
GET    /api/attempts/{id}/feedback/      → score + erreurs + Grad-CAM

# Datasets
POST   /api/datasets/upload/             → upload → trigger Celery
GET    /api/datasets/{id}/status/        → progression entraînement

# Résultats
GET    /api/results/me/                  → progression étudiant
GET    /api/results/exercise/{id}/       → stats prof

# Badges
GET    /api/badges/me/                   → badges débloqués + à débloquer

# Cours
POST   /api/courses/                     → upload cours (PDF/vidéo)
GET    /api/courses/{id}/
```

---

## Conventions de code

- **Python** : PEP8, snake_case, docstrings sur toutes les vues et services
- **Django** : une app = une responsabilité, logique métier dans `services.py` (pas dans les vues)
- **Tests** : pytest-django, coverage minimum 70% sur les apps critiques (accounts, exercises, results)
- **Commits** : Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`)
- **Branches** : `main` (prod), `dev` (intégration), `feature/nom-feature`

---

## État d'avancement

### Phase 1 — Structure générale (✅ TERMINÉE)

> **205 tests passing, 0 lint errors** (flake8 + pytest-cov, coverage > 70% sur toutes les apps critiques).

- [x] Setup Django + DRF + PostgreSQL
- [x] Auth JWT + OAuth2 (django-allauth)
- [x] App accounts (User, rôles)
- [x] App exercises (Exercise, ExamConfig)
- [x] App datasets (upload, validation)
- [x] App results (Attempt, ImageResult)
- [x] App badges (Badge, UserBadge)
- [x] App courses (upload PDF/vidéo)
- [x] Logique randomisation images
- [x] Tests unitaires Phase 1
- [x] Docker Compose (backend + PostgreSQL + Redis + MinIO)
- [x] CI/CD GitHub Actions

### Phase 2 — Intégration IA
- [ ] Chargement modèles HuggingFace + cache local (ml_cache/)
- [ ] Adaptateurs preprocessing par domaine (chest, skin, fundus)
- [ ] Inférence HuggingFace sur images préprocessées
- [ ] Base SQLite analytique (ETLLog, ModelMetric)
- [ ] Feedback étudiant (score de confiance ML)
- [ ] Dashboard analytique prof (SQLite queries)
- [ ] Tests de performance (Locust)

---

## Décisions d'architecture importantes

1. **Django plutôt que FastAPI** : ORM, admin panel, permissions et allauth sont intégrés — gain de temps significatif pour un PFA.
2. **Celery obligatoire** : l'entraînement IA ne peut pas bloquer une requête HTTP. Toujours asynchrone.
3. **Un modèle par maladie** : isolation propre, pas de modèle multi-classe global.
4. **Grad-CAM à la demande** : calculé uniquement sur les erreurs, pas sur toute la session.
5. **JWT unifié** : OAuth2 et login classique produisent le même token — le client React/Kotlin ne fait pas de différence.
6. **MinIO en dev, S3 en prod** : même interface boto3, zéro changement de code.

---

## Variables d'environnement requises

```env
# Django
SECRET_KEY=
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=postgresql://user:pass@localhost:5432/medtrain

# JWT
JWT_ACCESS_TOKEN_LIFETIME_MINUTES=60
JWT_REFRESH_TOKEN_LIFETIME_DAYS=7

# OAuth2
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
MICROSOFT_CLIENT_ID=
MICROSOFT_CLIENT_SECRET=
ALLOWED_EMAIL_DOMAINS=ensias.ma,um5.ac.ma   # laisser vide = tous les domaines

# Redis / Celery
REDIS_URL=redis://localhost:6379/0

# Stockage
STORAGE_BACKEND=minio   # ou 's3'
MINIO_ENDPOINT=localhost:9000
MINIO_ACCESS_KEY=
MINIO_SECRET_KEY=
MINIO_BUCKET=medtrain
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_S3_BUCKET=

# MLflow
MLFLOW_TRACKING_URI=http://localhost:5000
MODEL_ACCURACY_THRESHOLD=0.80
```
