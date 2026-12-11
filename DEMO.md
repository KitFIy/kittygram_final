# Шпаргалка для показа — Практическая работа № 4 (Kittygram: Docker + CI/CD)

> **Здесь есть полноценный сайт** (React + Nginx + Django + PostgreSQL в Docker-контейнерах).
> Всё поднимается на **http://localhost:9000/**.

---

## 1. Запуск проекта в Docker (PowerShell)

1. Убедись, что запущен **Docker Desktop** (значок кита в трее).
2. В PowerShell выполни:

```powershell
cd C:\Users\kit_f\HUB\Projects\Study\Backend\4
docker compose -f docker-compose.production.yml up -d
docker compose -f docker-compose.production.yml ps
```

Должны работать 3 контейнера (`db`, `backend`, `gateway`) и 1 завершиться с кодом `0` (`frontend` копирует сборку в volume и выходит — это нормально).

Остановить всё после показа:
```powershell
docker compose -f docker-compose.production.yml down
```

---

## 2. Что открыть в браузере и как зарегистрироваться

Открой **http://localhost:9000/**.

### ⚠️ Почему может не создаваться пользователь при регистрации
Django проверяет пароль через `CommonPasswordValidator` и **отклоняет простые/словарные пароли** вроде `password`, `12345678`, `qwerty123`, `admin1234` (бэкенд отдаёт `400: This password is too common`, а фронтенд на это выводит общую подсказку про 8 символов).

**Используй несловарный пароль**, например:
- Логин: `demo_cat` (любое свободное имя)
- Пароль: `KittyDemo!2026`
- Повтор пароля: `KittyDemo!2026`

После регистрации:
1. Войди на http://localhost:9000/signin под `demo_cat` / `KittyDemo!2026`.
2. Нажми **«Добавить кота»**, заполни имя, год рождения, цвет, достижения, выбери картинку → сохрани.
3. Обнови страницу — кот остался в PostgreSQL и картинка грузится через Nginx (`/media/...`).

### Админка Django
- URL: http://localhost:9000/admin/
- Если нужно создать нового админа с известным паролем:
  ```powershell
  docker compose -f docker-compose.production.yml exec backend python manage.py createsuperuser
  ```

---

## 3. Проверка API через PowerShell (или Postman)

```powershell
# 1. Регистрация пользователя
Invoke-RestMethod -Method Post http://localhost:9000/api/users/ `
  -ContentType "application/json" `
  -Body '{"username":"demo_api_user","password":"KittyDemo!2026"}'

# 2. Логин (получение токена)
$tok = (Invoke-RestMethod -Method Post http://localhost:9000/api/token/login/ `
  -ContentType "application/json" `
  -Body '{"username":"demo_api_user","password":"KittyDemo!2026"}').auth_token
$h = @{ Authorization = "Token $tok" }

# 3. Список котов
Invoke-RestMethod http://localhost:9000/api/cats/ -Headers $h
```

В **Postman** то же самое:
- `POST http://localhost:9000/api/users/` → Body → raw → JSON: `{"username":"demo_pm","password":"KittyDemo!2026"}`
- `POST http://localhost:9000/api/token/login/` → Body → raw → JSON: те же данные → скопировать `auth_token`
- `GET http://localhost:9000/api/cats/` → Header: `Authorization` = `Token <auth_token>`

---

## 4. Что показать преподавателю по CI/CD и Docker Hub

1. **GitHub Actions (зелёный пайплайн):**
   https://github.com/KitFIy/kittygram_final/actions
2. **Образы на Docker Hub:**
   - https://hub.docker.com/r/k1tfly/kittygram_backend
   - https://hub.docker.com/r/k1tfly/kittygram_frontend
   - https://hub.docker.com/r/k1tfly/kittygram_gateway
3. **Уведомление в Telegram** о деплое (скрин `telegram_notification.jpg` в корне репозитория и в отчёте).

---

## 5. Локальные автотесты и линтер (PowerShell)

```powershell
cd C:\Users\kit_f\HUB\Projects\Study\Backend\4
.\.venv\Scripts\ruff.exe check backend/
.\.venv\Scripts\python.exe backend\manage.py test cats
.\.venv\Scripts\pytest.exe tests/test_files.py tests/test_dockerhub_images.py
```

Ожидаемый результат: `All checks passed!`, Django tests `OK`, `8 passed` в pytest.
