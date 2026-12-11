# Lab 4 — Kittygram

## Run
```powershell
cd C:\Users\kit_f\HUB\Projects\Study\Backend\4
docker compose -f docker-compose.production.yml up -d
docker compose -f docker-compose.production.yml ps
```

Stop:
```powershell
docker compose -f docker-compose.production.yml down
```

## URLs
- App: http://localhost:9000/
- Sign up: http://localhost:9000/signup (`demo_cat` / `KittyDemo!2026`)
- Sign in: http://localhost:9000/signin
- Admin: http://localhost:9000/admin/
- Create superuser:
  ```powershell
  docker compose -f docker-compose.production.yml exec backend python manage.py createsuperuser
  ```

## API (PowerShell / Postman)
```powershell
Invoke-RestMethod -Method Post http://localhost:9000/api/users/ -ContentType "application/json" -Body '{"username":"demo_api","password":"KittyDemo!2026"}'
$tok = (Invoke-RestMethod -Method Post http://localhost:9000/api/token/login/ -ContentType "application/json" -Body '{"username":"demo_api","password":"KittyDemo!2026"}').auth_token
Invoke-RestMethod http://localhost:9000/api/cats/ -Headers @{ Authorization = "Token $tok" }
```

## Links
- https://github.com/KitFIy/kittygram_final/actions
- https://hub.docker.com/r/k1tfly/kittygram_backend
- https://hub.docker.com/r/k1tfly/kittygram_frontend
- https://hub.docker.com/r/k1tfly/kittygram_gateway

## Tests
```powershell
cd C:\Users\kit_f\HUB\Projects\Study\Backend\4
.\.venv\Scripts\ruff.exe check backend/
.\.venv\Scripts\python.exe backend\manage.py test cats
.\.venv\Scripts\pytest.exe tests/test_files.py tests/test_dockerhub_images.py
```
