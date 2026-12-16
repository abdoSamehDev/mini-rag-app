# mini-rag-app

A RAG (Retrieval-Augmented Generation) API. Upload PDF or TXT files to a project, split them into chunks, embed the chunks into a vector database, then search them and get answers from an LLM. Prompts are available in Arabic and English.

Built as a learning project while following a RAG course.

## Stack

| Area | Tools |
|---|---|
| API | FastAPI, Uvicorn, Python 3.14 |
| Vector database | PGVector (default) or Qdrant |
| LLM providers | OpenAI-compatible APIs, Cohere, Ollama |
| Database | PostgreSQL, SQLAlchemy (async), Alembic |
| Background jobs | Celery, RabbitMQ, Redis, Flower |
| Ops | Docker Compose, Nginx, Prometheus, Grafana |

## API

| Method | Endpoint | What it does |
|---|---|---|
| POST | `/api/v1/data/upload/{project_id}` | Upload a file to a project |
| POST | `/api/v1/data/process/{project_id}` | Split the project's files into chunks |
| POST | `/api/v1/data/process-and-push/{project_id}` | Process and index in one step |
| POST | `/api/v1/nlp/index/push/{project_id}` | Embed the chunks into the vector database |
| GET | `/api/v1/nlp/index/info/{project_id}` | Show the index details |
| POST | `/api/v1/nlp/index/search/{project_id}` | Search the indexed chunks |
| POST | `/api/v1/nlp/index/answer/{project_id}` | Answer a question from the documents |

Interactive docs are at `/docs` once the app is running.

## Run with Docker

```bash
cd docker
cp .env.example .env
# copy each env/.env.example.<name> to env/.env.<name> and fill in your values
cp minirag/alembic.example.ini minirag/alembic.ini
docker compose up -d --build
```

The app runs database migrations on start. More detail is in [docker/README.md](docker/README.md).

| Service | URL |
|---|---|
| FastAPI | http://localhost:8000 |
| Flower | http://localhost:5555 |
| RabbitMQ | http://localhost:15672 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

## Run locally (development)

Start PostgreSQL with pgvector, RabbitMQ and Redis first (for example with Docker), then:

```bash
python -m venv .venv
.venv/Scripts/pip install -r src/requirements.txt   # on Linux or macOS: .venv/bin/pip
cd src && cp .env.example .env                      # use localhost for the hosts
cd models/db_schemes/minirag && cp alembic.example.ini alembic.ini && alembic upgrade head
```

Then, from `src/`, run each in its own terminal:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 5000
python -m celery -A celery_app worker --queues=default,file_processing,data_indexing --loglevel=info
python -m celery -A celery_app beat --loglevel=info
python -m celery -A celery_app flower --conf=flowerconfig.py
```

## License

Apache 2.0. See [LICENSE](LICENSE).
