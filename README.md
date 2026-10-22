# Kittygram

Kittygram is a small social network for cat owners. Users sign up, log in and
publish cards for their cats with a name, colour, birth year, achievements and
a photo. The project runs in Docker containers, and a GitHub Actions pipeline
tests it, publishes its images to Docker Hub and reports to Telegram.

## Tech stack

- Backend: Python 3.9, Django 3.2, Django REST Framework, Djoser (token auth), Gunicorn
- Database: PostgreSQL 13
- Frontend: React 17 (Create React App)
- Gateway: Nginx 1.22 (serves the SPA, static files and media, proxies `/api/` and `/admin/`)
- Infrastructure: Docker, Docker Compose, Docker Hub
- CI/CD: GitHub Actions, ruff, appleboy/telegram-action

## Architecture

| Service    | Image                                    | Role                                                       |
|------------|------------------------------------------|------------------------------------------------------------|
| `db`       | `postgres:13`                            | PostgreSQL database                                        |
| `backend`  | `k1tfly/kittygram_backend`   | Django + Gunicorn on port 8000                             |
| `frontend` | `k1tfly/kittygram_frontend`  | Builds the React app and copies it to the `static` volume  |
| `gateway`  | `k1tfly/kittygram_gateway`   | Nginx on host port 9000                                    |

Volumes:

- `static`: the frontend build (served at `/`) and the Django admin static
  files (served at `/static_backend/`); mounted by `frontend`, `backend` and
  `gateway`.
- `media`: user uploads (cat photos, served at `/media/`); mounted by
  `backend` and `gateway`.
- `pg_data`: PostgreSQL data of `db`.

On every start the backend container applies migrations, runs
`collectstatic` and copies the admin static files into the `static` volume,
then starts Gunicorn. The backend waits until PostgreSQL passes its health
check.

## Running locally with Docker

Requirements: Docker with Docker Compose v2.

1. Clone the repository:

   ```bash
   git clone https://github.com/KitFIy/kittygram_final.git
   cd kittygram_final
   ```

2. Create `.env` from the example and set your own values (at least
   `POSTGRES_PASSWORD` and `SECRET_KEY`):

   ```bash
   cp .env.example .env
   ```

3. Build and start the containers:

   ```bash
   docker compose up --build
   ```

4. Open http://localhost:9000.

5. Optionally create an admin user for http://localhost:9000/admin/:

   ```bash
   docker compose exec backend python manage.py createsuperuser
   ```

To run the images published on Docker Hub instead of building them locally:

```bash
docker compose -f docker-compose.production.yml up -d
```

Stop the containers with `docker compose down` (add
`-f docker-compose.production.yml` for the production file). The data stays in
the volumes; `docker compose down -v` deletes it.

### Environment variables

| Variable            | Description                                      | Example                   |
|---------------------|--------------------------------------------------|---------------------------|
| `POSTGRES_DB`       | Database name                                    | `kittygram`               |
| `POSTGRES_USER`     | Database user                                    | `kittygram_user`          |
| `POSTGRES_PASSWORD` | Database password                                | `kittygram_password`      |
| `DB_HOST`           | Database host (the compose service name)         | `db`                      |
| `DB_PORT`           | Database port                                    | `5432`                    |
| `SECRET_KEY`        | Django secret key                                | a long random string      |
| `DEBUG`             | Django debug mode                                | `False`                   |
| `ALLOWED_HOSTS`     | Comma-separated host names Django accepts        | `localhost,127.0.0.1`     |

## CI/CD pipeline

The workflow is in `.github/workflows/main.yml` (a byte-for-byte copy is kept
in `kittygram_workflow.yml` for the repository tests). It runs on every push to
`main`:

1. `backend_tests`: installs the dependencies on Python 3.9, lints the
   backend with ruff (config in `backend/ruff.toml`, migrations excluded) and
   runs `python manage.py test` against a `postgres:13` service.
2. `frontend_tests`: runs `npm ci` and `npm test` (with `CI=true`) on Node 18.
3. `build_and_push_backend`, `build_and_push_frontend`,
   `build_and_push_gateway`: run only when both test jobs pass; each builds one
   image with `docker/build-push-action` and pushes it to Docker Hub as
   `k1tfly/kittygram_*:latest`.
4. `send_message`: after all three images are pushed, sends a Telegram message
   that the workflow finished successfully.

### Required repository secrets

| Secret            | Value                                              |
|-------------------|----------------------------------------------------|
| `DOCKER_USERNAME` | Docker Hub username                                |
| `DOCKER_PASSWORD` | Docker Hub access token (Read & Write)             |
| `TELEGRAM_TO`     | Telegram chat ID that receives the notification    |
| `TELEGRAM_TOKEN`  | Telegram bot token                                 |

## Checks

Backend lint and tests (Python 3.9):

```bash
pip install -r backend/requirements.txt ruff==0.17.1
ruff check backend/
cd backend && python manage.py test
```

Frontend tests:

```bash
cd frontend && npm ci && CI=true npm test
```

Repository tests: `tests.yml` in the root holds the GitHub and Docker Hub
usernames and the project domains. Install `backend/requirements.txt` in a
Python 3.9 virtual environment and run `pytest` from the repository root.

There is no remote server for this project, so `kittygram_domain` and
`taski_domain` in `tests.yml` are placeholder URLs, and the tests in
`tests/test_connection.py` that need live https sites fail by design.

## Demo script

1. Start the containers: `docker compose up --build -d` (or
   `docker compose -f docker-compose.production.yml up -d` for the Docker Hub
   images), then `docker compose ps`.
2. Open http://localhost:9000, sign up and log in.
3. Create a cat with a photo and show that the photo is displayed (it is
   served by Nginx from the `media` volume).
4. Open http://localhost:9000/admin/ and log in with a superuser created by
   `docker compose exec backend python manage.py createsuperuser`; the admin
   is styled, so the backend static files are served.
5. Show the API validation (use `curl.exe` in Windows PowerShell):
   `curl -i -X POST http://localhost:9000/api/users/ -d "username=newuser&password="`
   returns `400` with a `password` error.
6. Run `docker compose down` and `docker compose up -d` again; the user and
   the cat are still there (`pg_data` and `media` volumes).
7. Show the green run on the Actions tab:
   https://github.com/KitFIy/kittygram_final/actions
8. Show the three public images on Docker Hub:
   https://hub.docker.com/u/k1tfly
9. Show the "workflow finished" message from the bot in Telegram.

## Author

[KitFIy](https://github.com/KitFIy)
