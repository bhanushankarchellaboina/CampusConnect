# Campus Connect API

A Flask API for reading events and creating or listing event registrations with Supabase.

## Local setup

Use Python 3.12 or newer. From the repository root:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r backend/requirements.txt
Copy-Item backend/.env.example backend/.env
python backend/app.py
```

Set `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` in `backend/.env` before starting the app. Never commit `.env` files or service role keys.

The API root at `/` returns service and endpoint information. Available routes:

- `GET /api/events`
- `GET /api/events/<id>`
- `POST /api/registrations`
- `GET /api/me/registrations?user_id=<id>`
- `GET /api/events/<id>/registrations`

## Deploy to Render

1. Push this repository to GitHub.
2. In Render, choose **New → Blueprint** and connect the repository. Render reads `render.yaml` from the repository root.
3. Enter `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` when prompted. Use your Supabase project URL and a publishable/anon key, never a service role key.
4. Deploy. Render installs `backend/requirements.txt`, runs Gunicorn, and checks `/` for service health.

The blueprint creates a web service named `campus-connect-api`. You can change the name in `render.yaml` before connecting it.
