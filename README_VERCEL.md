# Chandan Plant Tour - Vercel deployment

## Vercel project settings
- Framework Preset: Other
- Build Command: leave empty
- Output Directory: leave empty
- Install Command: default
- Start Command: leave empty

Do not add a `vercel.json` file and do not add an `api/` wrapper. Vercel detects the top-level Flask `app` in `app.py`.

## Required environment variables
- FLASK_SECRET_KEY
- DB_HOST
- DB_PORT (3306)
- DB_NAME
- DB_USER
- DB_PASSWORD

The MySQL connection is created only when a database route is used.

## First test
After deployment, open `/health`. It should return JSON with `status: ok` before testing login/database functionality.

## Important
Vercel functions have ephemeral filesystem storage. Do not rely on local uploads for persistent data. The application currently stores report media in MySQL where submitted by the application.
