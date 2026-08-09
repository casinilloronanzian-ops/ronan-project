# Turso User CRUD API (Vercel Serverless)

A serverless CRUD API for the `users` table, using Turso (libSQL) as the
database and Vercel functions (no Express needed) as the runtime.

## Project structure

```
turso-user-api/
├── api/
│   ├── health.js          GET  /api/health          -> DB connectivity check
│   └── users/
│       ├── index.js       GET  /api/users            -> list all users
│       │                  POST /api/users            -> create a user
│       └── [id].js        GET    /api/users/:id      -> get one user
│                          PUT    /api/users/:id      -> update a user
│                          DELETE /api/users/:id      -> delete a user
├── lib/
│   ├── db.js               Turso client
│   └── cors.js              CORS headers helper
├── schema.sql               Table DDL (SQLite/libSQL dialect)
├── package.json
└── .env.example
```

Why no `vercel.json`: Vercel auto-detects any file under `api/` as a
serverless function and routes by filename, so `api/users/[id].js` is
automatically `/api/users/:id`. Nothing extra to configure.

---

## Step 1 — Create your Turso database

1. Install the Turso CLI:
   ```bash
   curl -sSfL https://get.tur.so/install.sh | bash
   ```
2. Sign up / log in:
   ```bash
   turso auth signup
   # or if you already have an account:
   turso auth login
   ```
3. Create the database:
   ```bash
   turso db create user-crud-db
   ```
4. Get the connection URL:
   ```bash
   turso db show user-crud-db --url
   ```
5. Create an auth token:
   ```bash
   turso db tokens create user-crud-db
   ```
   Save both values — you'll need them as `TURSO_DATABASE_URL` and
   `TURSO_AUTH_TOKEN`.

## Step 2 — Create the `users` table

Run the schema against your new database with the Turso shell:

```bash
turso db shell user-crud-db < schema.sql
```

(`schema.sql` in this project is the MySQL DDL you gave me, translated to
SQLite/libSQL syntax — Turso runs libSQL, so `AUTO_INCREMENT`/`VARCHAR`
etc. aren't valid as-is. Column names, defaults, and constraints are
otherwise preserved exactly.)

Verify it worked:
```bash
turso db shell user-crud-db "SELECT name FROM sqlite_master WHERE type='table';"
```

## Step 3 — Get the project onto your machine and into git

1. Download the project files I generated (linked in my reply) and unzip
   them, or copy them into a new folder.
2. Initialize git and push to GitHub (Vercel deploys from a repo, or you
   can deploy directly from your local folder with the CLI — Step 5 covers
   both).
   ```bash
   cd turso-user-api
   git init
   git add .
   git commit -m "Initial commit: Turso user CRUD API"
   git branch -M main
   git remote add origin https://github.com/<your-username>/turso-user-api.git
   git push -u origin main
   ```

## Step 4 — Install dependencies locally (optional, for local testing)

```bash
npm install
npm install -g vercel
vercel dev
```
Create a local `.env` (copy `.env.example`) with your real
`TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN` before running `vercel dev`.

## Step 5 — Deploy to Vercel

**Option A — CLI (fastest, no GitHub needed):**
```bash
npm install -g vercel
vercel login
cd turso-user-api
vercel
```
Answer the prompts (link to a new project, accept defaults). This creates
a preview deployment.

**Option B — GitHub + Vercel dashboard:**
1. Push the repo to GitHub (Step 3).
2. Go to https://vercel.com/new and import the repository.
3. Leave the framework preset as "Other" — no build step is needed.

## Step 6 — Add environment variables in Vercel

Either via CLI:
```bash
vercel env add TURSO_DATABASE_URL
vercel env add TURSO_AUTH_TOKEN
```
paste the values from Step 1 when prompted (choose Production, Preview,
and Development).

Or via dashboard: **Project → Settings → Environment Variables**, add
`TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN`, then redeploy.

## Step 7 — Deploy to production

```bash
vercel --prod
```
Vercel prints your live URL, e.g. `https://turso-user-api.vercel.app`.

## Step 8 — Test the live API

```bash
# Health check
curl https://<your-project>.vercel.app/api/health

# Create a user
curl -X POST https://<your-project>.vercel.app/api/users \
  -H "Content-Type: application/json" \
  -d '{"fname":"Juan","lname":"Dela Cruz","gender":"male","email":"juan@example.com","user_login":"juand"}'

# List users
curl https://<your-project>.vercel.app/api/users

# Get one user
curl https://<your-project>.vercel.app/api/users/1

# Update a user
curl -X PUT https://<your-project>.vercel.app/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"email":"newemail@example.com"}'

# Delete a user
curl -X DELETE https://<your-project>.vercel.app/api/users/1
```

---

## API reference

| Method | Endpoint          | Description        | Body (JSON)                                                                 |
|--------|--------------------|---------------------|-------------------------------------------------------------------------------|
| GET    | `/api/health`       | DB connectivity check | –                                                                            |
| GET    | `/api/users`        | List all users      | –                                                                            |
| POST   | `/api/users`        | Create a user       | `fname`, `lname`, `gender` required; `user_login`, `user_pass`, `user_level`, `branch_cd`, `email`, `user_activation_key`, `isActive` optional |
| GET    | `/api/users/:id`    | Get one user        | –                                                                            |
| PUT    | `/api/users/:id`    | Update a user (partial) | any subset of the columns above                                          |
| DELETE | `/api/users/:id`    | Delete a user        | –                                                                            |

All responses are JSON: `{ "success": true/false, ... }`.

## Notes

- `user_pass` is stored as plain text here to match your schema exactly.
  For a real login system, hash passwords (e.g. bcrypt) before insert —
  ask me and I'll add that.
- CORS is open (`*`) for easy testing; tighten `lib/cors.js` before
  production use with a real frontend origin.
- No auth/rate-limiting is included on these endpoints — add an API key
  check or Vercel middleware if this will be internet-facing.
