    # Vision To Future

Construction company website, currently organized as separate frontend and future backend folders.

## Project layout

- `frontend/` contains the existing HTML website, admin UI, CSS, JavaScript, and static assets.
- `backend/` contains enquiry email, admin-session, pricing, homepage-statistics, and team APIs plus placeholders for future integrations.
- `package.json` and `package-lock.json` are retained at the repository root.

Pricing packages, homepage statistics, Team Management, Project Management, blogs and blog categories use Supabase through the backend API after their SQL migrations are applied. Team, project and blog media use R2; direct blog uploads also require a bucket CORS policy. Existing browser-local projects and blogs are not automatically imported or deleted. See `backend/README.md` for migration order and local testing.

## Run locally

For the API-backed features, start the API and frontend in separate terminals from the project root. Configure the frontend origin in `backend/.env` to match port 5500.

```powershell
node --env-file=backend/.env backend/server.js
```

```powershell
python -m http.server 5500 --directory frontend
```

Open <http://localhost:5500/>. The contact form submits to `POST http://localhost:3000/api/enquiries` in local development.

## Vercel

Deploy the static site as a Vercel project with **Root Directory** set to `frontend`. The frontend is plain HTML, CSS, and JavaScript and does not require a build step.

Deploy the backend as a separate Vercel project rooted at `backend`. Before production, configure the frontend-to-backend API rewrite, apply the shared login rate-limit migration, and set up environment variables and external services. See `VERCEL_DEPLOYMENT.md` for the remaining steps and `backend/README.md` for feature details.

## Future integrations

Resend is used only for company enquiry notifications. Supabase stores admin sessions, pricing, homepage statistics, team profiles, projects and blogs; Cloudflare R2 stores their uploaded media. Some other content remains in browser storage, and Supabase Authentication is not connected. See `backend/README.md` and `backend/.env.example` for setup details.
