# CLAUDE.md — MedTrain AI

> Ce fichier est le contexte principal du projet. Claude Code doit le lire à chaque session avant toute action.

---

## Vision du projet

**MedTrain AI** est une plateforme éducative de diagnostic médical par IA, destinée aux étudiants en médecine et aux professeurs universitaires.

- Les **professeurs** créent des exercices basés sur des datasets d'images médicales (upload ZIP d'images brutes).
- Les **étudiants** s'entraînent à diagnostiquer des images, reçoivent un score et un feedback avec le score de confiance du modèle ML.
- Trois domaines médicaux fixes : **Radiologie** (Pneumonie), **Dermatologie** (Mélanome), **Ophtalmologie** (Rétinopathie diabétique).
- Le modèle ML est la vérité de référence — pas de correction manuelle.

---

## Stack technique

| Composant | Technologie |
|---|---|
| Backend | Django 5 + Django REST Framework |
| Base de données principale | PostgreSQL |
| Base analytique | SQLite (logs ETL + métriques ML) |
| Authentification | JWT (simplejwt) + OAuth2 (django-allauth) |
| Stockage fichiers | MinIO (self-hosted, compatible S3) |
| Tâches async | Celery + Redis |
| ML / IA | HuggingFace Transformers + PyTorch 2.6.0+cpu (CPU only) |
| Frontend | React + Vite + TailwindCSS |
| Containerisation | Docker + Docker Compose |

---

## Modèles ML par domaine (FIXES)

| Domaine | Modèle HuggingFace | Statut |
|---|---|---|
| Radiologie | nickmuchi/vit-finetuned-chest-xray-pneumonia | ✅ Fonctionnel |
| Dermatologie | SeyedAli/Melanoma-Classification | ✅ Fonctionnel |
| Ophtalmologie | BLOQUÉ — aucun modèle compatible trouvé | ❌ |

Les modèles sont en cache dans `/app/ml_cache/`. Variables `TRANSFORMERS_OFFLINE=1` et `HF_HUB_OFFLINE=1` forcent le chargement local.

---

## Flux ETL complet

```
Professeur uploade ZIP d'images brutes (pas de sous-dossiers requis)
    ↓ Celery task process_dataset_zip() déclenché automatiquement
    ↓ Pour chaque image : EXTRACT → VALIDATE → TRANSFORM → LOAD
    ↓ ML inference → label auto (malade/sain) pendant ETL
    ↓ Upload vers MinIO via boto3
    ↓ Dataset statut → 'ready'
    ↓ Professeur crée exercice
    ↓ Étudiant fait session → ML inference sur chaque réponse → confidence score
    ↓ Résultats affichés avec scores de confiance
```

---

## État d'avancement réel

### ✅ COMPLÉTÉ ET FONCTIONNEL

- Setup complet Docker (Django, Celery, PostgreSQL, Redis, MinIO)
- Auth JWT + OAuth2
- 205 tests unitaires passants, coverage > 70%
- Pipeline ETL complet avec upload MinIO réel via boto3
- ML inference Radiologie ✅ et Dermatologie ✅
- Confidence score dans résultats session
- Interface étudiant : session diagnostic, résultats
- Interface professeur : upload dataset, création exercice
- Images affichées depuis MinIO

### ❌ NON IMPLÉMENTÉ (à faire)

**1. Système de gamification (PRIORITÉ HAUTE) :**
- Modèle `StudentDomainScore` (student, domain, score, last_session_date)
- Points après chaque session : >=90%→+50, >=70%→+30, >=50%→+10, <50%→+0
- Pénalité inactivité : -5 pts/jour après 7 jours sans session (pas de cap)
- Badges par domaine : Débutant(10) / Praticien(100) / Diagnosticien(300) / Expert(500) / Maître(1000)
- Badges sur profil étudiant groupés par domaine
- Dashboard professeur : score + badge + last_login par étudiant

**2. Dashboard analytique professeur** (images difficiles, scores détaillés)

**3. Interface administrateur** (gestion comptes, registre ML, logs ETL)

**4. Ophtalmologie** (trouver modèle HF compatible)

---

## Décisions d'architecture importantes

1. **PyTorch CPU uniquement** — torch==2.6.0+cpu, numpy<2.0.0. Ne JAMAIS utiliser CUDA.
2. **ML label automatique** — le professeur uploade des images brutes, le ML prédit malade/sain pendant ETL.
3. **MinIO obligatoire** — les fichiers sont stockés dans MinIO via boto3, pas dans Django FileField local.
4. **Celery obligatoire** — tout traitement ETL est asynchrone.
5. **TRANSFORMERS_OFFLINE=1** — modèles chargés depuis cache local uniquement.

---

## Comptes de test

- Admin : admin@test.com / achraf2!4
- Professeur : professor@test.com / achraf2!4
- Étudiant : student@test.com / achraf2!4

## Accès

- Frontend : http://localhost:5173
- API : http://localhost:8000
- Admin Django : http://localhost:8000/admin
- MinIO : http://localhost:9001 (minioadmin/minioadmin)
