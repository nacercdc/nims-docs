# NIMS Developer Setup Guide

**Project:** BIIM – National Infodemic Management System (System A)
**Audience:** Backend and mobile developers
**Sprint:** S-00 (Backend Foundation)
**Last updated:** 2026-06-18

---

## Prerequisites

| Tool | Minimum Version | Purpose |
|------|----------------|---------|
| Docker Desktop | 4.30+ | Container runtime |
| Docker Compose | 2.24+ | Local service orchestration |
| Python | 3.12+ | Backend development |
| Node.js | 20 LTS | React Native / tooling |
| Xcode (macOS) | 15+ | iOS development |
| Android Studio | 2023.3+ | Android development |
| Git | 2.40+ | Version control |
| Azure CLI | 2.60+ | Azure deployment |

---

## 1. Repository Structure

```
BIIM/
├── nims-backend/           Django backend (this repo root)
│   ├── config/             Django project (settings, urls, celery, wsgi)
│   ├── apps/               15 bounded-context Django applications
│   ├── common/             Shared utilities (exceptions, pagination, etc.)
│   ├── tests/              Pytest test suite (unit, api, security, load, e2e)
│   ├── scripts/            Management scripts and entrypoint
│   ├── requirements/       Pip requirements (base, dev, test, prod)
│   ├── .github/workflows/  CI/CD pipelines
│   ├── Dockerfile
│   └── docker-compose.yml
├── nims-mobile/            React Native application (Expo bare)
│   ├── src/
│   │   ├── api/            Axios client and API service modules
│   │   ├── navigation/     React Navigation stack/tab navigators
│   │   ├── store/          WatermelonDB schema and database init
│   │   ├── i18n/           i18next with 6 AU language locale files
│   │   ├── screens/        Feature screens (wired in per sprint)
│   │   ├── components/     Shared UI components
│   │   └── types/          Shared TypeScript type definitions
│   └── app.json
├── docs/
│   ├── phase-0/            Domain architecture documents
│   ├── phase-1/            Solution-to-code mapping
│   ├── phase-2/            Backend foundation documents
│   ├── developer/          Developer guides (this file)
│   ├── admin/              Administrator guides
│   └── user/               End-user guides
└── nims-platform-iac/      Terraform IaC (separate repo)
```

---

## 2. Backend – Local Setup

### 2.1 Clone and create .env

```bash
cd nims-backend
cp .env.example .env
# Edit .env with your local values
```

### 2.2 Start all services with Docker Compose

```bash
docker-compose up -d
```

