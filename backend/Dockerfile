FROM python:3.9

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt --no-cache-dir

COPY . .

# Apply migrations and publish admin static to the shared volume on every start.
CMD ["sh", "-c", "python manage.py migrate && python manage.py collectstatic --noinput && cp -r collected_static/. /backend_static/static_backend/ && exec gunicorn --bind 0.0.0.0:8000 kittygram_backend.wsgi"]
