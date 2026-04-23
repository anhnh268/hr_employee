# HR Employee Search Microservice

Microservice for searching employees within an organization. Implements **only the Search API**—no CRUD, import, or export.

## How to run the app

### Local (virtual environment)

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Open in the browser:

- API base: http://localhost:8000 (no route at `/`; use `/docs` or the search endpoint below)
- OpenAPI (Swagger): http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

### Docker

```bash
# Build image
docker build -t hr-employee-search .

# Run container
docker run -p 8000:8000 hr-employee-search
```

API docs: http://localhost:8000/docs

### Docker Compose (optional)

```yaml
services:
  hr-search:
    build: .
    ports:
      - "8000:8000"
```

## How to run tests

```bash
source .venv/bin/activate
pip install -r requirements.txt
pytest tests/ -v
```

## API

### Search employees

```
GET /api/v1/employees/search
```

**Query parameters:**

- `org_id` (required): Organization ID
- `name` (optional): Partial match, case-insensitive
- `department`, `location`, `position` (optional): Exact match
- `limit` (default 20, max 100): Page size
- `offset` (default 0): Pagination offset

**Example:**

```
GET /api/v1/employees/search?org_id=org_a&name=john&limit=10
```

**Response:** JSON with `items`, `total`, `limit`, and `offset`. Fields in each item depend on the organization’s column configuration.

## High-level architecture

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Client    │────▶│   FastAPI App    │────▶│  Search Service │
└─────────────┘     │  - Rate limit    │     │  - Filter       │
                    │  - Routing       │     │  - Project cols │
                    └──────────────────┘     └────────┬────────┘
                                                      │
                                                      ▼
                    ┌──────────────────┐     ┌─────────────────┐
                    │ Column Config    │     │  In-Memory DB   │
                    │ (org → columns)  │     │  - org index    │
                    └──────────────────┘     │  - filter/paginate│
                                             └─────────────────┘
```

- **API layer:** FastAPI routes, rate-limit dependency
- **Service layer:** `EmployeeSearchService`—orchestrates search and applies column projection
- **Config:** `column_config`—maps org → column list and order
- **Storage:** `InMemoryEmployeeStore`—DB-like interface, easy to swap for PostgreSQL later

## Rate limiting design

- **Algorithm:** Sliding window (deque of timestamps)
- **Standard library only:** `threading`, `time`, and `collections.deque`
- **Key:** `org:{org_id}` or `ip:{ip}` when `org_id` is missing
- **Limit:** 100 requests per minute per key
- **Response:** HTTP 429 with header `Retry-After: 60`
- **Placement:** FastAPI dependency `verify_rate_limit` before the route handler

## Dynamic columns

1. **Config** (`app/services/column_config.py`): Dict `org_id → [column1, column2, ...]`
2. **Projection:** In `_project_employee()`, only columns from the config are included, in order
3. **Whitelist:** `ALLOWED_COLUMNS`—only safe fields are allowed
4. **Security:**
   - `org_id` is never returned in the response
   - No fields outside the config are returned
   - Each org only sees its own data (`org_id` filtered at the data layer)

## Performance and scalability

### Assumptions

- Millions of employees
- Filtering and pagination must be handled at the database layer

### Current design (in-memory)

- **Org index:** `_index_by_org`—only scan employees for the queried org
- **Lazy filter:** Iterate and filter; do not load everything into memory at once
- **Pagination:** Skip `offset`, take `limit` inside the loop

### Scaling when moving to a real database

1. **PostgreSQL:** Replace `InMemoryEmployeeStore` with an adapter that runs SQL
2. **Indexes:** `(org_id, department)`, `(org_id, location)`, full-text on `name`
3. **Cursor pagination:** Consider keyset pagination instead of offset for very large datasets
4. **Rate limit:** Move to Redis to share state across instances
5. **Caching:** Cache search results by a hash of query parameters (short TTL)

## Directory layout

```
hr_employee/
├── app/
│   ├── main.py           # FastAPI app, exception handlers
│   ├── config.py         # App config
│   ├── api/v1/
│   │   └── employees.py  # Search endpoint
│   ├── models/           # Employee entity
│   ├── schemas/          # Pydantic request/response
│   ├── services/         # Search, column config
│   ├── middleware/       # Rate limit logic
│   └── db/               # In-memory store (replaceable)
├── tests/
├── Dockerfile
├── requirements.txt
└── README.md
```

## OpenAPI

FastAPI generates OpenAPI at `/docs` and `/redoc`. Schemas can include example requests and responses via Pydantic `model_config`.
