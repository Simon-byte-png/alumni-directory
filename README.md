English | [简体中文](./README_CN.md)

# Alumni Directory

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18-339933?logo=nodedotjs&logoColor=white)](./package.json)

A self-hosted alumni directory you can deploy on your own. This repository ships the application and fictional samples only—no real organization names, rosters, or quiz banks. Each deployer supplies the database, domain, roster, and admission questions.

Local development uses JSON files and does not need a Tencent Cloud account. Production uses the deployer’s own Tencent CloudBase. Accounts, password hashes, quizzes, alumni baseline, registration profiles, and personal history live in that private database.

## Quickstart

This repo contains **sample/empty templates only**—not a real roster or question bank.

```bash
npm ci
npm test
npm start
```

Open <http://localhost:3000>. If `data/runtime/alumni-import.json` is missing, JSON mode loads `data/alumni.example.json` (no member records). Copy variables from [`.env.example`](./.env.example). Console steps, backup, and go-live checks: [DEPLOYMENT.md](./DEPLOYMENT.md).

## What you must wire up

1. **Database**: JSON locally; your own CloudBase in production
2. **Domain**: bind in the CloudBase console (the app never hardcodes a site URL)
3. **Three private data files**: alumni roster, existing member accounts, at least 3 active admission questions (pending-review list is optional)
4. **Secrets**: session signing key; backup key if cloud backup is enabled; admin password separately

## Domain

The app uses relative paths only. Bind a custom HTTPS domain on CloudBase Cloud Run. Mainland China domains need ICP filing first. Health: `/api/health`. Admin: `/admin`. Container listens on `PORT` (default `3000`).

Behind the platform reverse proxy, set `TRUST_PROXY=1` so quiz lockouts see the real client IP—only when the proxy correctly sets `X-Forwarded-For`.

## Database

Choose storage with `ALUMNI_STORAGE_DRIVER`: `json` (default, local) or `cloudbase` (production).

| Variable | When required | Default | Meaning |
| --- | --- | --- | --- |
| `ALUMNI_STORAGE_DRIVER` | production | `json` | set `cloudbase` online |
| `CLOUDBASE_ENV_ID` | `cloudbase` | none | database environment ID |
| `CLOUDBASE_APIKEY` | migrations / create-admin on your machine | none | server API key (or temporary `TENCENTCLOUD_SECRETID` / `TENCENTCLOUD_SECRETKEY`) |
| `CLOUDBASE_REGION` | optional | `ap-shanghai` | region |
| `CLOUDBASE_STATE_COLLECTION` | optional | `alumni_runtime` | doc DB collection (create first; deny client R/W) |
| `ALUMNI_SESSION_SECRET` | `cloudbase` | local JSON writes `session.key` | ≥32-byte random string; keep stable across deploys |
| `ALUMNI_BACKUP_ENABLED` | optional | off | set `1` for encrypted cloud backups on write/start |
| `ALUMNI_BACKUP_KEY` | when backup on | none | 64 hex chars (32 bytes), separate from session secret |
| `ALUMNI_BACKUP_PREFIX` | optional | `alumni-backups` | cloud storage prefix |
| `TRUST_PROXY` | Cloud Run recommended | `0` | set `1` on Cloud Run |
| `PORT` | optional | `3000` | listen port |

`cloudbaserc.json` is for the CloudBase CLI / “deploy from source” only. Keep `envId` aligned with `CLOUDBASE_ENV_ID`.

The collection holds two documents: `primary` (accounts, hashes, quizzes, roster, profiles, locks) and `analytics` (visit stats). Set Cloud Run min/max instances to **1**—two writers would overwrite the same document. Enable over-limit billing so the service is not stopped.

Without an alumni baseline in CloudBase, the site refuses to start and asks you to run `npm run migrate-roster` first.

## Private data files

Defaults under `data/runtime/` (gitignored; not copied into the Docker image). Shapes follow `data/*.example.json`.

| Default path | Env override | Purpose |
| --- | --- | --- |
| `data/runtime/alumni-import.json` | `ALUMNI_ROSTER_PATH` | alumni baseline |
| `data/runtime/account-seed.json` | `ALUMNI_ACCOUNT_SEED_PATH` | display names + usernames (no passwords) |
| `data/runtime/question-seed.json` | `ALUMNI_QUESTION_SEED_PATH` | registration quiz |
| `data/runtime/pending-account-review.json` | `ALUMNI_ROSTER_REVIEW_PATH` | optional pending review |

JSON mode can relocate the whole tree with `ALUMNI_STATE_DIR` (default `data/runtime/`), including generated `auth-state.json` and `session.key`.

### Roster

Each record needs `name`. Optional fields include `edu`, `cohort`, `cohortYear`, `status`, `industry`, `org`, `doing`, `city`, `cityNorm`, `willingContact`, `contact`, `offer`, `want`, `hiring`, `message`. `contact` is stored but omitted from ordinary search.

From Excel (fixed columns starting at B = name):

```bash
node import-xlsx.js "/absolute/path/roster.xlsx"
```

### Account seed

```json
{
  "accounts": [
    { "displayName": "Name", "username": "login" }
  ]
}
```

Initial password equals `username`; members should change it after login. Re-import does not reset existing passwords.

### Quiz bank

This repo has **no real questions or answers**. Provide at least 3 active questions via admin UI or `question-seed.json` (`id`, `prompt`, `options` 2–6, `correctIndex`, optional `active` / `notes`). Correct answers are never sent to the browser quiz API.

## Migration and admin

```bash
ALUMNI_STORAGE_DRIVER=cloudbase \
CLOUDBASE_ENV_ID=your-env-id \
CLOUDBASE_APIKEY=your-server-api-key \
npm run migrate-roster -- --dry-run
```

Drop `--dry-run` after checking counts/SHA-256. Use `--replace` only to overwrite an existing different baseline.

```bash
ALUMNI_ADMIN_USERNAME=admin \
ALUMNI_ADMIN_NAME="Admin" \
ALUMNI_ADMIN_PASSWORD="at-least-12-chars" \
npm run create-admin
```

Bootstrap without DB: `ALUMNI_ADMIN_BOOTSTRAP_PASSWORD` (≥12) + `ALUMNI_ADMIN_USERNAME` create the admin once if missing.

## Public fields

Search/display fields come from `publicFields` in [config.js](./config.js). `contact` is not in that list.

## Do not commit

`data/runtime/`, real rosters, account seeds, quizzes, pending lists, `.env`, CloudBase API keys, `ALUMNI_SESSION_SECRET`, `ALUMNI_BACKUP_KEY`, admin passwords, DB backups, raw Excel.

## License

MIT. See [LICENSE](./LICENSE).
