# Product Inventory API (FastAPI + SQLAlchemy + MySQL)

A REST API for product records with the usual CRUD set, built while learning backend development. FastAPI handles routing and validation, SQLAlchemy talks to MySQL, Pydantic defines the request and response shapes, and a small React page in `frontend/` calls the API.

## Endpoints

| Method | Path | What it does |
|---|---|---|
| GET | `/products/` | List all products |
| GET | `/products/{id}` | Get one product |
| POST | `/products/` | Create a product |
| PUT | `/products/{id}` | Replace a product |
| PATCH | `/products/{id}` | Update only the fields sent |
| DELETE | `/products/{id}` | Delete a product |
| GET | `/users/me` | Demo of a bearer-token dependency |

FastAPI's generated docs are at `/docs` (Swagger UI) and `/redoc`.

On startup the app creates the products table if it is missing and inserts four sample products when the table is empty.

## Stack

- Python, FastAPI, Uvicorn
- SQLAlchemy 2.x with `mysql-connector-python`
- Pydantic v2 for request models (`model.py`, `user_models.py`)
- `python-dotenv` for database settings
- React (Create React App) and axios in `frontend/`

## Layout

```
main.py              # app, CORS, routes, seed data
model.py             # Product and ProductUpdate schemas
database_models.py   # SQLAlchemy table definition
user_models.py       # user schema used by the demo endpoint
db/database.py       # engine and session from environment variables
frontend/            # React app that calls http://localhost:8000
requirement.txt      # pinned backend dependencies
steps.txt            # my build notes, written while learning
```

## Setup

1. Python environment

```bash
git clone https://github.com/ikraamasayed/FastAPI-fullStack-.git
cd FastAPI-fullStack-
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirement.txt
```

2. MySQL

```sql
CREATE DATABASE telusko;
```

3. Configuration. Copy `.env.example` to `.env` and set your own values:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=telusko
FRONTEND_URL=http://localhost:3000
```

4. Run

```bash
uvicorn main:app --reload
```

5. Optional frontend

```bash
cd frontend
npm install
npm start
```

## Status

Learning project, not a finished service. What is real: the CRUD endpoints, the SQLAlchemy models, Pydantic validation, the MySQL wiring through environment variables, the seed data, and the Swagger docs. What is not:

- **Authentication is a placeholder.** `/users/me` accepts any bearer token and returns a made-up user (`fake_decode_token`). There is no password hashing, no token verification, no user table behind it.
- **The React frontend is not verified end to end.** It is a Create React App project built alongside a tutorial, it expects the API on `http://localhost:8000`, and I have not tested every screen against this API.
- **No tests.** No pytest, no TestClient cases.
- **No migrations.** Tables are created at import time with `create_all`; there is no Alembic setup.
- The database name in the examples is `telusko`, left over from the tutorial the project was built from.

## Next steps I would take

Real JWT auth with a users table, pytest tests for each endpoint, Alembic migrations, Docker Compose for the API and MySQL, and a verified frontend.

**Author:** [Ikrama Sayed](https://github.com/ikraamasayed)
