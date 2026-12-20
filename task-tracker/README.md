# Task Tracker API

A REST API and Kanban-style board for tracking tasks, built with **Python, FastAPI and Pydantic**, with a plain HTML/JavaScript frontend.

## Features

- Full CRUD for tasks: `POST /tasks`, `GET /tasks`, `GET /tasks/{id}`, `PATCH /tasks/{id}`, `DELETE /tasks/{id}`
- Filter the list by `status` and `priority` (`GET /tasks?status=InProgress&priority=High`)
- Validation with Pydantic: titles are required, trimmed and capped at 200 characters; status and priority are enums
- Business rule for status changes: ToDo → InProgress → Done, and Done → InProgress; any other jump returns 422
- `/health` endpoint, CORS set up for the local frontend
- Task board frontend (`frontend/index.html`) with a column per status and a create/edit form
- 24 pytest tests, run by GitHub Actions on every push

Storage is in memory by design (see `docs/mini-adr.md`), so tasks reset when the server restarts.

## Run it

Python 3.11 is recommended.

```bash
cd task-tracker
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env              # Windows: copy .env.example .env
uvicorn app.main:app --reload --port 8000
```

- API: http://127.0.0.1:8000
- Interactive docs: http://127.0.0.1:8000/docs

Open the board by serving the frontend folder on port 8080:

```bash
cd frontend
python -m http.server 8080        # then open http://localhost:8080
```

## Tests

```bash
pip install -r requirements-dev.txt
pytest -v
```

## Docs

- [User stories](docs/user_stories.md) for the next feature (search and combined filters)
- [Mini ADR](docs/mini-adr.md) on how that feature will be built
- [Prompt log](docs/prompt-log.md) of how AI tools were used to plan it
