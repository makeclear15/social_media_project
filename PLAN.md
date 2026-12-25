# Project Roadmap & Hosting Plan (`social_media_project`)

**Current Status:** On Hold / In Pipeline (working locally at `F:\social_media_project`, initial code pushed to GitHub).

## Phase 1: Schema & Security Cleanup
- [ ] Generate and apply pending migration (`0021_alter_following_id`) via `python manage.py makemigrations` and `migrate`.
- [ ] Migrate custom `Users.password` storage to Django's built-in password hashing (`make_password` / `check_password`) or `django.contrib.auth.models.User`.
- [ ] Add unit tests for models, views, and core user/admin flows in `socialmedia/tests.py`.
- [ ] Set `DJANGO_DEBUG=False` and configure `DJANGO_SECRET_KEY` via environment secrets for production.

## Phase 2: Database & Media Persistence (Required for Cloud Hosting)
- [ ] **Database:** Migrate from local SQLite (`db.sqlite3`) to a managed PostgreSQL or MySQL database (or export/import existing `socialmedia01` MySQL data if needed).
- [ ] **Media Uploads:** Configure object storage (e.g., **Cloudflare R2** via `django-storages` + `boto3`) so user-uploaded images/videos in `media/` persist across container restarts.

## Phase 3: Hosting Decision (Cloudflare)
Choose one of the following when resuming from the pipeline:
1. **Option A — Cloudflare Tunnel (`cloudflared`) [Free / Quickest]:**
   - Keep SQLite and local `media/` on disk.
   - Install `cloudflared` and expose `http://127.0.0.1:8000` through a `*.trycloudflare.com` or custom Cloudflare domain.
2. **Option B — Cloudflare Containers (Workers + Docker) [24/7 Edge]:**
   - Requires Workers Paid plan (\$5/month), Docker Desktop, external DB, and R2 media storage from Phase 2.
   - Deploy using the existing `Dockerfile` via `cf` CLI.
3. **Option C — Free PaaS + Cloudflare Proxy:**
   - Host the Docker/Gunicorn app on Render/Railway/PythonAnywhere and route traffic through Cloudflare DNS/Proxy for HTTPS, caching, and DDoS protection.
