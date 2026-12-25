# Social Media Project (`social_media_project`)

Mini Instagram-style social media web application built with Django.

## 1. Expected Outcomes
- **User Portal:** Sign up, log in/out, create/edit/delete/save posts (images/videos), view feed from followed users, like/comment/report posts, follow/unfollow/remove users, search profiles, and manage user profile.
- **Admin Portal:** Admin login/signup, user & profile CRUD (search/sort), view/delete user posts, review/delete reported posts, and analytics charts (`/charts`).
- **Local & Cloud Readiness:** Runs locally via `.venv` + SQLite (`db.sqlite3`) and includes `Dockerfile`, `requirements.txt`, WhiteNoise static serving, and proxy/CSRF headers for Cloudflare Tunnel or container hosting.

## 2. Where to Check
- **Local Workspace:** `F:\social_media_project` (copied from `E:\MCA\Internship\Social Media Application\Django\social_media_project`)
- **GitHub Repository:** https://github.com/makeclear15/social_media_project (`main` branch)
- **Virtual Environment:** `F:\social_media_project\.venv` (Python 3.14, Django 6.1.4, Pillow, WhiteNoise, Gunicorn)
- **Run Locally:**
  ```powershell
  cd F:\social_media_project
  .\.venv\Scripts\python.exe manage.py runserver 8000
  ```
- **System Check:** `.\.venv\Scripts\python.exe manage.py check`

## 3. Architecture
Django MTV (Model-Template-View) monolithic web application:
- **`social_media_project/`**
  - `settings.py` — Environment-driven config (`DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `SECURE_PROXY_SSL_HEADER`, `WhiteNoiseMiddleware`, SQLite default with `DB_ENGINE=mysql` option).
  - `urls.py` — Routes `/admin/`, `socialmedia.urls`, and `media/` serving.
  - `wsgi.py` / `asgi.py` — WSGI/ASGI entrypoints (Gunicorn target: `social_media_project.wsgi:application`).
- **`socialmedia/`** — Main Django app (`models.py`, `views.py`, `urls.py`, `admin.py`, `migrations/`).
- **`templates/`** — 26 HTML templates (`index_new.html`, `user/*`, admin templates).
- **`static/`** — CSS, JS, and static images (collected into `staticfiles/` via `collectstatic`).
- **`media/`** — User-uploaded profile/post images (`media/images/`, `media/videos/`, `media/others/`).
- **Container / Git Files:** `Dockerfile`, `.dockerignore`, `requirements.txt`, `.gitignore`.

## 4. Modules & Data Models (`socialmedia/models.py`)
| Model | Purpose | Key Fields |
| :--- | :--- | :--- |
| `Users` | Custom user account record | `user_id`, `username` (unique), `email`, `phone_number`, `password` |
| `Profiles` | User profile & counters; syncs `profile_picture_url` to `Posts` on save | `profile_id`, `user_id`, `full_name`, `bio`, `profile_picture_url`, `cover_photo_url`, `no_of_followers`, `no_of_following`, `no_of_posts` |
| `Following` | Follower/following relationships | `user_name`, `following_id`, `following` |
| `Posts` | User posts with dynamic `get_upload_path` | `post_id`, `user_id`, `user_name`, `post_title`, `content`, `media_type`, `media_url`, `likes_count`, `comments_count`, `report_count` |
| `Likes` | Post likes | `like_id`, `post_id`, `username`, `like_date` |
| `Comments` | Post comments | `comment_id`, `post_id`, `username`, `content`, `comment_date` |
| `Report` | Post reports | `report_id`, `post_id`, `username`, `report_date` |
| `Messages` / `Grouptbl` | Direct and group messaging | `sender_id`, `receiver_id`, `group_id`, `message_content`, `is_read` |
| `SearchHistory` | User search logs | `search_id`, `user_id`, `search_query` |
| `Notifications` | User notifications | `notification_id`, `user_id`, `source_id`, `notification_type`, `is_read` |

## 5. Key Routes (`socialmedia/urls.py`)
- **Public / Auth:** `/`, `/login`, `/signup`, `/logout`, `/user_logout`, `/adminlogin`, `/adminsignup`
- **User Features:** `/user_post_new/<user_id>`, `/add_post/<user_id>`, `/add_posts/<user_id>`, `/manage_post/<user_id>`, `/edit_profile/<user_id>`, `/like_post_new/`, `/add_comment/`, `/get_comment/`, `/follow/...`, `/unfollow/...`, `/search_profile/`, `/report_post_new/`
- **Admin Features:** `/user_list/`, `/user_profile/`, `/all_user_post/`, `/all_report_post/`, `/charts`

## 6. Hosting & Database Notes
- **Database:** Defaults to SQLite (`db.sqlite3`). Set `DB_ENGINE=mysql` (with `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` and a MySQL driver in `requirements.txt`) for MySQL.
- **Pending Migration:** `makemigrations` detects `0021_alter_following_id` (`Following.id` to `BigAutoField`).
- **Cloudflare Hosting:**
  - *Cloudflare Tunnel (`cloudflared`):* Recommended free option for local hosting with persistent SQLite and `media/`.
  - *Cloudflare Containers:* Possible using `Dockerfile` (requires Workers Paid plan + Docker Desktop); requires external DB + R2 object storage for persistent data/media.
