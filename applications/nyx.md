# Nyx UI

Unified browser application for habits, nutrition and finance. React/Vite SPA served by nginx on Cloud Run, port 8080.

| Area | Routes | Behavior |
| --- | --- | --- |
| Habits | /habits, /habits/manage, /habits/calendar | Schedules, labels, check-ins, streaks |
| Nutrition | /nutrition, /nutrition/data, /nutrition/charts | Meal analysis, reviewed logging, history, CSV, charts |
| Finance | /finance, /finance/ledger, /finance/sheets, /?ask=finance | Monthly waterfall, net category drilldown, ledger, workbook sync and read-only questions |
| Account | /account | Provider settings, exports, external nutrition token lifecycle, session/account management |

App.jsx holds routes and layout, AuthContext handles sessions, src/config/api.js is the shared API client. Feature code is organized under src/features for habits and finance. Janus owns validation and persistence.

Development: use Node version from .nvmrc, npm ci, npm run dev, npm run check, npm run build. For a synthetic full-stack demo start Janus with `go run ./cmd/janus demo`, then npm run dev:demo in Nyx. Select the local demo sign-in. No production credentials are needed; data resets on restart.

VITE_JANUS_API_URL is public build-time configuration; do not embed secrets. The frontend runtime identity is separate from the backend. Old Aether and Minerva redirect containers exist for reversible temporary redirects; active old-host deployment is not assumed.

Source: [Nyx repository](https://github.com/DonalGeraghty/nyx-ui), [package manifest](https://github.com/DonalGeraghty/nyx-ui/blob/main/package.json), [workflow](https://github.com/DonalGeraghty/nyx-ui/blob/main/.github/workflows/deploy-gcp.yml). Nyx reviewed 2026-12-18; Janus demo command refreshed 2026-12-30. Nyx deployment not re-audited.
