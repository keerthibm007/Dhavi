# API Design

> Status: Draft. Add endpoints here before implementing them in `backend/`.

## 1. Conventions

- **Style:** REST over HTTPS, JSON request and response bodies
- **Base URL:** `/api/v1`
- **Authentication:** _TBD (e.g. bearer token in the `Authorization` header)_
- **Naming:** plural nouns for resources, kebab-case paths, camelCase JSON fields
- **Timestamps:** ISO 8601 in UTC

## 2. Endpoints

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| GET | `/api/v1/health` | – | Service health check |
| | | | |

### Endpoint template

```
METHOD /api/v1/resource

Request body:
{ }

Response 200:
{ }

Errors: 400, 401, 404
```

## 3. Error Format

All errors return a consistent JSON body:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable description"
  }
}
```

| HTTP status | When |
| --- | --- |
| 400 | Invalid input |
| 401 | Missing or invalid authentication |
| 403 | Authenticated but not permitted |
| 404 | Resource not found |
| 409 | Conflict (e.g. duplicate request) |
| 500 | Unexpected server error |

## 4. Versioning

Breaking changes go in a new version prefix (e.g. `/api/v2`).
