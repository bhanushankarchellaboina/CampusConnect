# CampusConnect frontend

## Local development

```powershell
npm install
Copy-Item .env.example .env
npm run dev
```

The local API defaults to `http://localhost:5000`. The browser calls Flask for all data; it does not connect directly to Supabase. Student and organizer profiles are local browser identities, without authentication.

## Deploy to Vercel

Import this Git repository in Vercel and configure:

- **Root Directory:** `frontend`
- **Framework Preset:** Vite
- **Install Command:** `npm install`
- **Build Command:** `npm run build`
- **Output Directory:** `dist`

`vercel.json` contains the build/output settings and an SPA fallback. Set this project environment variable for **Production**, **Preview**, and **Development** if those environments need the API:

```text
VITE_API_URL=https://campus-connect-api.onrender.com
```

That URL follows the Render service name in the repository's `render.yaml`. If Render shows a different public service URL or you use a custom domain, use that exact HTTPS URL instead. Redeploy Vercel after changing the variable because Vite embeds `VITE_*` values at build time.

For local development, keep `VITE_API_URL=http://localhost:5000` in `frontend/.env`.

## Flask and Supabase

The Flask API should be deployed on Render from the repository root using the existing `render.yaml`; its health check is `GET /`. Set `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` in Render's environment settings. Do not put Supabase keys in Vercel or the frontend.

The Flask API allows cross-origin requests and the GET, POST, PUT, PATCH, DELETE, and OPTIONS methods used by this frontend. Browser requests use JSON and no cookies. The API URL must use HTTPS in production.

Apply `../backend/migrations/001_event_capacity_and_profiles.sql` to the same Supabase project configured in Render. It defines the atomic registration, cancellation, and capacity functions.
