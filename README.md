# Stirling PDF

Self-hosted PDF toolbox ([Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF)):
sign, annotate, merge/split/reorder pages, OCR (eng, fra, deu bundled), compress, convert,
redact, forms. Runs on the Pi via Dokploy.

- URL: https://pdf.leojan.fr — HTTPS via Traefik only, no host port published
- Auth: Stirling's built-in login (free tier: up to 5 users, account locked 2h after 5
  failed attempts)
- Image: `stirlingtools/stirling-pdf` standard variant. Not `ultra-lite`: it has no login
  and no OCR.
- Server-side file storage is **off** (`STORAGE_ENABLED=false`): upload, process,
  download, nothing kept. Shared signing (sending a document to others) needs it, so it is
  off too.
- Email: SMTP is configured in the admin UI (first-login setup screen; Gmail
  `smtp.gmail.com:587`, app password), stored in `/configs/settings.yml`. Invites by email
  are forced on in compose (`MAIL_ENABLEINVITES=true`) since the UI doesn't expose them.
  Env vars override the UI: don't add other `MAIL_*` vars unless moving SMTP to compose.

## Setup

### 1. DNS

- A record `pdf` → the Pi's public IP in the leojan.fr console (Squarespace).
- AdGuard → Filters → DNS rewrites: `pdf.leojan.fr` → `192.168.178.13`.

### 2. Deploy in Dokploy

1. New Compose project pointing at this repo, Compose Path
   `docker-compose.yml,docker-compose.prod.yml`
2. Environment tab: `.env.example` values, with a strong `SECURITY_INITIALLOGIN_PASSWORD`
3. Domains tab: `pdf.leojan.fr` → service `stirling-pdf`, container port **8080**,
   HTTPS + Let's Encrypt on
4. Deploy. First start takes ~1-2 min (JVM); Traefik routes once the healthcheck passes.

### 3. First login

Log in with the initial admin from `.env`. Those two variables are only read while the user
DB is empty: changing them later does nothing, change the password in the app instead.
Add other users from the admin settings (they must change their password on first login).

## Configuration

Everything is set through `environment:` in `docker-compose.yml`; the generated
`/configs/settings.yml` lists every other option (`SECTION_KEY` env vars override it).

| Variable | Default | Purpose |
|---|---|---|
| `PUBLIC_URL` | — | Public URL, used for links and mobile QR features |
| `SECURITY_INITIALLOGIN_USERNAME` / `_PASSWORD` | — | First admin, first start only |
| `MEM_LIMIT` | `3g` | Container memory cap; the JVM sizes its heap from it (~70%) |

Idle memory is ~750 MB. Raise `MEM_LIMIT` to `4g` if large OCR jobs fail.

## Backup & restore

`/configs` is the only state: user DB (H2), `settings.yml`, and
`credential-encryption.key`. Dokploy → project → **Volume Backups**:

- Volume: `stirling_configs` (may appear as `{appName}_stirling_configs`)
- Destination: shared S3 bucket, prefix `stirling-pdf_backup/configs/`
- Schedule: `30 3 * * *`, keep latest `7`
- **Turn off container during backup: on**: the H2 DB file is not consistent while running

Restore:

```sh
docker compose stop stirling-pdf
# extract the archive into the stirling_configs volume
docker compose start stirling-pdf
```

## Upgrade

Bump the image tag in `docker-compose.yml` (one-line commit), read the release notes first:
https://github.com/Stirling-Tools/Stirling-PDF/releases
