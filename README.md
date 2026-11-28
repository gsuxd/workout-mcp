# workout-mcp

A [Model Context Protocol](https://modelcontextprotocol.io) server that exposes the [Hevy](https://www.hevyapp.com/) workout-tracking API as **17 typed tools**, so an AI assistant can read a user's training history, log workouts and manage routines — through a single, well-typed interface instead of raw HTTP calls.

Built with **FastMCP** and **Pydantic v2**, served over stateless HTTP with bearer-token authentication.

---

## Why an MCP server for this API

Hevy's REST API is fine — but an assistant that has to guess endpoint paths, remember which query parameters are optional and hand-roll pagination headers every time it wants to answer *"how much did I bench in March?"* is a fragile setup.

This server moves that knowledge to the right place:

- **17 discrete tools** with explicit schemas, so the model never invents a URL.
- **Typed request and response models** — every payload is validated by Pydantic v2 before it reaches the API or the caller.
- **Pagination is handled**, so `get_workouts` returns a page rather than a truncated list.
- **Errors are structured**, not stringly-typed.

---

## The tools

| Area | Tools |
|---|---|
| **Profile** | `get_user_info` |
| **Workouts** | `get_workouts` · `get_workout` · `get_workout_count` · `get_workout_events` · `create_workout` |
| **Routines** | `get_routines` · `get_routine` · `create_routine` · `update_routine` |
| **Routine folders** | `get_routine_folders` · `get_routine_folder` · `create_routine_folder` |
| **Exercise templates** | `get_exercise_templates` · `get_exercise_template` · `create_custom_exercise` |
| **History** | `get_exercise_history` |

`get_workout_events` exposes the API's change feed, which makes **incremental syncing** possible: an assistant can ask "what changed since yesterday?" instead of re-fetching everything.

---

## Architecture

```
main.py                  # FastMCP server, tool definitions, ASGI auth middleware
services/
├── hevy.py              # async httpx client for the Hevy API
└── types/
    ├── models.py        # domain models (Workout, Routine, ExerciseTemplate, …)
    ├── requests.py      # request bodies
    └── responses.py     # response envelopes
```

**Three decisions worth calling out:**

1. **Typed models with `AliasChoices`.** The same field appears under two different names depending on the endpoint (`exercise_type` or `type`, `muscle_group` or `primary_muscle_group`, `supersets_id` or `superset_id`, `routines` or `routine_folders`). `AliasChoices` accepts either spelling, and `populate_by_name=True` lets the models be constructed from the field name too. `extra="ignore"` keeps a new upstream field from breaking an existing model.

2. **The API key never reaches a tool.** A plain ASGI middleware runs before every request and checks the `Authorization: Bearer` header. Tools receive a configured client, not a credential — there is no code path where a tool can leak the key.

3. **Stateless HTTP.** `mcp.http_app(path="/mcp", stateless_http=True)` means no server-side session state: a restart doesn't invalidate anything, and the server scales horizontally without sticky sessions.

---

## Running it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

export API_KEY="your-hevy-api-key"
python main.py
```

The MCP endpoint is served at `http://<host>:<port>/mcp` — by default `http://0.0.0.0:8001/mcp`.

### With Docker

```bash
docker build -t workout-mcp .
docker run --rm -p 8001:8001 -e API_KEY=your-hevy-api-key workout-mcp
```

The image is multi-stage (`python:3.12-slim`) and runs as a **non-root** user.

### Connecting a client

```json
{
  "mcpServers": {
    "hevy": {
      "url": "http://localhost:8001/mcp",
      "headers": { "Authorization": "Bearer your-hevy-api-key" }
    }
  }
}
```

---

## Configuration

| Variable | Required | Purpose |
|---|---|---|
| `API_KEY` | ✅ | Hevy API key, and the bearer token clients must present |
| `MCP_HOST` | — | Bind address (default `0.0.0.0`) |
| `MCP_PORT` | — | Port (default `8001`) |

---

## Notes

- The upstream API is documented at https://api.hevyapp.com/docs/ — this server is a thin, typed layer over it, not a fork.
- Nothing is cached: every tool call is a live API request. If you need to reduce latency, that belongs in the client layer, not here.

---

## License

MIT — see [LICENSE](./LICENSE).