This starts:
- **db** – PostgreSQL 16 on port 5432
- **redis** – Redis 7 on port 6379
- **web** – Django dev server on port 8000 (with auto-reload)
- **celery** – Celery worker (processes background tasks)
- **celerybeat** – Celery Beat scheduler
- **mailpit** – Local SMTP trap (web UI: http://localhost:8025)

### 2.3 Apply migrations

```bash
docker-compose exec web python manage.py migrate
```

### 2.4 Create a superuser

```bash
docker-compose exec web python manage.py createsuperuser
```

### 2.5 Verify the setup

| URL | Expected result |
|-----|----------------|
| http://localhost:8000/health/ | `{"status": "ok"}` |
| http://localhost:8000/api/docs/ | Swagger UI |
| http://localhost:8000/api/schema/ | OpenAPI YAML |
| http://localhost:8000/admin/ | Django admin login |
| http://localhost:8025/ | Mailpit web interface |

---

## 3. Backend – Without Docker (virtualenv)

```bash
cd nims-backend

# Create and activate virtual environment
python3.12 -m venv .venv
source .venv/bin/activate

# Install development dependencies
pip install -r requirements/development.txt

# Set environment variables
export DJANGO_SETTINGS_MODULE=config.settings.development
export DB_PASSWORD=your_local_db_password
# (or source your .env file)

# Run server
python manage.py migrate
python manage.py runserver
```

---

## 4. Running Tests

### 4.1 All tests (full suite)

```bash
# Via Docker
docker-compose -f docker-compose.test.yml run --rm test

# Via pytest locally
pytest
```

### 4.2 Fast unit tests only (no DB)

```bash
pytest -m unit --no-cov -q
```

### 4.3 API tests

```bash
pytest -m api -v
```

### 4.4 Security tests

```bash
pytest -m security -v
```

### 4.5 Coverage report

```bash
pytest --cov=. --cov-report=html
open htmlcov/index.html
```

### 4.6 Specific test file

```bash
pytest tests/unit/test_common_exceptions.py -v
```

---

## 5. Code Quality

### Linting

```bash
ruff check .
ruff check . --fix   # auto-fix where possible
```

### Formatting

```bash
black .
black --check .  # dry run
```

### Type checking

```bash
mypy apps/ common/ config/
```

### Security scan

```bash
bandit -r apps/ common/ config/ -x apps/*/tests/,apps/*/migrations/
```

---

## 6. React Native – Local Setup

### 6.1 Install dependencies

```bash
cd nims-mobile
npm install
```

### 6.2 iOS (macOS only)

```bash
cd ios && pod install && cd ..
npm run ios
```

### 6.3 Android

```bash
npm run android
```

### 6.4 Metro bundler

```bash
npm start
```

### 6.5 Tests

```bash
npm test                   # run once
npm run test:coverage      # with coverage
```

---

## 7. Environment Variables Reference

See `.env.example` in `nims-backend/` for the full list with descriptions.

Key variables:

| Variable | Required | Description |
|----------|----------|-------------|
| `DJANGO_SECRET_KEY` | Yes | Django secret key (50+ chars, random) |
| `DB_PASSWORD` | Yes | PostgreSQL password |
| `REDIS_URL` | Yes | Redis connection URL |
| `OIDC_RP_CLIENT_ID` | Staging/Prod | Entra ID app client ID |
| `AZURE_AI_FOUNDRY_ENDPOINT` | Staging/Prod | AI Foundry private endpoint |
| `FF_AI_PIPELINE_ENABLED` | No | Feature flag – default False |

---

## 8. Feature Flags

Blocked features are controlled via environment variables. Set to `True` in `.env` to enable locally for development:

| Flag | Default | Blocked by |
|------|---------|-----------|
| `FF_DHIS2_PUSH_ENABLED` | `False` | ADL-029 (field mapping TBD) |
| `FF_WHATSAPP_CHANNEL_ENABLED` | `False` | ADL-030 (credentials TBD) |
| `FF_SMS_CHANNEL_ENABLED` | `False` | ADL-030 |
| `FF_SOCIAL_MEDIA_SCANNER_ENABLED` | `False` | OQ-015 (API TBD) |
| `FF_AI_PIPELINE_ENABLED` | `False` | SOI-003 (PII NER validation) |

---

## 9. Git Workflow (Gitflow)

Three separate repositories follow the Gitflow branching model:

| Repo | Purpose |
|------|---------|
| `nims-backend` | Django + DRF backend |
| `nims-mobile` | React Native mobile app |
| `nims-docs` | Architecture and sprint documentation |

### Branch structure

```
main        ← production releases only (protected, requires PR + CI + approval)
develop     ← sprint integration (protected, requires PR + CI pass)
feature/S-NN-<scope>  ← sprint/feature work (branched from develop)
release/X.Y.Z         ← release stabilisation (branched from develop → main + develop)
hotfix/XXX            ← production fixes (branched from main → main + develop)
```

### Sprint workflow

```bash
# 1. Start a sprint branch from develop
git checkout develop && git pull origin develop
git checkout -b feature/S-02-forms

# 2. Commit incrementally
git add apps/forms/
git commit -m "feat(S-02): implement FormDefinition model (BC-003)"

# 3. Push and open PR targeting develop
git push origin feature/S-02-forms
# → open PR: feature/S-02-forms → develop  (squash merge)

# 4. At sprint end, cut a release branch
git checkout develop && git pull
git checkout -b release/0.2.0
# stabilise, bump version, update CHANGELOG
git checkout main  && git merge --no-ff release/0.2.0 && git tag v0.2.0
git checkout develop && git merge --no-ff release/0.2.0
git branch -d release/0.2.0
```

### Hotfix workflow

```bash
git checkout main && git pull
git checkout -b hotfix/fix-token-expiry
# fix, test, commit
git checkout main    && git merge --no-ff hotfix/fix-token-expiry && git tag v0.1.1
git checkout develop && git merge --no-ff hotfix/fix-token-expiry
git branch -d hotfix/fix-token-expiry
```

### CI/CD mapping

| Branch | PR validation | Docker build | Deploy |
|--------|--------------|-------------|--------|
| `feature/*` | ✅ on PR open/sync | ❌ | ❌ |
| `develop` | ✅ on PR to develop | ✅ on push | → **staging** (auto) |
| `main` | ✅ on PR to main | ✅ on push | → **production** (requires approval) |

### Commit convention

```
type(scope): short description

Types: feat, fix, test, docs, chore, refactor, perf, ci, revert
Scope: sprint tag or app name

feat(S-02): implement FormDefinition model (BC-003)
fix(users): correct token expiry validation
test(S-02): add form versioning tests
docs(S-02): Sprint S-02 technical record
chore(ci): add production deploy job to build-scan.yml
```

### PR requirements

- CI must be green (lint, tests ≥80% coverage, OpenAPI schema valid, Trivy clean)
- At least 1 reviewer approval
- No unresolved review comments
- Feature → develop: squash merge
- Release/hotfix → main: merge commit, tag with `vX.Y.Z`

---

## 10. Security Notes

- **Never commit `.env`** – it is in `.gitignore`
- **PII scrubbing** (`NIMS_PII_SCRUBBING_ENABLED`) must be `True` in all non-local environments
- **Signal content is immutable** – do not add endpoints that modify `content` or `raw_text` fields on existing signals
- **Audit records are INSERT-only** – the `AuditEvent` model enforces this at the model layer; a DB trigger enforces it at the database layer (wired in Sprint S-01)
- **API tokens** are stored as bcrypt hashes – plaintext tokens exist only in the create response and are never persisted

---

## 11. Troubleshooting

### Docker: port already in use

```bash
docker-compose down
lsof -ti:5432 | xargs kill  # kill any local postgres
docker-compose up -d
```

### Migrations out of sync

```bash
docker-compose exec web python manage.py showmigrations
docker-compose exec web python manage.py migrate
```

### Coverage below 80%

```bash
pytest --cov=. --cov-report=term-missing 2>&1 | grep "FAIL"
```
This shows which files are below the threshold.

### OpenAPI schema warnings

```bash
python manage.py spectacular --file /dev/null --validate
```
