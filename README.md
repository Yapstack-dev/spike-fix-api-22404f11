# spike-fix-api

A small in-memory API for storing people (name and age). Data is lost on restart.

Start with `npm install && npm start`. Listens on `PORT` (default 3000).

## Endpoints

### GET /
Returns a JSON description of the service and its endpoints.

```
curl http://localhost:3000/
```

### GET /health
Returns `200 {"ok": true}` when ready.

```
curl http://localhost:3000/health
```

### POST /people
Body: `{"name": string (non-empty), "age": number (>= 0)}`
Response: `201` with `{"id": number, "name": string, "age": number}`. Invalid input gives `400 {"error": "..."}`.

```
curl -X POST http://localhost:3000/people -H 'Content-Type: application/json' -d '{"name":"Ada","age":36}'
```

### GET /people
Response: `200` with `{"count": number, "people": [{"id": number, "name": string, "age": number}]}`.

```
curl http://localhost:3000/people
```
