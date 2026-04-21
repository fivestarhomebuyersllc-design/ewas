# Cloudflare Upload Guide

This project is ready for **Cloudflare Pages + Pages Functions**.

## Upload this repo structure

```text
5-star-home-buyers/
├─ .env.example
├─ .gitignore
├─ CLOUDFLARE_UPLOAD.md
├─ README.md
├─ package.json
├─ wrangler.toml
├─ server.js
├─ data/
├─ functions/
├─ migrations/
├─ public/
└─ src/
```

## Do not upload as a final deployment artifact

```text
server-*.log
*.zip
data/leads.jsonl
node_modules/
```

## Cloudflare setup

1. Push this repo to GitHub.
2. Connect the GitHub repo to Cloudflare Pages.
3. Set the build output directory to `public`.
4. Add the `DB` binding for Cloudflare D1.
5. Set these environment variables in Cloudflare Pages:
   - `ADMIN_PASSWORD`
   - `ADMIN_SESSION_SECRET`

## D1 schema

Apply the schema in:

[`migrations/0001_create_leads.sql`](./migrations/0001_create_leads.sql)

## Local launch

If you want to test locally before upload:

```powershell
$env:ADMIN_PASSWORD = "your-strong-password"
$env:ADMIN_SESSION_SECRET = "your-long-random-secret"
node server.js
```

## Notes

- `public/` contains the static site assets.
- `functions/[[path]].js` handles the Cloudflare routes, forms, and admin dashboard.
- `server.js` is for local Node development only.
- The form and admin dashboard will only work on Cloudflare if the D1 binding and secrets are set.
