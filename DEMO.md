# Demo Runbook — Kittygram (Lab 4)

Full-stack containerized app (React, Nginx, Django, PostgreSQL) served at http://localhost:9000/.

## 1. Start with Docker Compose (PowerShell)

Make sure Docker Desktop is running, then:

```powershell
cd C:\Users\kit_f\HUB\Projects\Study\Backend\4
docker compose -f docker-compose.production.yml up -d
docker compose -f docker-compose.production.yml ps
```

`db`, `backend`, and `gateway` stay up; `frontend` copies the static build into the shared volume and exits with code 0.

Stop containers after the demo:
```powershell
docker compose -f docker-compose.production.yml down
```

## 2. Browser walkthrough

Open http://localhost:9000/.

1. Sign up at http://localhost:9000/signup:
   - Django enforces `CommonPasswordValidator` (common passwords like `password` or `12345678` return `400`). Use a non-dictionary password, e.g. `demo_cat` / `KittyDemo!2026`.
2. Sign in at http://localhost:9000/signin with the created account.
3. Add a cat (name, birth year, color, achievements, photo) and reload the page to verify persistence in PostgreSQL and media serving via Nginx (`/media/`).
4. Admin panel: http://localhost:9000/admin/. To create a superuser if needed:
   ```powershell
   docker compose -f docker-compose.production.yml exec backend python manage.py createsuperuser
   ```

## 3. API check (PowerShell / Postman)

```powershell
# Register
Invoke-RestMethod -Method Post http://localhost:9000/api/users/ `
  -ContentType "application/json" `
  -Body '{"username":"demo_api_user","password":"KittyDemo!2026"}'

# Login and get token
$tok = (Invoke-RestMethod -Method Post http://localhost:9000/api/token/login/ `
  -ContentType "application/json" `
  -Body '{"username":"demo_api_user","password":"KittyDemo!2026"}').auth_token
$h = @{ Authorization = "Token $tok" }

# List cats
Invoke-RestMethod http://localhost:9000/api/cats/ -Headers $h
```

In Postman:
- `POST http://localhost:9000/api/users/` -> JSON `{"username":"demo_pm","password":"KittyDemo!2026"}`
- `POST http://localhost:9000/api/token/login/` -> same JSON -> copy `auth_token`
- `GET http://localhost:9000/api/cats/` -> Header `Authorization: Token <auth_token>`

## 4. CI/CD & Docker Hub links

- GitHub Actions: https://github.com/KitFIy/kittygram_final/actions
- Docker Hub images:
  - https://hub.docker.com/r/k1tfly/kittygram_backend
  - https://hub.docker.com/r/k1tfly/kittygram_frontend
  - https://hub.docker.com/r/k1tfly/kittygram_gateway
- Telegram deploy notification screenshot: `telegram_notification.jpg`

## 5. Local tests & linter

```powershell
cd C:\Users\kit_f\HUB\Projects\Study\Backend\4
.\.venv\Scripts\ruff.exe check backend/
.\.venv\Scripts\python.exe backend\manage.py test cats
.\.venv\Scripts\pytest.exe tests/test_files.py tests/test_dockerhub_images.py
```

Expected: `All checks passed!`, Django tests `OK`, `8 passed`.
