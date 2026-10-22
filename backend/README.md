### How to run the backend without Docker:

Clone the repository and go to the backend folder:

```
git clone https://github.com/KitFIy/kittygram_final.git
```

```
cd kittygram_final/backend
```

Create and activate a virtual environment (Python 3.9):

```
python3 -m venv env
```

* On Linux/macOS

    ```
    source env/bin/activate
    ```

* On Windows

    ```
    source env/scripts/activate
    ```

```
python3 -m pip install --upgrade pip
```

Install the dependencies from requirements.txt:

```
pip install -r requirements.txt
```

Apply the migrations:

```
python3 manage.py migrate
```

Run the project:

```
python3 manage.py runserver
```

Without the `POSTGRES_DB` environment variable the backend uses a local
SQLite database, so no PostgreSQL server is needed for this mode. Set
`DEBUG=True` in the environment if you want Django to serve the admin static
files and media itself.
