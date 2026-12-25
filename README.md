# sm2-study-planner

FastAPI and SQLite tracker for university modules, coursework deadlines, and flashcard revision using the SuperMemo-2 (SM-2) spacing formula.

## Install

```bash
pip install -e ".[dev]"
```

## Running

```bash
study-planner --host 127.0.0.1 --port 8000
```

Or with reload:

```bash
uvicorn study_planner.app:app --reload
```

Override the SQLite file location with `STUDY_PLANNER_DB_PATH`. Importing the module does not create a database file until the first request runs.

Example API calls:

```bash
curl -X POST http://127.0.0.1:8000/api/modules \
  -H "Content-Type: application/json" \
  -d '{"code":"CM2102","title":"Database Systems","credits":20,"semester":"Autumn"}'

curl -X POST http://127.0.0.1:8000/api/topics \
  -H "Content-Type: application/json" \
  -d '{"module_code":"CM2102","topic":"BCNF dependency preservation"}'
```

## Endpoints

- `GET /` - plain HTML workspace for adding modules, topics, and seeing due items
- `GET /api/overview` - module, overdue coursework, and due topic counts
- `POST /api/modules`, `GET /api/modules`, `GET /api/modules/{code}`, `DELETE /api/modules/{code}`
- `POST /api/assessments`, `GET /api/assessments` (`?module_code=`, `?pending_only=true`)
- `PATCH /api/assessments/{id}/complete`, `DELETE /api/assessments/{id}`
- `GET /api/assessments/export.ics` - RFC 5545 calendar export
- `POST /api/topics`, `GET /api/topics`, `GET /api/topics/due`, `DELETE /api/topics/{id}`
- `POST /api/topics/{topic_id}/review` - submit recall quality `0..5` to reschedule

## Implementation notes

- `compute_sm2_schedule()` clamps the easiness factor at `1.3`, uses `1d`, `6d`, then `round(interval * EF)`, and resets recall scores below `3` back to `1d`.
- Module upserts use `ON CONFLICT(code) DO UPDATE` instead of `INSERT OR REPLACE` so updating a module title does not cascade-delete child assessments or topics.
- `PlannerDatabase` runs SQLite in WAL mode on disk guarded by `threading.RLock()`.

## Limitations

- Single-user local tool with no authentication.
- The HTML UI covers module and topic creation; marking assessments complete and submitting topic reviews are API endpoints.

## Tests

```bash
ruff check .
pytest -v
```
