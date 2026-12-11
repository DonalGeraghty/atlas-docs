# Praxis MCP

Single-owner, read-only MCP gateway for external AI clients. Praxis Connect is the ChatGPT-facing name used during setup. Python 3.12, FastMCP, stateless HTTP, Uvicorn, httpx and PyJWT. No database or AI provider calls.

| Tool | Input |
| --- | --- |
| get_today_nutrition | None |
| get_daily_nutrition | date (YYYY-MM-DD) |
| get_nutrition_history | start, end (1–31 inclusive days) |

Production is reported configured for OAuth, with a successful ChatGPT nutrition retrieval. Private bearer mode exists for local/controlled testing only. OAuth mode rejects the static bearer credential. See [MCP setup](../integrations/mcp.md) and [authentication](../security/authentication.md).

Local: create/activate Python 3.12 venv, pip install -r requirements.txt, python -m unittest discover -s tests -v. Export configuration from .env.example using synthetic or authorized test credentials; python server.py starts HTTP on port 8080. The process does not load .env automatically.

CI builds before Google authentication, pushes an image and updates the existing service image without replacing runtime settings. No need to redeploy merely to change a ChatGPT plugin icon/name.

Sources: [server](https://github.com/DonalGeraghty/praxis-mcp/blob/main/server.py), [OAuth gate](https://github.com/DonalGeraghty/praxis-mcp/blob/main/oauth_gate.py), [Janus client](https://github.com/DonalGeraghty/praxis-mcp/blob/main/janus_client.py), [deployment workflow](https://github.com/DonalGeraghty/praxis-mcp/blob/main/.github/workflows/deploy.yml). Reviewed 2026-12-11.
