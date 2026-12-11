# Keje

Keje is a personal YouTube content-production and publishing workflow application.

It converts lecture audio recordings and background artwork into ready-to-upload YouTube videos using FFmpeg, manages the content-production workflow, backs rendered videos up to Google Drive, and integrates with the YouTube Data API for uploading and scheduled publication.

```
Lecture audio
     +
Background image
     +
Content metadata
     ↓
Keje Content Studio
     ↓
Laravel queue
     ↓
FFmpeg
     ↓
YouTube-ready MP4
     ├── Google Drive
     └── YouTube
```

The manual workflow it replaces — Audacity pre-processing, a hand-written FFmpeg shell script, manual Drive upload, manual YouTube scheduling — collapses into one form and one **Render** button. **The Audacity step is gone**: Keje accepts the original recording and normalises it itself.

```
apps/
├── api/   Laravel 12 REST API
│         queue jobs · FFmpeg · Google Drive · YouTube
│
└── web/   Next.js 15 Content Studio UI
```

---

## Fresh install — local mode

The API runs on your machine. Requires **Node ≥ 20**, **PHP ≥ 8.2**, **Composer**.

```bash
# 1. Clone into the name you want for your project
git clone https://github.com/thoriqmacto/monorepo.git my-project
cd my-project

# 2. Start a fresh Git repository for this project
rm -rf .git
git init
git branch -M main

# 3. Install Node dependencies
npm install

# 4. Interactive setup — picks project name, mode, port, auth mode
npm run setup

# 5. Start everything
npm run dev
```

> **Windows PowerShell** — replace step 2 with:
> ```powershell
> Remove-Item -Recurse -Force .git
> git init
> git branch -M main
> ```

> **Why remove `.git`?** `git clone` creates a repository already linked to the original `monorepo` remote. Removing `.git` and running `git init` gives your project a clean history with no connection to the starter. If you'd rather keep the starter's history, skip step 2 and jump to [keeping the starter history](#keeping-the-starter-history) below.

What the setup wizard asks:

| Prompt | Notes |
|---|---|
| **Project name** | Sets `APP_NAME` (Laravel) and `NEXT_PUBLIC_APP_NAME` (browser title). Defaults to the directory name. |
| **Where will the API run?** | Pick "Local machine". |
| **Laravel Herd?** (macOS only) | If yes: asks for Herd parked root + project slug, symlinks `apps/api` there. API URL becomes `http://<slug>.test`. |
| **API port** (no Herd) | Default `8000`. API URL becomes `http://localhost:<port>`. |
| **Auth mode** | `bearer` (default) or `cookie`. |
| **Seed demo user?** | Creates `demo@example.com` / `password`. |

Visit **http://localhost:3000** → sign in or register → `/dashboard`.

**Demo credentials** (after seeding):

```
email    demo@example.com
password password
```

---

## Fresh install — remote mode

The API is hosted elsewhere; only the Next.js frontend runs locally.

```bash
# 1. Clone into the name you want
git clone https://github.com/thoriqmacto/monorepo.git my-project
cd my-project

# 2. Start a fresh Git repository for this project
rm -rf .git
git init
git branch -M main

# 3. Install Node dependencies
npm install

# 4. Interactive setup
npm run setup

# 5. Start the frontend only
npm run dev:web
```

When prompted:

| Prompt | Example value |
|---|---|
| **Project name** | `My App` |
| **Where will the API run?** | Pick "Remote backend". |
| **Backend API origin** | `https://api.example.com` (no path) |
| **Frontend origin** | `https://app.example.com` (for CORS) |
| **Auth mode** | `bearer` (default) |

Laravel bootstrap (migrate, key:generate) is skipped in remote mode — run those on the remote host.

---

## Connect the new project to GitHub

After running setup, create an **empty** GitHub repository (no README, no `.gitignore`, no license — adding those creates a commit that conflicts with your first push). Then:

```bash
git add .
git commit -m "Initial project setup"
git remote add origin https://github.com/<username>/<new-repository>.git
git push -u origin main
```

---

## Keeping the starter history

If you want to preserve the starter's Git history and simply point the repository at your own remote, skip the `rm -rf .git` step and replace the remote instead:

```bash
git remote remove origin
git remote add origin https://github.com/<username>/<new-repository>.git
git push -u origin main
```

---

## Non-interactive install

```bash
# Local
node scripts/setup.mjs \
  --non-interactive \
  --project-name="My App" \
  --mode=local \
  --auth-mode=bearer \
  --port=8000 \
  --seed

# Remote
node scripts/setup.mjs \
  --non-interactive \
  --project-name="My App" \
  --mode=remote \
  --api-url=https://api.example.com \
  --frontend-origin=https://app.example.com
```

---

## How project naming works

When you clone the repo as `my-project` and run setup, the setup wizard:

1. Prompts "Project name" — defaults to the directory name (e.g. `My Project` from `my-project`).
2. Writes `APP_NAME=My Project` into `apps/api/.env` — controls the Laravel app name, mail sender name, and log prefix.
3. Writes `NEXT_PUBLIC_APP_NAME=My Project` into `apps/web/.env.local` — used for the browser tab title and any UI branding.

To rename the project later without re-running full setup:

```bash
npm run setup:env   # reruns only the env-writing step
```

Or edit the two env files directly:

```bash
# apps/api/.env
APP_NAME=New Name

# apps/web/.env.local
NEXT_PUBLIC_APP_NAME=New Name
```

---

## Setup modes

### Local mode (default)

```bash
npm run setup           # pick "Local machine"
```

Setup writes `apps/api/.env` and `apps/web/.env.local`, runs `composer install`, creates `apps/api/database/database.sqlite`, runs `php artisan key:generate` and `php artisan migrate`.

### Remote mode

```bash
npm run setup           # pick "Remote backend"
```

Setup writes env files and installs Node dependencies. Laravel bootstrap is skipped.

---

## How the auth flow works

- **Default: Sanctum bearer token.**
  - `POST /api/v1/login` returns `{ user, token, expires_at }`.
  - The web app stores `{ token, user, expiresAt }` in `localStorage`.
  - Every request sends `Authorization: Bearer <token>`.
  - `POST /api/v1/logout` revokes the token.
  - On `401`, the client dispatches `auth:expired`, clears storage, and sends the user to `/login`.
- **Alternative: Sanctum SPA cookie.**
  - Set `NEXT_PUBLIC_AUTH_MODE=cookie`.
  - Set `CORS_SUPPORTS_CREDENTIALS=true` and include your web origin in `SANCTUM_STATEFUL_DOMAINS`.
  - The `cookie` adapter primes `/sanctum/csrf-cookie` before each mutating call.
- **Frontend-only dev: `mock`.**
  - Set `NEXT_PUBLIC_AUTH_MODE=mock`.
  - No HTTP calls are made. Login/register instantly "succeed" as a fixture user.
  - Useful when the Laravel API is intentionally offline and you only want to iterate on UI.

### Where each session lands

- Signed in, visiting `/`, `/login` or `/register` → redirected to `/dashboard`.
- Signed out, visiting `/dashboard`, `/studio` or `/settings` → redirected to `/login?next=<where you were going>`, and sign-in returns you there. Only same-site paths are accepted; anything else falls back to `/dashboard`.
- Signed out, visiting `/` → the public landing page, as normal.
- `/forgot-password`, `/reset-password` and `/verify-email` stay reachable either way, because they are opened from emailed links.

The `auth_hint` cookie only decides which page renders first, so the anonymous
landing page never flashes for a signed-in user. It is **not** authorization:
the bearer token and `/me` remain authoritative, and a stale hint is cleared as
soon as the app finds no stored token.

Adapters live in `apps/web/lib/auth/adapters/`. Adding a new auth method = implement one more adapter.

### Password reset

Shipped and enabled by default:

- `POST /api/v1/forgot-password` → emails a reset link to the user.
- `POST /api/v1/reset-password` → consumes a valid token to set a new password.
- The reset URL in the email points at `${FRONTEND_URL}/reset-password?token=…&email=…` (configured in `App\Providers\AppServiceProvider::boot`).
- In local dev the default mail driver is `log`, so the link appears in `apps/api/storage/logs/laravel.log`.
- Frontend pages: `/forgot-password`, `/reset-password`.

### Email verification

The `User` model implements `MustVerifyEmail`. After register, Laravel sends a signed verification link (TTL controlled by `VERIFICATION_LINK_TTL_MINUTES`, default 60).

- The link in the email points at the **backend** route `/api/v1/email/verify/{id}/{hash}`. The `signed` middleware verifies the URL hasn't been tampered with — no auth header required.
- On success the backend redirects to `${FRONTEND_URL}/verify-email?status=verified`. On a wrong hash → `?status=invalid`. On a tampered signature → 403.
- `/api/v1/email/verification-notification` (auth required, throttled) lets a signed-in user resend the email.
- Changing your email via `PATCH /api/v1/me` clears `email_verified_at` and triggers a new verification email automatically.
- The starter does **not** apply the `verified` middleware to any route — it just makes verification status available. Add `->middleware('verified')` to any route you want to gate.
- Frontend: `/verify-email` page (handles the redirect-back), plus a "Verify your email" card in `/settings` with a "Resend" button shown only when the user is unverified.

---

## API routing / base URL

- `NEXT_PUBLIC_API_BASE_URL` is the **fully-prefixed** base (e.g. `http://localhost:8000/api/v1`). Client code calls `/login`, `/me`, `/logout` — the axios instance prepends it.
- `apps/web/app/api/[...path]/route.ts` is a same-origin proxy handler for SSR or cross-origin-sensitive setups. It reads `API_PROXY_TARGET` (or derives it from `NEXT_PUBLIC_API_BASE_URL`).

Endpoints (all JSON):

| Method | Path | Auth | Notes |
|---|---|---|---|
| GET  | `/api/ping` | public | Health. |
| POST | `/api/v1/register` | public | Throttled. |
| POST | `/api/v1/login` | public | Throttled. |
| POST | `/api/v1/forgot-password` | public | Throttled. |
| POST | `/api/v1/reset-password` | public | Throttled. |
| GET  | `/api/v1/me` | bearer | Current user. |
| PATCH | `/api/v1/me` | bearer | Update name/email. |
| PATCH | `/api/v1/me/password` | bearer | Change password (requires current). Revokes other tokens. |
| POST | `/api/v1/email/verification-notification` | bearer | Re-send the verify-your-email link. Throttled. |
| GET  | `/api/v1/email/verify/{id}/{hash}` | signed URL | Email verification target. Marks user verified, redirects to `${FRONTEND_URL}/verify-email?status=verified`. |
| POST | `/api/v1/logout` | bearer | Revokes current token. |
| GET  | `/api/v1/notes` | bearer | Example resource — list. |
| POST | `/api/v1/notes` | bearer | Example resource — create. |
| DELETE | `/api/v1/notes/{id}` | bearer | Example resource — delete. |

Public auth endpoints are rate-limited to `AUTH_THROTTLE_PER_MINUTE` requests per minute (default `10`), keyed by authenticated user or IP. Exceed the limit and the API responds `429`.

---

## Scripts

From the repo root:

```bash
npm run dev         # Turbo: web + api in parallel
npm run dev:web     # just web
npm run dev:api     # just api (php artisan serve)
npm run build       # Turbo build
npm run lint        # Turbo lint
npm run typecheck   # Turbo typecheck (web only)
npm run test        # Turbo test (runs api tests)
npm run test:api    # apps/api php artisan test
npm run setup       # interactive setup
npm run setup:env   # rewrite env files only
npm run setup:check # preflight + ping smoke test
```

---

## Re-running setup safely

`npm run setup` is idempotent. Existing `.env` values are preserved; only keys you're actively changing get rewritten. A `.bak` copy is saved next to each env file before overwriting.

If you need to start over:

```bash
rm apps/api/.env apps/web/.env.local
npm run setup
```

---

## Environment reference

### `apps/api/.env`
See `apps/api/.env.example`. Key values the setup script manages:

- `APP_NAME` — project name used in mail sender, log prefix, and session cookie name.
- `APP_URL` — full URL the API is served at.
- `CORS_ALLOWED_ORIGINS` — comma-separated origins the browser may call from.
- `CORS_SUPPORTS_CREDENTIALS` — `true` only in SPA-cookie mode.
- `SANCTUM_STATEFUL_DOMAINS` — only matters in SPA-cookie mode.
- `SANCTUM_TOKEN_EXPIRATION_HOURS` — bearer token lifetime (default 8).
- `APP_TIMEZONE` — `Asia/Pontianak`. Timestamps are still stored UTC; this is the timezone the app reasons in, so behaviour never depends on the VPS clock's timezone.
- `QUEUE_CONNECTION` — must not be `sync`; rendering runs on the `media` queue.

Media rendering (API host only — see `apps/api/.env.example` for the annotated list):

- `MEDIA_FFMPEG_PATH`, `MEDIA_FFPROBE_PATH` — binaries on the render host.
- `MEDIA_FONT_FILE`, `MEDIA_FONT_BOLD_FILE` — TrueType fonts the templates draw with.
- `MEDIA_MAX_AUDIO_MB` (512), `MEDIA_MAX_IMAGE_MB` (20) — upload ceilings.
- `MEDIA_VIDEO_WIDTH`, `MEDIA_VIDEO_HEIGHT`, `MEDIA_VIDEO_FPS` — output canvas.
- `MEDIA_VIDEO_CRF`, `MEDIA_VIDEO_PRESET` — H.264 quality/speed.
- `MEDIA_WAVE_WIDTH`, `MEDIA_WAVE_HEIGHT`, `MEDIA_WAVE_COLOR`, `MEDIA_WAVE_MODE` — waveform.
- `MEDIA_AUDIO_SAMPLE_RATE`, `MEDIA_AUDIO_BITRATE` — output audio track.
- `MEDIA_LOUDNORM_ENABLED` — EBU R128 loudness normalisation. **Off by default.**
- `MEDIA_RENDER_TIMEOUT` — ceiling for one render; keep below the worker's `--timeout`.
- `MEDIA_STREAM_LINK_TTL_MINUTES` — lifetime of a signed playback link.

Google — **secrets, API host only, never Vercel, never `NEXT_PUBLIC_*`**:

- `GOOGLE_YOUTUBE_CLIENT_ID`, `GOOGLE_YOUTUBE_CLIENT_SECRET`, `GOOGLE_YOUTUBE_REDIRECT_URI` — the YouTube OAuth client.
- `GOOGLE_DRIVE_CLIENT_ID`, `GOOGLE_DRIVE_CLIENT_SECRET`, `GOOGLE_DRIVE_REDIRECT_URI` — the Drive OAuth client. Separate on purpose; see [Google setup](#google-setup).
- `GOOGLE_DRIVE_FOLDER_ID` — optional; a folder is created by name when unset.
- `GOOGLE_DRIVE_FOLDER_NAME` — default `Keje YouTube Outputs`.
- `YOUTUBE_EXPECTED_CHANNEL_ID` — uploads are blocked when the connected channel differs.
- `YOUTUBE_DEFAULT_CATEGORY_ID` — default `27` (Education).
- `GOOGLE_CONSENT_SCREEN_TESTING` — set `true` **only** while the consent screen is still in Testing. See [Knowing before it breaks](#knowing-before-it-breaks).
- `GOOGLE_TESTING_GRANT_DAYS` — default `7`; Google's Testing-mode refresh token lifetime.
- `GOOGLE_HEALTH_WARN_WITHIN_HOURS` — default `48`; how early the countdown starts warning.
- `GOOGLE_HEALTH_ALERT_EMAIL` — where connection alerts go. Blank falls back to the account's own address.
- `GOOGLE_HEALTH_ALERT_REPEAT_HOURS` — default `24`; how long before the same unresolved problem is raised again.
- `GOOGLE_DRIVE_RESERVE_BYTES` — default 1 GiB; headroom Keje never spends in any account. See [Backing up to several Drive accounts](#backing-up-to-several-drive-accounts).
- `GOOGLE_DRIVE_QUOTA_TTL_MINUTES` — default `60`; how long a cached quota is trusted.

### `apps/web/.env.local`
See `apps/web/.env.local.example`.

- `NEXT_PUBLIC_APP_NAME` — shown in the browser tab and any UI branding spots.
- `NEXT_PUBLIC_API_BASE_URL` — includes `/api/v1`.
- `NEXT_PUBLIC_AUTH_MODE` — `bearer` (default) or `cookie`.
- `API_PROXY_TARGET` — server-side proxy target (origin only, no path).

---

## Troubleshooting

- **CORS errors in the browser.** Make sure your web origin is listed in `CORS_ALLOWED_ORIGINS` on the API. Re-run `npm run setup` and restart `php artisan serve`.
- **`401` on `/me` right after login.** You're probably in SPA-cookie mode without `CORS_SUPPORTS_CREDENTIALS=true` or with a missing `SANCTUM_STATEFUL_DOMAINS` entry. Or, in bearer mode, localStorage was cleared. Switch back to bearer (the default) with `npm run setup:env`.
- **`/dashboard` redirects to `/login`.** Middleware relies on the `auth_hint` cookie set at login time. If you cleared cookies, sign in again.
- **`/` redirects to `/dashboard` when you expect the landing page.** That is the `auth_hint` cookie doing its job. If you are actually signed out, load the page once: the app clears the stale hint on boot and `/` becomes public again. To browse the landing page while signed in, sign out first.
- **A migration failed partway on MySQL/MariaDB.** MySQL commits each DDL statement immediately and cannot roll a schema change back, so a failure leaves the earlier statements applied and the migration unrecorded. Keje's migrations are written to be safe to re-run over that partial state: fix the cause, then `php artisan migrate --force` again. `php artisan down` / `php artisan up` bracket the deploy, so the app stays in maintenance mode until it succeeds.
- **`tempnam(): file created in the system's temporary directory`.** Blade could not write a compiled view, because `storage/framework/views` is not writable by the PHP-FPM user — usually because a deploy running as another user created those files first. This is almost always a *secondary* failure: it happens while rendering the error page, so the exception that actually broke the request is discarded with it. **Look in `storage/logs/laravel.log` for the real error.** Fix the permissions per [Permissions](#permissions), then `php artisan media:diagnose`, which checks every directory both users need.
- **`Call to undefined method …Controller::someMethod()` after a deploy.** The deploy died before its cache-building steps, so `bootstrap/cache` still holds routes and config compiled from the *previous* release while the code on disk is the new one. The stale route cache points at controller methods that release renamed or removed. Fix with `php artisan optimize:clear`, then rebuild: `php artisan config:cache && php artisan route:cache && php artisan view:cache`. The deploy workflow now clears these automatically when a run fails.
- **An OAuth callback, password-reset link or verification redirect points at `http://localhost:3000` in production.** `php artisan config:cache` stops Laravel from loading `.env`, so `env()` returns null everywhere outside `config/*.php` and falls back to its default. Every browser-facing URL the API builds comes from `config('app.frontend_url')` for this reason — set `FRONTEND_URL` in `apps/api/.env` and re-run `php artisan config:cache`. A test (`ConfigCachingTest`) fails the build if `env()` is reintroduced into runtime code.
- **A recording upload comes back `422` and the file is fine.** Two different server problems produce this, and the response body now tells them apart. *"The recording did not finish uploading…"* means PHP dropped the file before Laravel saw it: `upload_max_filesize` is smaller than the recording (`post_max_size` too large to trigger a `413`, so it looks like a validation failure). The message names both current values — raise them per [Upload limits](#upload-limits), reload PHP-FPM, and check `client_max_body_size` in Nginx while you are there. *"The media toolchain is unavailable on this server"* with a `503` means ffprobe is missing or `MEDIA_FFPROBE_PATH` is wrong; without it every upload looks corrupt. `php artisan media:diagnose` checks both, including the PHP limits against `MEDIA_MAX_AUDIO_MB`, so run it after any deploy.
- **Media reports as missing but `sudo` can see it.** A permission problem, not a lost file: read permission on the file is useless without **execute on every directory above it**, and PHP cannot tell the two apart — `is_file()` returns false either way. `php artisan render:preflight <project-uuid>` now distinguishes them and names the directory that blocks:

  ```
  ✖ Audio              cannot be reached — a parent directory is closed
    database path ........ content/<uuid>/source/audio.mp3
    absolute path ........ /var/www/keje/apps/api/storage/app/private/content/<uuid>/source/audio.mp3
    exists ............... unknown — parent not traversable
    owner ................ www-data
    group ................ www-data
    mode ................. 0700
    Cannot traverse: /var/www/keje/apps/api/storage/app/private/content/<uuid>
  ```

  From a shell, as the user that is failing — not via `sudo`, which passes every check:

  ```bash
  whoami
  id                                    # is www-data in the group list?
  getent group www-data                 # is the deploy user in the member list?

  # Every component from / down, with the first closed door marked:
  namei -l /var/www/keje/apps/api/storage/app/private/content/<uuid>/source/audio.mp3

  stat -c '%A %a %U:%G %n' storage storage/app storage/app/private

  test -r <absolute-path> && echo readable || echo NOT readable
  sudo -u www-data test -r <absolute-path> && echo www-data ok || echo www-data blocked
  ```

  `id` reads the current session: after `usermod -aG www-data deploy` the group only appears in a **new login session**. See [Permissions](#permissions) for the fix and why a one-time `chmod` does not hold.
- **A render fails with "The source audio is missing from storage".** The database says the file is there and the disk disagrees. It is almost never the upload: check `php artisan render:preflight <project-uuid>`, which prints the absolute path it looked for so you can `ls` it. The usual causes are a deploy that replaced `storage/` (releases must share it — symlink `storage/app` to a persistent directory, never ship a fresh one per release), or a worker running from a different directory than PHP-FPM. Recovery is to re-upload the recording from the studio and render again; the render endpoint now refuses to queue a project whose recorded files are gone, so you get an immediate message instead of a job that fails minutes later.
- **A render is stuck and you want to know where.** Run `php artisan render:status` on the API server. It prints the media queue's depth and the recent attempts, and gives each one a verdict — waiting normally, nothing is consuming the queue, claimed by a worker that then died, encoding, or failed with its error. Add `--log` for the FFmpeg output of an attempt, `--project=<uuid>` to narrow it. It is read-only; it never re-queues or cancels anything.
- **A render stays queued at 0% forever.** Nothing is consuming the `media` queue. Renders are dispatched with `onQueue('media')`, so a worker started as a plain `php artisan queue:work` listens to `default` only and never touches them — no error, just a job that waits. The studio now says so after two minutes instead of showing a progress bar that implies work is happening, and `php artisan media:diagnose` reports the pending backlog. Start the worker with the queue named — `php artisan queue:work --queue=media,default --timeout=7200 --tries=2` — or check Supervisor is running it, per [Queue worker](#queue-worker). Nothing is lost while it waits: the queued attempt runs as soon as a worker appears. `php artisan queue:failed` lists attempts that ran and failed, which is a different problem.
- **Herd link fails.** You're on Linux/Windows — Herd integration is macOS only. Answer "no" to the Herd prompt and use `php artisan serve`.
- **Requests fail with `(blocked:csp)` in the browser console.** The frontend's Content-Security-Policy must name the Laravel API origin, because on Vercel the API is a *different* origin. The policy in `apps/web/next.config.ts` derives that origin from `NEXT_PUBLIC_API_BASE_URL` at **build time** and adds it to `connect-src`, `img-src` and `media-src`. So if the variable is missing, wrong, or was changed without redeploying, the browser blocks login, artwork and video playback before any request reaches Laravel. Set `NEXT_PUBLIC_API_BASE_URL` in the Vercel project and **redeploy** — changing it alone is not enough. Confirm with `curl -sI https://<your-app> | grep -i content-security-policy`; `connect-src` should list your API origin, not just `'self'`.

---

## Kajian Tematik video template

`kajian-tematik` is the first production template. The background artwork you upload should be **clean** — no titles, no speaker name, no branding burnt in. Keje overlays all eight elements automatically from the database, so the same artwork can be reused across a whole series.

| # | Element | Source | Behavior |
|---|---------|--------|----------|
| 1 | Topic | `ContentTopic` | Top-left; conceptually maps to a YouTube playlist |
| 2 | Topic sequence | `ContentProject` | Stored as an integer, rendered as `TEMA #N` |
| 3 | Speaker label | Template | Constant `USTADZ`, muted grey, never entered per project |
| 4 | Speaker name | `Speaker` | Bright white, uppercased for render only |
| 5 | Branding | Template asset | Constant `KAJIAN ● TEMATIK`, committed PNG |
| 6 | Primary title | `ContentProject` | Largest font, **exactly one row**, auto-shrinks to fit |
| 7 | Subtitle | `ContentProject` | Smaller, **maximum two rows**, balanced word wrap |
| 8 | Part | `ContentProject` | Stored as an integer, rendered as `~ PART-N ~`; omitted when null |

Elements #3 and #4 share a baseline despite their different sizes. #6 never wraps: it shrinks from its preferred size down to a floor, and if it still does not fit the render is **refused with a message** rather than cropping the text. #7 behaves the same way for two lines and never produces a third.

### Geometry and typography

All of it lives in one file — `apps/api/resources/media/templates/kajian-tematik/template.php`. Nothing is hardcoded in a service or a controller.

| Element | Position (1280×720) | Font | Size | Min size | Colour | Align | Max lines |
|---|---|---|---|---|---|---|---|
| #1 Topic | x 48, y 46, w 640 | sans_bold | 30 | 20 | `#FFFFFF` | left | 1 |
| #2 Topic sequence | x 48, y 88, w 640 | sans_bold | 24 | 18 | `#DCDCDC` | left | 1 |
| #3 Speaker label | centred group, baseline 232 | sans_bold | 22 | 16 | `#B5B5B5` | — | 1 |
| #4 Speaker name | centred group, baseline 232 | sans_bold | 32 | 20 | `#FFFFFF` | — | 1 |
| #5 Branding | x 1022, y 42, 210×76 | *(image asset)* | — | — | — | — | — |
| #6 Primary title | x 48, y 286, w 1184 | sans_bold | 72 | 38 | `#FFFFFF` | center | 1 |
| #7 Subtitle | x 100, y 380, w 1080 | sans_bold | 38 | 24 | `#F0F0F0` | center | 2 |
| #8 Part | x 48, y 486, w 1184 | sans_bold | 28 | 20 | `#FFFFFF` | center | 1 |
| Waveform | x 320, y 540, 640×150 | — | — | — | red, `cline` | — | — |

Safe margin is 48 px on every edge. Everything below y 540 is the reserved waveform zone, so the wave can never collide with the part marker or the subtitle.

Adding another template means adding another directory under `resources/media/templates/` — the renderer, the models and the API do not change.

---

## The content workflow

**New content** is one form. The title, the topic and its sequence, the speaker, and the YouTube playlist, category, language and privacy are all settled there, in one pass:

1. Enter the **title**. It is the YouTube title too unless you untick the box — see below.
2. Create or select a **Topic** (`Riyadhush Shalihin`), and set the **topic sequence** (`11` → renders as `TEMA #11`). Keje suggests the next free number.
3. Create or select a **Speaker** (`Syafiq Riza Basalamah`).
4. Choose the **YouTube defaults** — playlist, category, video language, privacy.

Then, on the project page:

5. Upload the **lecture audio** — the original recording, straight off the recorder.
6. Upload the **clean background artwork**.
7. Enter the **primary title** (`Keutamaan Lapar, Hidup`), **subtitle** and optional **video part** (`3` → `~ PART-3 ~`) — the text drawn on the frame.
8. Review the **Kajian Tematik preview**.
9. **Render**, and monitor progress.
10. Preview and download the MP4.
11. Back up to Google Drive.
12. Upload to YouTube, immediately or scheduled.

The last two are independent of each other and of the render: a failed Drive backup never invalidates a good render, and rendering never publishes anything on its own.

**Why the media is not on the create form.** An upload is attached to a project, so the project has to exist before a file can be handed to it. That is also why creating early is right rather than a compromise: a half-filled form should not hold a 500 MB recording hostage while somebody decides on a subtitle.

### One title, two places

A project has a working title — what it is called in the Studio — and a YouTube title, which is what the world sees. For most videos they are the same sentence, so **they start joined**: one field, a checkbox ticked by default, and no reason to type it twice.

Unticking reveals the YouTube title already filled in from the working one, because changing a word of a title should not mean retyping it. Ticking it again is not destructive — what you typed is kept aside and comes back if you untick.

**Both fields stop at YouTube's 100 characters.** The working title obeys the stricter rule too, because while the box is ticked it *is* the YouTube title; letting it run longer would make the checkbox quietly untrue. A counter appears in the last twenty characters rather than sitting there from the first keystroke.

### Duplicate

A series is the same every week apart from the recording, so any project can seed the next one — from its row in the Studio list, or from the project page.

What carries over is everything that describes the **series**: topic, sequence, speaker, template, the drawn title text, the render settings, and the YouTube title, description, tags, category, language, privacy and playlist.

What never carries over is anything describing **one recording**: the audio, the artwork, the render and its output, the Drive backup, the video id and its publication history. A duplicate is a project that has never been rendered or uploaded, and every one of those columns keeps its default. That is the half worth being strict about — a copy that inherited a video id would let the studio believe a brand new project was already published, and every "replace this video" path would then point at the original's live lecture.

Three fields get a deliberate value rather than a copy: the title gains ` (copy)`, the topic sequence takes the topic's **next free number** (two `TEMA #11`s is a rendering bug that only shows up in the finished video), and any **scheduled publish time is dropped** — a schedule names one moment, and that moment belongs to the video already on the channel.

---

## Media pipeline

### Reusing a recording

One lecture often becomes several videos — the same three hours trimmed three different ways — so the audio slot offers **Use existing** beside **Upload**. It lists every project of yours whose recording is still on the server, and copies the one you pick into this project.

**It copies rather than sharing the file, and that is the whole design.** Everything else here assumes a project owns the files under its own directory: deleting a project removes that directory outright, the retention pruner frees a project's sources once its render is backed up, and the storage inventory attributes bytes by directory. A second project pointing at the first one's file would turn every one of those into a way to delete a recording somebody is still using. The cost is disk — two projects trimming one lecture hold two copies — which the Storage page can see and the pruner can reclaim. That is the better failure mode than a dangling path, and the panel says so before you pick.

**The browser names a project, never a file.** This is the one feature in the studio that could plausibly have been built as "tell the server which file to use". It is not: the picker sends a project UUID, the server looks it up scoped to the caller and reads that project's own stored path. There is no file identifier in the payload at all, and a test asserts no path, no `content/` prefix and no `storage_path()` appears in the listing.

The copy arrives **whole, with nothing trimmed** — two projects reusing one lecture is exactly the case where each wants a different section. Its facts are re-probed from the copy rather than carried across from the row, on the same principle as an upload: trust ffprobe.

A recording whose bytes have been pruned is not offered. Pruning nulls the path and keeps the name and duration, so a project can describe a recording long after the file is gone; offering one would be offering nothing.

### Changing the recording clears the cuts

Whenever a project's recording changes — uploaded or reused — its cut marks are cleared.

Cuts are absolute timestamps into the recording, and nothing ties them to the file they were drawn against. Left in place across a replacement they apply to the *new* timeline instead, removing ninety seconds from somewhere nobody chose, in a video that renders without complaint and is simply wrong. Marking them again costs minutes and is visible; the alternative costs a bad render that looks fine until somebody watches it.

**Audio in** — `.mp3`, `.mpeg`, `.mpg`, `.m4a`, `.wav`, `.aac`. The extension and the browser's MIME type are treated as claims only: **ffprobe** decides whether a file is usable, and reports codec, duration, sample rate, channels and bitrate. A file with no audio stream is rejected and deleted. An MPEG carrying both video and audio is accepted — the first audio stream is used.

**Background in** — `.jpg`, `.jpeg`, `.png`, `.webp`, verified as a real image and measured. Scaled to **cover** 1280×720 and centre-cropped, preserving aspect ratio. Images are never stretched, and the uploaded file is never modified — the readability gradient exists only during the render.

**Video out**

| | |
|---|---|
| Resolution | 1280 × 720 (16:9) |
| Container | MP4, `+faststart` |
| Video | H.264, High profile, `yuv420p`, 30 fps, CRF 20, preset medium |
| Audio | AAC, 48 kHz, 256 kbps |
| Duration | the source audio's duration |

Sprint 1 normalises the container, codec and sample rate only. **EBU R128 loudness normalisation is wired in but OFF by default** — lecture audio should not be materially altered without intent. Enable it per project via `render_settings.loudnorm`, or globally with `MEDIA_LOUDNORM_ENABLED`.

---

## Rendering architecture

```
Browser
   ↓
Next.js / Vercel          UI · forms · uploads · previews · polling
   ↓  HTTPS
Laravel / VPS             auth · validation · private media · API
   ↓
Laravel queue (database)  the "media" queue
   ↓
FFmpeg / ffprobe          on the VPS
   ↓
MP4 on the private disk
   ├── Google Drive
   └── YouTube
```

**FFmpeg never runs on Vercel, and never inside an HTTP request.** Rendering is always dispatched to `RenderContentProjectJob` on the `media` queue; the render endpoint returns `202` immediately and the studio polls for progress.

### Cancelling a render

A render is the longest thing Keje does, and the properties it draws — the
titles, the artwork, the cuts — are exactly what you notice is wrong the
moment the encode starts. **Cancel** sits next to the progress bar on the
project page and stops it.

It matters more than it sounds, because a second render is refused while the
first is in flight. Before this existed, a typo in a title meant waiting out a
render nobody wanted before being allowed to start the one they did.

There are two cases, and they behave differently on purpose:

| State when you press Cancel | What happens | What the API returns |
|---|---|---|
| **Queued** — no worker has picked it up | The attempt ends immediately. A worker that later takes the job finds it finished and does nothing. | `202` with `outcome: cancelled` |
| **Rendering** — FFmpeg is encoding | The request leaves a note the worker is looking for. It reads it within about two seconds, sends FFmpeg `SIGTERM`, and records the result. | `202` with `outcome: stopping` |

The second case cannot be instant and does not pretend to be: FFmpeg is in a
queue worker, possibly on another host, and a web request cannot reach it.
While the shutdown is in progress the status endpoint reports
`cancel_requested: true`, the button reads **Stopping…**, and the progress bar
goes grey — it is still where the encode got to, but it is no longer progress
towards anything.

`cancel_requested_at` is written in **both** cases, not only the second. A
cancellation arriving in the instant a worker is claiming the attempt would
otherwise write `cancelled` a fraction before the worker wrote `rendering`,
and the render nobody wanted would run to completion. The flag is what the
worker re-reads mid-encode, so whichever side wins that race the encode still
stops.

**A cancelled render is not a failed one.** `render_status` becomes
`cancelled`, the badge is neutral rather than red, and `render_error` stays
null — nothing went wrong, somebody changed their mind. Concretely that means:

- The job never retries. A `RenderCancelledException` is caught and recorded
  rather than rethrown; letting it escape would put the job through `$tries`
  and start the encode that was just stopped.
- Post-render actions never run. A render with **Back up to Drive** or
  **Upload to YouTube** ticked publishes nothing if it was cancelled.
- The partial MP4 in `temp/` is deleted. Only a complete encode is ever moved
  into `renders/`, so nothing half-written can be served or backed up.
- The project is immediately renderable again — `cancelled` is not an
  in-flight state, so the next **Start render** is accepted straight away.

Press Cancel after the render has already finished and you get a `409` with
`outcome: nothing_to_cancel`, which is what a second tab or a click landing a
second too late looks like.

### The FFmpeg graph

```
[0:v] scale=1280:720:force_original_aspect_ratio=increase, crop, setsar, format=rgba  ← background, cover+crop
[2:v] scale=1280:720                                                                  ← readability gradient
      overlay
[3:v] scale=210:76 → overlay=1022:42                                                  ← #5 branding
      drawtext ×8 (textfile=, expansion=none)                                         ← #1 #2 #3 #4 #6 #7×2 #8
[1:a] aresample=48000 [, loudnorm] , asplit=2 → [aout] + [awave]
[awave] showwaves=s=640x150:mode=cline:colors=red:rate=30
      overlay=320:540:shortest=1
      format=yuv420p
```

How this differs from the original shell script:

- **Audio is decoded and re-encoded**, never stream-copied, so any supported input yields a uniform AAC 48 kHz track. The Audacity pre-pass is no longer needed.
- **Text comes from files**, not from the command. Each run is written to its own `.txt` and drawn with `textfile=` plus `expansion=none`, so apostrophes, colons, ampersands, Unicode and Indonesian characters are safe, and a title containing `%{pts}` stays literal.
- **Text is measured and fitted** before rendering (GD + FreeType), so titles shrink to fit and impossible text is rejected up front instead of being silently cropped.
- **Positioning is by baseline** (`y=<baseline>-ascent`), so differently-sized runs share a line.
- **Duration is bounded explicitly** with `-t` plus `overlay=…:shortest=1`. `-shortest` alone does not terminate an encode whose video branch is an infinite `-loop 1` still — it will run forever.
- **Progress is machine-readable** via `-progress pipe:1 -nostats`, throttled before it reaches the database.
- **Nothing is interpolated into a shell.** Everything runs through Symfony Process with an argument array, and the filter graph is assembled only from template config.

---

## Preview parity

The browser preview is not a separate implementation of the layout. `GET /api/v1/content-projects/{uuid}/preview` returns the **resolved layout** — the very structure the renderer draws from — and the preview positions elements from it inside a fixed 1280×720 canvas scaled with a CSS transform. The readability gradient is rebuilt from the same stops that generate `overlay.png`.

The preview cannot drift from the render, because there is only one set of coordinates. It is still an approximation: the browser has its own fonts and text shaping. Close enough to approve a composition before spending minutes rendering.

That same endpoint is the pre-render check — text that cannot be laid out comes back as a `422` the studio shows immediately.

---

## Content Studio routes

| Route | Purpose |
|---|---|
| `/dashboard` | Drafts / Rendering / Ready to upload / Scheduled / Published, plus recent projects |
| `/studio` | The content table: search, filters, sortable columns, pagination |
| `/studio/new` | Create a project: topic, sequence, speaker |
| `/studio/[uuid]` | Media upload, title fields, YouTube metadata, preview, render, playback, publish |
| `/studio/topics` | Topics and playlist links |
| `/studio/topics/[uuid]` | One topic and its videos, in sequence order |
| `/settings/integrations` | YouTube and Google Drive connections, and channel verification |

## API endpoints

All under `/api/v1`, all `auth:sanctum` unless noted, all owner-scoped (a foreign resource returns `404`, never `403`).

```
GET    /topics                              POST   /topics
GET    /topics/{uuid}                       PATCH  /topics/{uuid}
DELETE /topics/{uuid}

GET    /speakers                            POST   /speakers
GET    /speakers/{uuid}                     PATCH  /speakers/{uuid}

GET    /content-projects                    POST   /content-projects
GET    /content-projects/{uuid}             PATCH  /content-projects/{uuid}
DELETE /content-projects/{uuid}

GET    /content-projects/{uuid}/preview        resolved template layout
POST   /content-projects/{uuid}/duplicate      201, a new project from this one's description
POST   /content-projects/{uuid}/audio          ffprobe-validated upload
POST   /content-projects/{uuid}/audio/reuse    copy another project's recording in
GET    /content-projects/audio-sources         recordings still on the server
POST   /content-projects/{uuid}/background     image-validated upload
GET    /content-projects/{uuid}/background     artwork, for the preview

POST   /content-projects/{uuid}/render         202, queues the render
POST   /content-projects/{uuid}/render/cancel  202, stops it; 409 if nothing is running
DELETE /content-projects/{uuid}/drive         trash this project's backup and forget it
GET    /content-projects/stats                 account-wide counts for the dashboard
GET    /content-projects/{uuid}/render-status  status + progress
GET    /content-projects/{uuid}/video          stream the MP4
GET    /content-projects/{uuid}/download       download the MP4
GET    /content-projects/{uuid}/media-links    short-lived signed playback URLs

POST   /content-projects/{uuid}/drive          202, queues the Drive backup
POST   /content-projects/{uuid}/youtube        202, queues the YouTube upload
POST   /content-projects/{uuid}/youtube/playlist  retry playlist membership only

PATCH  /content-projects/{uuid}/youtube/metadata   edit the existing video in place (videos.update)
GET    /content-projects/{uuid}/youtube/replacement       current correction + eligibility
POST   /content-projects/{uuid}/youtube/replacement       202, starts a safe replacement
POST   /content-projects/{uuid}/youtube/replacement/retry  202, resumes where it stopped
POST   /content-projects/{uuid}/youtube/replacement/cancel 202, undoes it while that is possible
GET    /content-projects/{uuid}/youtube/publications      every video this project has had
POST   /content-projects/{uuid}/finalize        end the correction window, free the files

GET    /content-projects/finish-plan            what a bulk re-render would do
POST   /content-projects/finish-all             202, queues renders only — never touches YouTube

GET    /storage                                 local media inventory, measured from disk
GET    /storage/prune-preview                   what a prune would free, and what it would keep
POST   /storage/prune                           free what MediaRetention says is safe

GET    /integrations/google                    status of both connections
POST   /integrations/youtube/redirect          YouTube consent URL
DELETE /integrations/youtube                   disconnect YouTube only
GET    /integrations/youtube/callback          OAuth callback (state-verified, unauthenticated)
POST   /integrations/drive/redirect            Drive consent URL
DELETE /integrations/drive                     disconnect Drive only
GET    /integrations/drive/callback            OAuth callback (state-verified, unauthenticated)

GET    /integrations/youtube/channel           the connected channel
GET    /integrations/youtube/playlists         destination playlists (paginated)
GET    /integrations/youtube/categories        assignable video categories
GET    /integrations/youtube/languages         i18n languages
GET    /integrations/youtube/recent-uploads    the channel's latest uploads
POST   /integrations/youtube/refresh           drop the cached YouTube catalog
GET    /integrations/drive/about               account, quota, backup folder
GET    /integrations/drive/backups             files Keje put in Drive (paginated)
POST   /integrations/drive/refresh             drop the cached Drive catalog

GET    /content-projects/{uuid}/stream         signed video delivery (unauthenticated)
```

The last three are necessarily unauthenticated. The OAuth callback is reached by a Google redirect and is bound to its user by a single-use `state`. The stream route is reached by a `<video>` element, which cannot attach a bearer token; the short-lived signature issued by `/media-links` is its authorization.

---

## The Studio table

`/studio` is a server-driven table. Filtering, searching, sorting and paging all
happen in SQL, which matters for a reason beyond speed: a browser can only sort
the rows it was given, so sorting a downloaded list silently means "sort this
page", and the answer changes with how many rows happened to arrive.

**Default order: Updated, newest first** — and the table says so, above the
headers, rather than leaving it to be inferred from one small arrow.

### Two kinds of state

| | Lives in | Because |
|---|---|---|
| Search, filters, sort, page | the **URL** | a narrowed view should survive a refresh, come back with the back button, and mean the same thing when pasted to somebody else |
| Column order, widths, hidden columns, density | **browser storage** | it is personal to one browser, and nobody wants to send a colleague their column widths |

So `/studio?q=lapar&youtube_status=published&page=2` is a link you can bookmark
or share, and it will show the same rows to whoever opens it — arranged
according to *their* column preferences.

### Sorting

Click a header to sort ascending, again for descending, and a third time to
return to the default. That third state matters: without it there is no way
back to "newest first" once a column has been clicked.

Sortable: working title, topic, TEMA, speaker, audio duration, render status,
Drive status, YouTube status, created, updated. Topic and speaker sort by the
related name, with unattributed projects last in both directions — nobody scans
an A–Z list for the rows missing the thing they sorted by.

### Search and filters

Search covers the working title, the on-screen titles, the topic and speaker
names, and the YouTube video id. It is debounced, and it only ever reads Keje's
own records — typing in the search box never calls Google.

Filters: topic, speaker (including **No speaker**), render, Drive and YouTube
status. Two are worth calling out because they are not plain column matches:

- **Outdated** finds videos whose frames no longer match their project. That is
  a comparison against a render fingerprint, so it is persisted as a column
  rather than computed per row — which also means renaming a speaker or a topic
  marks their rendered projects outdated, because those names are drawn on the
  video.
- **Published** includes a video uploaded as scheduled that YouTube has since
  released. Our pipeline status froze when the upload returned; the filter means
  what is true now.

Active filters appear as chips under the toolbar, each removable on its own.
**Clear filters** and **Reset table layout** are deliberately separate: one
changes which rows you see, the other changes how they are drawn, and a single
button doing both surprises whoever wanted the other.

### Columns

Drag the handle in a header to reorder. Drag a column's right edge to resize.
Hide what you do not need from **Columns**, and switch between comfortable and
compact from **Density**. All of it is remembered per browser and restored on
the next visit; **Reset table layout** puts it back.

The working title and the row's Open action are pinned and cannot be hidden — a
row scrolled away from its own name is a row of statuses belonging to nothing.

### A note on "Updated"

Background YouTube status polling deliberately does **not** touch a project's
`updated_at`. That column means somebody changed the project, and it is what the
table sorts by out of the box; letting a status poll move it made rows climb the
list on their own and migrate between pages under a reader who was doing
nothing.


## Choosing a thumbnail

Once a project has rendered, the publishing card offers frames from the video
itself — a quarter, half and three-quarters of the way in, plus any timestamp
you type. Never the first or last frame: a lecture opens and closes on
near-static artwork, so a thumbnail of the title card is what the video already
looks like in a list.

Extraction is cheap. `-ss` before `-i` makes FFmpeg seek by keyframe instead of
decoding up to the mark, and `-frames:v 1` stops immediately, so three
candidates are three quick seeks rather than three passes over the video.

**No OAuth change and no reconnect.** `thumbnails.set` is covered by the
`youtube.upload` scope every connection already grants.

Sending the thumbnail is a separate action from uploading the video, which is
what makes **Retry thumbnail** safe: it calls `thumbnails.set` and has no path
back to `videos.insert`, so a retry can never publish a second copy. A channel
that is not verified for custom thumbnails gets that explanation rather than a
raw Google error, and the failure is reported on its own:

```
Render                 Succeeded
Drive                  Succeeded
YouTube video          Succeeded
YouTube thumbnail      Failed  ← the video is published and stays published
```

Thumbnails survive pruning. They are a few dozen kilobytes and are still needed
for a retry after the MP4 has gone to Drive.

## Connected Google pages

Two top-level pages browse the connected accounts:

| Route | Shows |
|---|---|
| `/youtube` | channel profile, playlists, recent uploads, granted capabilities |
| `/drive` | account, storage quota, backup folder, the files Keje created |

**Settings → Integrations manages the connection** — connect, reconnect,
disconnect, permissions — and links to those pages rather than embedding the
catalogs. A catalog in Settings buried the controls the page exists for.

Drive stays on `drive.file`. The page shows what Keje created and says so;
widening the scope to browse everything would trade the point of the narrow
grant for a file picker nobody asked for.

`/studio/topics` redirects to `/youtube`. A playlist and a local topic were
always the same grouping described twice, and existing bookmarks keep working.

### Why YouTube images were blank

The Content-Security-Policy allowed images from `'self'`, `data:`, `blob:` and
the API origin only. Thumbnails and channel avatars come from Google's CDN, so
every one of them was blocked before it left the browser — silently, with the
pages simply rendering holes.

Fixed with an explicit host allow-list in `lib/security-headers.ts`:

```
i.ytimg.com  i9.ytimg.com  yt3.ggpht.com  yt3.googleusercontent.com  lh3.googleusercontent.com
```

Not `img-src https:` and not a wildcard — widening the directive to fix a
thumbnail would hand every origin on the internet a place to render pixels in
the page. A server-side image proxy was the alternative and buys nothing here:
these are public CDN links to the user's own channel, so proxying adds
bandwidth, a cache and an SSRF surface in exchange for hiding a request Google
is already the other end of.

## A planned publication, before it is a scheduled one

A project that will be published on a schedule spends most of its life with
nobody holding that schedule but Keje. `youtube_publish_at` is written when an
upload succeeds; until then the intended time lives only in
`youtube_metadata.publish_at`, where the form put it. The Studio list showed
just **Pending** for that whole stretch — the publication date decided, stored,
and nowhere on screen.

Both are reported now, in separate fields, and the interface says which is
which:

```
YouTube
Pending                                 Scheduled
Planned 1 Dec 2026 · 09:00          →   1 Dec 2026 · 09:00
```

A plan is not a promise. It can still be edited, and the upload can still fail,
so it is never drawn as though YouTube were holding a slot it has not been told
about. The API withholds the planned time entirely once a video exists —
metadata keeps its `publish_at` after the upload, so a fallback without that
rule would have every published video advertising a publication that already
happened.

A plan whose time has passed is shown as **Was planned**, because it now blocks
the upload rather than approaching: YouTube accepts a past `publishAt` on some
paths and then silently never publishes, so Keje refuses it up front.

## What YouTube says now

Our upload pipeline status and the video's current state on YouTube are
separate fields, because they answer different questions. A scheduled video
publishes itself and people change privacy from the YouTube app; neither
reaches Keje unless it asks.

```
YouTube status
Scheduled   31 Aug 2026 · 19:00      →   Published   31 Aug 2026 · 19:00
```

`videos.list` costs one quota unit and takes fifty ids, so `search.list` (a
hundred units) is never needed — the ids are known. The studio list answers
from stored state and queues a bounded background refresh for whatever is
oldest; fifty projects never means fifty synchronous calls. A scheduled upload
also dispatches one delayed read just past its publish time, which needs no
scheduler to install — the persistent worker already drains that queue.

Tune with `YOUTUBE_REMOTE_SYNC_TTL_MINUTES` (default 30) and
`YOUTUBE_REMOTE_SYNC_BATCH` (default 10). **Refresh from YouTube** on the
project page forces an immediate check.

The sync is read-only in both directions. It never sets privacy and never
re-uploads: if a public video was made private, that is the truth to report,
not a difference to correct.

### Two publish times, and which one a screen shows

A scheduled video has its publish time recorded twice, and they are not always
the same number:

| Field | Written by | Changes afterwards? |
|---|---|---|
| `scheduled_at` / `youtube.publish_at` | the upload, from what `videos.insert` returned | **No.** Frozen at that moment |
| `youtube.remote.publish_at` | the sync, from what `videos.list` says now | Yes, every time YouTube's answer does |

Move a schedule after the upload — with **Update on YouTube**, or by editing
the video in YouTube Studio and letting the sync pick it up — and the new time
lands in the second field only. The first keeps the time the video was first
uploaded with, forever.

So **what YouTube currently holds wins** wherever a publish time is displayed,
which is the same rule the status badge already follows. Both the Studio table
and the project page ask `youtubeSchedule()`, and it resolves them in this
order:

1. **A remote status that is not `unavailable`** → the remote publish time, and
   `null` is an answer: a published video holds no publish time, and falling
   back here would have the row promise a publication that already happened.
2. **No remote status yet** → our own upload-time record. Nobody has asked
   YouTube, which is most of a freshly uploaded video's life.
3. **`unavailable`** → our own record too. The sync writes that status without
   touching the remote publish time, so whatever sits beside it was last seen
   at some unknown point and may be long gone.
4. **No video at all** → the planned time from the metadata, labelled as a plan
   rather than a promise.

> This was a bug until October 2026: the list payload carried no remote publish
> time at all, so the Studio table could only ever show the time a video was
> first uploaded with. The project page looked correct because the fresh value
> was visible a few rows down under *What YouTube says now* — the schedule line
> above it was reading the frozen column too.

## Studio views, and keeping them

The Studio table has three kinds of state, and they are deliberately separate.

| | Lives in | Why |
|---|---|---|
| search, filters, sort, page | the **URL** | a narrowed view survives a refresh, comes back with Back, and means the same thing pasted to somebody else |
| your default view | **browser storage** | how a plain `/studio` opens *for you* |
| column order, widths, density | **browser storage** | personal arrangement; no use in a shared link |

**An explicit URL always wins.** That is what makes a saved default safe: a shared link shows what the sender saw, and the back button returns to what you left. The saved view applies only when you open `/studio` with no dataset parameters of your own.

Saving is explicit — **View → Save current view as default**. Filtering once to find a project never silently redefines how the page opens. **Restore my default view** brings it back, and **Forget my default view** returns to Keje's own (Updated, newest first).

### Sorting by YouTube

Every other column sorts the obvious way. YouTube cannot: its column holds an
enum, and ordering by the stored string gives *failed, pending, published,
scheduled, uploaded, uploading* — alphabetical order, which answers no question
anybody has.

Ascending means **least far along first**, so the top of the list is the work
still to do:

| | |
|---|---|
| Not planned | no video, no date, nothing decided |
| Planned | a publish time entered; nothing uploaded yet |
| Failed | an upload was attempted and did not land |
| Uploading | in flight |
| Uploaded | on the channel, no publish time set |
| Scheduled | on the channel, waiting for its publish time |
| Published | live |

**Within a rung the date decides**, and it is whichever date the project
actually has: the publish time YouTube confirmed, else the upload time, else
the time it is planned for. That order matters — metadata keeps its
`publish_at` after an upload, so reading the plan first would sort a video
published in June by a plan for next March.

Ordering by the planned time is why `youtube_planned_publish_at` is a column
rather than a lookup into the `youtube_metadata` JSON. Extracting it in the
ORDER BY means comparing `'2026-12-01T09:00:00Z'` against the real DATETIME
columns beside it — a space sorts before a T, so every confirmed timestamp
would sort before every planned one whatever the dates said, and casting the
string back is where MariaDB and SQLite stop agreeing. `ContentProjectObserver`
keeps the column in step; the migration backfills what was already stored. The
list reads the same column it sorts by, so the date on a row and its position
cannot disagree.

### Filtering in two places

The toolbar and the row of filters under the column headers are two surfaces onto **one** query. Changing either updates the URL, the chips and the other surface — there is no second filter state to get out of step.

The **Working title** column filter is narrower than the global search box: it matches that column only, while search also covers the topic, the speaker and the titles drawn on the video.

### One scrollbar, not two

`/studio` fits the window. The title, the count, the sort summary and every control share two short rows, and the table below them is the only thing that scrolls — so the filters stay put while the rows move, and the window itself never scrolls.

That used to be arithmetic: the table was capped at `100vh − nav − 18rem`, a constant somebody had to keep in step with however much chrome the page happened to draw. It drifted, the page scrolled as well as the table, and the toolbar slid off the top exactly when you reached for it. The page now caps itself at the viewport and the table takes whatever is left, which is the same idea with no number to maintain.

Two details do the work, and both are easy to remove by accident:

- **`min-h-0`** on the table and its wrapper. A flex item will not shrink below its own content height without it; measured with it removed, a 25-row page overflows the window by about 400px and pushes the pagination off the bottom.
- **`h-14` on the header element itself**, not on the row inside it, so its bottom border falls within the 3.5rem that `--app-nav-height` claims. With the height on the inner row the bar measured 57px against a variable saying 56, which left one stubborn pixel of page scroll at every window size.

---

## Storage

`/storage` reports what Keje is keeping on the server and offers the safe ways to reduce it.

The numbers come from the **filesystem**, not from database columns. The two drift exactly when it matters — after a failed prune, or a restore that brought files back without their rows — and the disk is the side that fills up.

**It is not a file browser, and cannot become one.** No endpoint accepts a path: the browser sends an intent (show the inventory, preview a prune, prune what is eligible) and the server decides which files that means. Reads are confined to the managed media root, and no absolute server path appears in a response.

### Why files are or are not freed

Every project says whether its media can go, and if not, why:

- *Drive has not confirmed it holds the rendered video* — nothing is ever deleted without a backup.
- *Correction window has N days remaining* — see the correction window above.
- *A YouTube replacement is in progress* — that workflow is uploading this render.
- *The current render is outdated* — the sources are being kept to re-render from.

Those reasons come from the same code that does the deleting, so the page cannot promise space it then declines to free.

**Unreferenced media** — folders no current project claims — is reported and never removed automatically. An unreferenced folder is as likely to mean a missing database row as a stray file, and deleting media to tidy a listing is the wrong way round.

---

## Bulk re-render (API only)

`GET /content-projects/finish-plan` and `POST /content-projects/finish-all` re-render every project in a filtered view whose video was made from inputs the project no longer has. Scope is the filtered dataset, not one page of it, and the plan endpoint reports what would happen before anything is queued.

**It queues renders and nothing else** — videos already on YouTube are never replaced, deleted or re-uploaded, and Drive backups are untouched.

There is **no button for this in the Studio**. It had one and it was removed: it went unused, and a bulk action nobody presses is still a row of chrome above the table on every visit. The endpoints and their tests stayed, so restoring the control is a UI change rather than a rewrite.


## Correcting a video that is already on YouTube

Two mistakes, two different repairs, and confusing them is expensive.

**YouTube cannot replace the video file behind an existing video ID.** There is no API for it and no button for it in YouTube Studio. Everything below follows from that one limitation.

### Metadata-only mistakes

Title, description, tags, category, language, privacy, schedule, thumbnail, playlist. YouTube edits every one of these in place.

> Studio → project → edit the YouTube fields → **Update existing YouTube video**

The video keeps its ID, its URL, its view count, its likes and every comment. Nothing is re-uploaded — the endpoint behind that button can reach `videos.update` and has no path to `videos.insert` at all.

One subtlety worth knowing about, because getting it wrong is destructive in a quiet way: `videos.update` does not patch. Every part named in the request replaces what is on the video, so a snippet carrying only a description would blank the title and the category. Keje reads the video first and sends a complete resource built from the current remote values with your changes layered over them.

### Rendered-content mistakes

Wrong speaker, wrong TEMA number, wrong topic, wrong on-screen title or subtitle, wrong part number, wrong background, wrong audio, wrong cuts — anything encoded into the MP4.

> Studio → project → correct it → **render again** → **Replace YouTube video**

The Studio says *"The current render differs from the video on YouTube"* when this applies. It knows because each publication records the render fingerprint it came from; a timestamp could not answer this, since re-saving a project moves `updated_at` without changing a single frame.

**The replacement gets a new YouTube URL.** Views, likes, comments and shares on the old video do not transfer. That is YouTube's constraint, not a choice Keje makes, and it is why replacement is a confirmed action rather than a button.

### Why Keje does not delete first

The obvious implementation is delete the old video, then upload the corrected one. It has a failure mode that destroys a lecture: if the upload then fails, there is nothing left and nothing brings the old video back.

So the order is inverted:

```
upload the correction, privately
        ↓   the old video is still up, still public, untouched
confirm it exists on YouTube
        ↓
delete the old video  (or set it private)
        ↓   only now does the new one become authoritative
apply playlist, thumbnail, final visibility
```

The replacement stays **private** until the old video is disposed of, so two visible copies of the same lecture never coexist.

Every arrow is a point where a worker can die, and every one of them is safe:

| If this fails | What you have |
|---|---|
| the upload | Your published video, untouched. Nothing was deleted. Retry. |
| deleting the old video | The correction, uploaded and private. Your published video is still live and unchanged. Retry the deletion only. |
| the final settings | The corrected video is live and authoritative but still private. Retry the finalisation only. |

### Retries never re-upload

A retry resumes from what actually happened — does a new video id exist, has the old one been disposed of — rather than from a step counter. Re-running the upload is the one unrecoverable mistake available here, because it publishes a second real copy to a real channel, so the code path is incapable of it once a video id has been stored.

Only one replacement can run per project, enforced by a unique column in the database rather than by a check in the application, so two servers cannot both start one. A **failed** replacement keeps that lock: it still owns a private video on the channel, and a second attempt on top of it would leave a third copy.

### Cancelling

Before the old video has been disposed of, cancelling deletes the temporary private copy and puts everything back. After it, there is nothing to go back to — the old video is gone — so the replacement can only be finished, not undone. The UI says which of the two you are in.

### Keeping the old video

The confirmation offers **Keep old video, set to private** as an alternative to deleting it. The comments and view count survive, invisible, and can be restored by hand from YouTube Studio. Useful when an old public video has discussion worth preserving.

### Publication history

Replacing changes the public URL, so every video a project has had stays on the record with what happened to it — replaced, deleted, or kept private. A link someone shared last week is the reason: the old ID is the only trace that it ever existed.

### Permissions

Editing and deleting videos need `youtube.force-ssl`, which uploading (`youtube.upload`) does not cover. A connection made before Keje requested that scope can publish perfectly well and cannot correct; the Studio says so and offers a reconnect rather than failing at the API. Drive permissions are untouched by any of this, and the two OAuth flows stay separate.

## Editing a project after it exists

A Content Project stays editable for its whole life. The project page carries a
**Project properties** card — working title, topic, TEMA, speaker — using the
same selectors as New Content. Nothing is locked in at creation, so a project
created without a speaker (the easy mistake, since the field is optional) can be
given one afterwards rather than recreated.

### Renders go stale rather than silently lying

Editing creates a correctness problem: a finished MP4 was produced from inputs
that may since have changed. `RenderInputFingerprint` hashes everything that
reaches a frame — the drawn text, template, render settings, source media
identity and the cut list — and the render job records the hash it encoded
from. When the two differ the studio says **Outdated** rather than *Rendered*:

```
Render
Rendered ✓

This render is out of date
The project changed after it was made, so the video below no longer matches.
```

Deliberately excluded: the **working title** (a label for humans, never drawn)
and **publishing metadata** (YouTube's business, not FFmpeg's). Renaming a
project must not throw away a two-hour encode.

Nothing is deleted. A Drive backup or an uploaded YouTube video represents an
earlier revision and stays traceable; only the local output is marked as no
longer current.

## Removing sections of a recording

The **Audio editing** card on the project page removes unwanted spans before
rendering. `Cut 18 → 23` removes those five seconds — the result is `0–18`
followed by `23–end`. It is not a trim down to that range.

```
Original          01:27:12
Removed           00:00:06.50
Rendered length   01:27:05.50
```

**The uploaded MP3 is never rewritten.** The cut list is stored separately and
applied at encode time with `atrim` / `asetpts` / `concat`, so a mis-typed
timestamp costs a re-render rather than the lecture. The cuts run before the
loudness and waveform chain, so the drawn waveform matches what is heard, and
both `-t` and the progress fraction follow the edited duration — a job measured
against the original recording would report 92% and stop.

Overlapping ranges are refused rather than merged: silently widening a cut
removes audio nobody chose to remove. Touching ranges are merged, ranges are
sorted, and removing the whole recording is refused.

The request carries only validated numbers. `AudioEditService` builds the filter
graph; no filter, expression or option ever comes from a client.

Playback uses a short-lived signed link from `/media-links`, the same model as
the rendered video — an `<audio>` element cannot attach a bearer token, and the
recording stays on the private disk.

## After a render

Before starting a render, choose what happens when it succeeds:

```
After render
[x] Back up to Google Drive
[x] Upload to YouTube
```

The choices are **snapshotted onto the render attempt**, not the project: the
job may sit on the queue, and editing the project afterwards must not change
what happens when it finishes. A destination that is not connected is dropped
when the render is queued rather than discovered by a worker twenty minutes
later.

Both run as independent jobs. A Drive or YouTube failure never turns a good
render into a failed one, and a project that already holds a `youtube_video_id`
is never uploaded again however often it is re-rendered.

Pruning is unaffected and safe in either completion order: Drive first keeps the
MP4 because YouTube still wants it; YouTube first prunes nothing because there
is no backup to fall back on.

## Topics and YouTube playlists

A `ContentTopic` is the lecture series. It exists so you type "Riyadhush Shalihin" once, and it carries an optional `youtube_playlist_id`:

```
Keje Topic                YouTube Playlist
Riyadhush Shalihin   →    PLxxxxxxxxxxxx
```

**YouTube playlists are the canonical topic.** A local topic and a playlist
were always the same grouping described twice, maintained separately and mapped
by hand. Choosing a playlist as a project's topic now resolves (or creates) its
local shadow on the server, so there is one choice rather than two.

The `ContentTopic` table stays, and is not redundant: it carries what YouTube
has no concept of — the name drawn on the Kajian Tematik frame, the TEMA
sequence, and the link to every historical project. Dropping it would break
rendering and orphan finished work.

Identity is the **playlist id**, never the name. Two playlists that happen to
share a title are not the same topic, and merging them on a string match would
silently reassign someone's projects. One exception, and only one: an unmapped
legacy topic whose name matches exactly is adopted rather than duplicated
beside it, which keeps its history and its projects.

Legacy topics with no playlist stay selectable under **Not linked to YouTube**,
so a historical project can still be re-attached to its own topic and mapped to
a playlist when convenient. Nothing is deleted.

`/studio/topics` redirects to `/youtube`; the route was in the main navigation
until this sprint, so bookmarks keep working. Creating playlists from Keje is
still deliberately not implemented — you pick from the ones the channel has.

Two levels decide where a video lands, project first:

```
project.youtube_metadata.playlist_id     override, this video only
    └── falls back to ──▶ topic.youtube_playlist_id     the series default
```

Setting an override on one project never rewrites the topic. Going the other way is opt-in: the New Content form offers a checkbox to also save the chosen playlist as the topic's default.

When a video uploads successfully Keje adds it to the resolved playlist. **A playlist failure never fails the upload** — the video already exists on YouTube, and retrying an upload would publish a second copy. Instead the failure is recorded on the project, shown on its page, and retried with `POST /content-projects/{uuid}/youtube/playlist`, which only ever calls `playlistItems.insert`. Adding a video that is already in the playlist counts as success.

The channel's own uploads playlist (the `UU…` id YouTube maintains automatically) is filtered out of every chooser: `playlistItems.insert` against it always fails, so offering it would guarantee the error.

---

## Backing up to several Drive accounts

A free Google account holds **15 GB, shared with Gmail and Photos**. A rendered
lecture is a few hundred megabytes. So the ceiling on how much of a course Keje
can keep was never a Keje limit — it was one account's quota, and when that
filled up there was nothing to do about it.

Drive is a **pool of accounts** now. **Drive → Backup storage** shows every
connected account with its own quota bar, the pooled total, and how much is
still waiting to be backed up.

### Adding an account

**Settings → Integrations → Add another account**, and pick a *different*
Google account on the consent screen. (With no Drive account connected yet
that button reads **Connect Google Drive** — same consent screen either way.) The **Drive** page carries these steps
next to the button, so there is nothing to remember at the moment of doing it.

One step is worth repeating here because nothing on Keje's side hints at it:
**Google only shows a chooser when more than one account is signed in.** With
one, it consents as that account without asking — so pressing through connects
the account you were trying to move on from. Press *Use another account* and
sign in with the one you want.

Connecting the same account twice does not create a second entry. Keje asks
Google who just consented before storing anything, and a repeat lands on the
existing row as a refresh — two rows for one account would report the same
quota twice and double the pool's apparent free space, which is exactly the
number you are about to trust.

> **While the consent screen is in Testing**, every account you add must also
> be on that screen's test-user list, and each one gets its own seven-day
> refresh-token clock.
>
> An address that is not on the list does not fail quietly, and it does not
> fail in a way that points at the cause: Google answers **access blocked** on
> its own screen, which reads like a Keje fault. Add the address in the Google
> Cloud console, in the project holding the OAuth clients, under **Google Auth
> Platform → Audience → Test users → Add users** — then press the button in
> Keje again. The list belongs to the project rather than to either client, so
> one entry covers Drive and YouTube both, and Testing allows up to 100 of
> them. The **Drive** page carries these steps next to the button as well.
>
> See [Knowing before it breaks](#knowing-before-it-breaks).

**Disconnecting** is per account, from the Drive page, because that is the only
place a particular one can be named. Once more than one is connected,
`DELETE /integrations/drive` answers `409 multiple_accounts` rather than
dropping whichever came first in the fill order: destroying an unnamed grant
and leaving Drive still connected through the rest is a request that looks like
it did nothing while having done something.

### How an account is chosen

Accounts fill **in order**, lowest *fill order* first. Keje re-reads every
quota from Google immediately before an upload, then picks the first account
that can take the file with the reserve intact. **Fill earlier** / **Fill
later** on each card changes that order.

Filling in a fixed order rather than spreading across accounts is deliberate: a
course ends up contiguous in one Drive instead of scattered across three, which
matters when you go looking for it by hand.

`GOOGLE_DRIVE_RESERVE_BYTES` (default 1 GiB) is headroom Keje never spends. It
is a guest in an account that also holds somebody's mail — a Drive filled to
the last byte stops Gmail receiving, and the thing that did the filling would
rightly get the blame.

When no account can take a file, the backup fails with the shortfall named and
**is not retried**. Every other backup failure is worth a retry; this one never
is, because three more attempts will re-measure every account and fail
identically. Add an account, or free space in one already connected, and press
**Retry backup**.

### Three things these numbers are not

Worth stating plainly, because two of them look like arithmetic bugs and the
third looks like a missing feature:

1. **The quota is not Keje's.** It covers the whole Google account — Drive,
   Gmail and Photos. Free space can shrink with no involvement from Keje at
   all, so every figure is a snapshot, never a reservation.

2. **The file list and the usage figure answer different questions.** Usage is
   the whole account; the file list is only Keje's own backups, because the
   grant is `drive.file` and Keje cannot see anything else. They will not add
   up, and the page labels both rather than letting you conclude the maths is
   broken.

3. **The pool is not one drive.** 12 GB free across three accounts will not
   take an 11 GB file. That is why **Largest single file** is shown beside the
   total — it is the roomiest *one* account, and it is what an upload is
   actually measured against. A total alone would promise something that fails
   at upload time.

And one thing it cannot do: **a backup cannot be moved between accounts.** Each
Google account owns what it stores, so moving means downloading and
re-uploading. Spillover is decided once, when the backup is made.

### Managing backups

| Action | Where | What happens |
|---|---|---|
| Rename | Drive → account → **Show backups** → **Rename** | Renames the Drive file, and the project's stored name with it |
| Remove one file | Drive → account → **Show backups** → **Remove** | Moves it to the Drive trash |
| Remove a project's backup | Project → Backup and publish → **Remove backup** | Trashes the file **and** clears the project's Drive columns |
| Disconnect an account | Drive → account → **Disconnect** | Leaves every other account, and every file, alone |

**Removal is a trash, not a delete.** Google keeps a trashed file recoverable
for 30 days from Drive's own interface. That is the right default here because
the local render is pruned once a backup succeeds — so for a finished project
the Drive copy is often the only copy. Emptying the trash is the account
owner's decision, never Keje's. Space is not reclaimed until they do.

Prefer **Remove backup** on the project over removing the file from the list.
Both trash the file; only the project-scoped one also clears `drive_status`,
`drive_file_id`, the name and the link, so the project honestly reads as not
backed up and can be backed up again. Trashing through the file list alone
leaves the project claiming a copy that is in the bin.

Every mutation is authorised twice over: the token used is always one of your
own stored grants, and the file must sit inside Keje's backup folder in that
account. `drive.file` already limits a token to files Keje created; the folder
check stops the backups endpoints becoming a general handle on everything Keje
has ever created there.

### Disconnecting an account that holds backups

Allowed, and reported. Projects backed up to it keep their `drive_file_id` and
lose the account link, so the studio can say the backup exists somewhere Keje
can no longer reach rather than claiming it never happened. The message names
how many. Reconnect that account to manage them again, or delete the files from
Google Drive directly.

### YouTube is still one account

Deliberately. Publishing a lecture to the wrong channel cannot be undone, so
the database enforces exactly one YouTube connection per user — connecting
YouTube again replaces the existing grant rather than adding beside it.

That guarantee survived relaxing the Drive constraint only because of an
implementation detail worth knowing if you touch the schema: the unique key is
`(user_id, service, account_key)`, and `account_key` is `NOT NULL` with a
defined value for every row — `''` for YouTube, the email for Drive, the row's
uuid for a Drive account Google has not named yet. Keying on
`google_account_email` instead would have been enough for Drive and would have
silently removed the YouTube guarantee, because MySQL permits duplicate `NULL`s
in a unique index.

### Keeping the figures current

`drive:storage` re-reads every account's quota and runs every six hours from
the scheduler — so it needs the same cron entry as the health check, per
[The scheduler](#the-scheduler).

```bash
php artisan drive:storage            # every account, every user
php artisan drive:storage --user=1   # one account holder
```

The upload path measures for itself before choosing, so this is not what makes
a backup land somewhere it fits. What it buys is a Drive page that is true when
you open it, and a "nearly full" warning that arrives before an upload rather
than during one. **Re-read from Google** on the Drive page does the same thing
on demand.

## Connected Google data

Once a connection exists, Keje reads what those APIs can tell it and uses it instead of asking you to type ids.

| Where | What it shows |
|---|---|
| Settings → Integrations, YouTube | Granted capabilities, channel avatar/name/handle, subscriber, video and view counts, playlists, recent uploads |
| Settings → Integrations, Drive | Google account, storage used vs. limit, the Keje backup folder |
| Drive | Every connected account with its quota, the pooled total, and the backups in each — see [Backing up to several Drive accounts](#backing-up-to-several-drive-accounts) |
| New Content | The destination channel, a playlist chooser, a category chooser, a language chooser |
| Project detail | The resolved destination — playlist, category and privacy by name — before the upload button |
| Topics | A playlist chooser instead of a raw `PLxxxx` field |

Three rules hold everywhere:

- **Nothing reaches the browser but data.** Every read is `Browser → Laravel → Google`. Access and refresh tokens stay on the API host and are never serialized into a response.
- **A stored id is never discarded because Google could not be reached.** If the catalog fails to load, is disconnected, or no longer lists a playlist, the id is shown as-is and stays selected — saving the form cannot quietly erase a destination.
- **Quota is spent carefully.** `search.list` costs 100 units of a 10,000/day default and is never used. `channels.list`, `playlists.list`, `playlistItems.list` and `videoCategories.list` cost 1 unit each and are authoritative for what they return.

Responses are cached server-side per user and service, so opening the page repeatedly does not re-bill the quota:

| Cached | For |
|---|---|
| Channel profile, Drive account, backup folder | 30 min |
| Playlists, recent uploads, recent backups | 10 min |
| Video categories, languages | 24 h |

**Refresh from YouTube** / **Refresh from Drive** on the integrations page drops that cache and re-reads. Neither ever re-runs OAuth consent.

Categories and languages are localized by `YOUTUBE_DEFAULT_REGION_CODE` (default `ID`) and `YOUTUBE_METADATA_LANGUAGE` (default `id`). Only categories Google marks `assignable` are offered — the rest exist but are rejected at upload time.

## Speakers

A `Speaker` is reusable across projects. The stored name keeps its natural casing — `Syafiq Riza Basalamah`. Uppercasing to `SYAFIQ RIZA BASALAMAH` is a Kajian Tematik rendering decision and never rewrites the record. An optional `display_name` overrides what is drawn without changing the canonical name.

## Visual title vs YouTube title

These are separate fields and are never conflated:

```
On screen   KEUTAMAAN LAPAR, HIDUP
            SEDERHANA DAN MERASA CUKUP
            SERTA MENGEKANG HAWA NAFSU

YouTube     Keutamaan Lapar, Hidup Sederhana … | Riyadhush Shalihin #11 | Part 3
```

The studio can prefill the YouTube title from the visual fields, but it stays independently editable.

---

## Google setup

Google Drive and YouTube use **server-side OAuth**. The client secrets and the refresh tokens live on the Laravel host and are never sent to the browser, never stored in `localStorage`, and never exposed through the API.

**Keje uses two separate OAuth clients — Keje YouTube and Keje Drive — and authorizes them independently.** Google refuses any consent request that mixes the YouTube scopes with `drive.file`:

```
Error 400: invalid_request
This request contains scopes that cannot be requested together:
[youtube.readonly, youtube.upload, drive.file]
```

So there is no single "Connect Google" action. Each product is connected on its own, and Keje asks each for only the permissions that feature needs. Connecting one does not connect the other, and disconnecting one leaves the other working.

1. Configure the **Google Auth Platform** branding and audience for your project: **External**, with every Google account you intend to connect listed under **Audience → Test users**. Until the screen is published, an address missing from that list is refused at Google's own consent screen with *access blocked*.
2. Enable the **YouTube Data API v3**.
3. Enable the **Google Drive API**.
4. Create an OAuth client of type **Web application** named e.g. *Keje YouTube*.
5. Register its redirect URI — it points at the **API**, not the frontend:
   `https://api.yourapp.com/api/v1/integrations/youtube/callback`
6. Create a second OAuth client of type **Web application** named e.g. *Keje Drive*.
7. Register its redirect URI:
   `https://api.yourapp.com/api/v1/integrations/drive/callback`
8. Set both credential sets in `apps/api/.env`:
   - `GOOGLE_YOUTUBE_CLIENT_ID`, `GOOGLE_YOUTUBE_CLIENT_SECRET`, `GOOGLE_YOUTUBE_REDIRECT_URI`
   - `GOOGLE_DRIVE_CLIENT_ID`, `GOOGLE_DRIVE_CLIENT_SECRET`, `GOOGLE_DRIVE_REDIRECT_URI`

   Each redirect URI must match the one registered on **its own** client, exactly.
9. Open **Settings → Integrations** in Keje and click **Connect YouTube**.
10. Verify the channel shown matches `YOUTUBE_EXPECTED_CHANNEL_ID`. A mismatch blocks YouTube uploads — but not Drive backup.
11. Click **Connect Google Drive**.

Do **not** download the credentials JSON into the repository. Only the environment variables are needed.

Scopes requested, deliberately minimal and never combined:

| OAuth client | Scope | Why |
|---|---|---|
| Keje YouTube | `youtube.upload` | Upload only |
| Keje YouTube | `youtube.readonly` | Read back the channel, its playlists and its categories |
| Keje YouTube | `youtube.force-ssl` | Add an uploaded video to a playlist |
| Keje Drive | `drive.file` | Only files Keje created — not your whole Drive |

`drive.file` is deliberately **not** widened to `drive`, `drive.readonly` or `drive.metadata.readonly`. Keje has no reason to browse the rest of your Drive, so it cannot: what the integrations page lists is only ever what Keje itself uploaded.

Neither flow enables `include_granted_scopes`. Incremental authorization lets Google fold scopes already granted to the project back into a request, which would silently recreate the forbidden combination. Both flows do keep `access_type=offline` and `prompt=consent`, because the queue workers need refresh tokens.

> **Upgrading from the single combined connection.** Existing connections are removed by the `split_google_connections_per_service` migration: their grant covered both products, which the two new OAuth clients do not hold. Reconnect YouTube and Drive separately after deploying. The integrations page says so too.

> **Adding playlist permission to an existing connection.** `youtube.force-ssl` was added after the split. A connection made before it keeps uploading and keeps reading the channel — only *adding a video to a playlist* needs the new scope. The integrations page detects this from the scopes Google actually granted and shows **Reconnect to enable playlist assignment**; nothing else about the connection changes, and Drive is untouched. Uploads that ran without it record a playlist error the project page can retry once you reconnect.

> **YouTube API development limitation.** Google restricts uploads from unverified YouTube Data API projects to **private** visibility until an API compliance audit is completed. During development, expect uploaded videos to remain private regardless of the privacy you select. This is Google policy, not a Keje bug, and must not be worked around.

### Knowing before it breaks

Keje used to learn that a Google connection had died the same way you did: an
upload failed. By then a render had been spent, a pipeline column said
`failed`, and the only advice on offer was "reconnect" — which is the right
fix for exactly one of the things that go wrong.

Three pieces replace that.

**An hourly probe.** `php artisan google:health` exchanges each stored refresh
token and makes one cheap call per service — a YouTube `channels.list` (one
unit of a daily ten thousand) and a Drive `about.get` (free). The exchange
proves the grant is alive; the call proves it can actually reach the API,
which is a different question. A Cloud project with the Drive API left
disabled hands out perfectly valid tokens that fail on first use. It is
scheduled in `routes/console.php`, so production needs cron running
`schedule:run` — see [Queue worker](#queue-worker) for where that lives.

**A verdict you can act on.** Each result is classified rather than reported.
`invalid_grant` means the token is dead and reconnecting fixes it;
`invalid_client` means the client id and secret do not match, the token was
never examined, and reconnecting will not help at all; a disabled API needs
the Cloud console and nothing else. Each carries its own guidance, shown on
the card and in the alert. None of it is Google's own wording — a failed token
exchange describes a request carrying the client secret and the refresh token,
and Google's error bodies have been known to quote request parameters back.

**A refusal at the button.** Pressing Upload or Back up now probes first and
refuses with the same message and guidance, so a dead connection costs a
second instead of a render.

> **"Nearly expired" is knowable in exactly one case.** Google publishes *no*
> expiry for a published app's refresh token — it lives until it is revoked or
> goes six months unused, so there is nothing to count down and any countdown
> shown would be invented. The one exception is a consent screen still in
> **Testing**, whose refresh tokens Google expires **seven days** after they
> are granted. Set `GOOGLE_CONSENT_SCREEN_TESTING=true` for that case and Keje
> shows a real countdown and warns `GOOGLE_HEALTH_WARN_WITHIN_HOURS` ahead.
> Leave it `false` once the screen is published: a weekly warning about an
> expiry that never arrives is worse than no warning. For everything else the
> hourly probe *is* the early warning.

**Where it shows up.** A banner appears on every authenticated page when
something needs attention, and only then — a healthy connection, one nobody
set up, and a network blip all render nothing. `unreachable` is deliberately
quiet: the server could not get to Google, so nothing was learned about the
credentials either way, and a banner for every blip is how somebody learns to
stop reading the banner. **Settings → Integrations** carries the full verdict,
how long it has been failing, the numbered guidance, and a **Check now**
button for the minute after you fix something and do not want to wait an hour
to be believed.

**Alerts.** The same run emails when a status *becomes* a problem, when it
gets worse (`expiring_soon` → `renew_required` is worth saying twice), and
then at most once per `GOOGLE_HEALTH_ALERT_REPEAT_HOURS` while it stays
broken. `unreachable` never alerts. The command exits non-zero when anything
needs attention, so cron's own mail-on-failure works as a second channel if no
mailer is configured.

```bash
php artisan google:health                  # probe everything, alert on what is new
php artisan google:health --user=1         # one account
php artisan google:health --quiet-alerts   # record the verdicts, send nothing
```

### Scheduling

Choose a publish time and Keje uploads the video as `private` with `publishAt` set. **YouTube performs the publication itself** — there is no cron job flipping videos public. Times are entered in your local timezone and converted to RFC 3339 UTC on the way out.

---

## Production deployment (VPS)

The API host must have FFmpeg, fonts, a real queue driver and a worker.

```bash
# Dependencies
sudo apt-get install -y ffmpeg fonts-dejavu-core
ffmpeg -version
ffprobe -version
```

After every pull:

```bash
cd apps/api
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan media:diagnose      # verifies the whole media environment
sudo supervisorctl restart keje-worker:*
```

`php artisan media:diagnose` checks the CLI identity and its group membership, the FFmpeg and FFprobe binaries and versions, both font files, the template definitions and their assets, ownership, mode, traversability and setgid on every shared directory, free disk space, PHP's upload limits, the queue driver and its backlog, and the Google configuration. Run it **as the deploy user** — as `root` every permission check passes and proves nothing, which it will tell you. It exits non-zero when something critical is missing, so it can gate a deploy.

For a render that is already stuck rather than an environment that is misconfigured, two commands answer it:

```bash
php artisan render:status                    # queue depth + a verdict per recent attempt
php artisan render:preflight <project-uuid>  # every prerequisite for one project
```

`render:preflight` walks the same checks the render job does — title, both source files (existence, readability and what ffprobe makes of them), the template layout, the FFmpeg binaries, storage writability and the queue — and prints absolute paths, so a file the database expects and the disk does not have can be chased directly. Both are read-only.

```
✔ FFmpeg                       ffmpeg version 6.1.1
✔ FFprobe                      ffprobe version 6.1.1
✔ Font (sans)                  /usr/share/fonts/truetype/dejavu/DejaVuSans.ttf
✔ Font (sans_bold)             /usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf
✔ Templates                    kajian-tematik
✔ Private storage              …/storage/app/private/content
✔ Disk space                   21.6 GB free
✔ Queue                        database
```

### Queue worker

**The worker is a service that stays running, not a command you run to make a
render happen.** Nothing in Laravel starts it. If no worker is listening the
render is accepted, queued, and then waits — no error, no progress. Typing
`php artisan queue:work` by hand works only until the SSH session closes, and
never survives a reboot; that is a symptom of a missing service, not a workflow.

So: yes, keep it always on, supervised by the host so it restarts on crash and
comes back at boot. Two ready-to-install configs are committed — use **one**,
not both, or two workers will compete for the same jobs:

| | File | Prefer when |
|---|---|---|
| systemd | [`deploy/systemd/keje-worker.service`](deploy/systemd/keje-worker.service) | default — no extra package on a modern Ubuntu VPS |
| Supervisor | [`deploy/supervisor/keje-worker.conf`](deploy/supervisor/keje-worker.conf) | Supervisor already manages other processes here |

```bash
# Edit the paths inside the file first, then:
sudo cp deploy/systemd/keje-worker.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now keje-worker     # `enable` is what survives a reboot
```

Verify it is actually running, as the right user:

```bash
systemctl status keje-worker
journalctl -u keje-worker -f                # live worker output
ps -eo user,group,pid,cmd | grep '[q]ueue:work'
php artisan render:status                   # queue depth, from the app's side
```

Rendering **must not** use the `sync` driver — that would run FFmpeg inside a
web request. `media:diagnose` fails if you try.

### Weekly dependency refresh

`.github/workflows/dependency-refresh.yml` runs every Monday at 03:00 UTC and
opens one pull request that refreshes both lockfiles inside the ranges
`apps/api/composer.json`, `package.json` and `apps/web/package.json` already
declare. `workflow_dispatch` runs it on demand.

It exists because advisories publish continuously, so an untouched lockfile
goes red on its own and every unrelated pull request inherits the failure.
Four in a row did before this was added, and the last had two months of
accumulation behind it: 53 composer advisories, a critical npm one, and a Pint
that had drifted far enough to call 47 untouched files unformatted. Weekly
keeps each of those to a line or two.

Three things it does deliberately:

- **It never edits a manifest.** Widening a declared range adopts a major
  version on somebody's behalf, so the workflow fails and says so rather than
  doing it unasked. Majors stay a decision a person makes.
- **It runs `pint` before opening the pull request**, because a newer Pint
  applies rules the old one did not and would otherwise make the refresh red
  on formatting alone.
- **It runs the gates itself** and writes the results into the pull request
  body. A pull request opened with `GITHUB_TOKEN` does not trigger other
  workflows, so CI would never run on that branch. The MariaDB migration job
  is not among them — a lockfile refresh changes no migrations.

One reused branch, `chore/dependency-refresh`, force-pushed each week, so there
is at most one refresh pull request open at a time rather than a growing pile.
A week where nothing moved opens nothing.

> **One-time setup.** Opening the pull request needs **Settings → Actions →
> General → Workflow permissions → "Allow GitHub Actions to create and approve
> pull requests"**. Without it the final step fails with a 403 and everything
> before it — the refresh and the gates — still runs, so the first red run with
> a 403 means this box, not a broken workflow.

### The scheduler

Separate from the worker, and needed for a different reason: the hourly Google
connection check runs on Laravel's scheduler, not on the queue. Without it the
connections are never probed, the banner never appears, and the first sign of
a dead token is a refused upload again — which works, but is the thing the
check exists to get ahead of.

One cron entry, the standard Laravel one:

```bash
sudo crontab -u www-data -e
```

```
* * * * * cd /var/www/keje/apps/api && php artisan schedule:run >> /dev/null 2>&1
```

It runs every minute and Laravel decides what is actually due, so there is
nothing to add here when another scheduled task appears. Verify with:

```bash
php artisan schedule:list      # what is registered, and when it next runs
php artisan google:health      # run the check by hand, right now
```

`google:health` exits non-zero when something needs attention, so cron's own
mail-on-failure is a second alert channel for anybody who has not set
`GOOGLE_HEALTH_ALERT_EMAIL`.

Three settings in those files are load-bearing, and all three fail silently:

- **`--queue=media,default`.** Renders are dispatched with `onQueue('media')`. A
  plain `queue:work` listens to `default` only and will sit idle forever next to
  a full media queue.
- **`User=www-data` / `umask=0002`.** These decide who owns every rendered MP4
  and whether the directories stay group-writable. A worker run as another user
  creates a second ownership class inside `storage/app/private` — see
  [Permissions](#permissions).
- **`TimeoutStopSec` / `stopwaitsecs` above `MEDIA_RENDER_TIMEOUT`.** On stop the
  worker finishes the job it is in; a shorter timeout `SIGKILL`s a render that
  may have been encoding for an hour.

One worker is right for a single-operator setup: renders are CPU-bound and
running two in parallel makes both slower.

`--max-jobs=50` makes the worker exit on purpose after fifty jobs, and the
supervisor immediately starts a replacement — PHP is not built to run for weeks.
`php artisan queue:restart` during a deploy uses the same mechanism: the running
worker finishes its job and exits, and the supervisor brings up a new one on the
new code. Both are why `Restart=always` is right and `on-failure` is not.

> **Not recommended, but honest about the alternative.** A cron entry
> (`* * * * * cd /var/www/keje/apps/api && php artisan queue:work --queue=media,default --stop-when-empty`)
> also drains the queue without a supervisor. It adds up to a minute of latency
> before a render starts, gives you no `journalctl` to read, and needs a lock to
> stop overlapping runs from double-processing. Use it only if you cannot run a
> service.

`user=www-data` is not optional bookkeeping — it decides who owns every rendered
MP4. A worker started by hand as another user (`php artisan queue:work` over
SSH as `deploy`, say) creates a second ownership class inside the same tree, and
those files are then unreachable from the web request that wants to serve them.
Confirm who is actually running it:

```bash
ps -eo user,group,pid,cmd | grep '[q]ueue:work'
sudo supervisorctl status keje-worker:*
```

### Upload limits

A lecture recording is large. All three must be at least `MEDIA_MAX_AUDIO_MB`:

```ini
; php.ini
upload_max_filesize = 512M
post_max_size = 512M
max_execution_time = 300
memory_limit = 256M
```

```nginx
# nginx server block
client_max_body_size 512M;
client_body_timeout 300s;
```

Keje does not modify OS configuration — set these yourself.

### Permissions

Three OS identities touch the same directories, and they are not the same user:

| Identity | Is | Does |
|---|---|---|
| PHP-FPM | `www-data` | writes uploaded audio and artwork |
| Queue worker (Supervisor) | `www-data` | runs FFmpeg, writes the rendered MP4 |
| Deploy / SSH | `deploy`, **in group `www-data`** | migrations, `config:cache`, `media:diagnose`, `render:preflight` |

They meet through the shared group `www-data`. Set `MEDIA_RUNTIME_GROUP` if
yours is named differently — it is only ever compared against, never applied:
**Keje never calls `chmod` or `chown` itself.**

#### The access each one needs

|  | `deploy` | PHP-FPM (`www-data`) | worker (`www-data`) |
|---|---|---|---|
| `storage/app/private` | R/X | R/W/X | R/W/X |
| source audio, background | R | R/W | R |
| rendered MP4 | R | R | R/W |
| `storage/logs` | R/W | R/W | R/W |
| `storage/framework/{views,cache,sessions}` | R/W | R/W | R/W |
| `bootstrap/cache` | R/W | R/W | R/W |

`deploy` needs only **read and traverse** on private media: it diagnoses, it
does not produce media. It needs **write** on the framework caches because
`config:cache` and `view:cache` run as `deploy` while PHP-FPM rewrites the same
files at runtime — that pair is why setgid matters.

`X` is not a detail. **Read permission on a file is useless without execute on
every directory above it**, and a directory that cannot be entered makes the
file inside it indistinguishable from one that does not exist.

#### Target modes

```
directories   2770   owner rwx, group rwx, setgid, world nothing
files         0660   owner rw,  group rw,  world nothing
```

Never world-readable: `storage/app/private` holds unpublished lecture audio.
Never `777`.

Setgid (the `2`) is what makes this survive. A new file takes the *creator's*
primary group by default, so a render written by `www-data` into a directory
owned by `deploy` would be unreachable the other way round. With setgid on the
directory, every child inherits the directory's group instead — and new
subdirectories inherit the setgid bit too, so it propagates without help.

#### Why a one-time chmod is not enough

Laravel's `local` disk previously specified no visibility, and Flysystem's
default is private: **every directory it created came out `0700`**, whatever the
parent looked like. Setgid propagated the group correctly and it still did not
help, because `0700` grants the group nothing:

```
storage/app/private          2770 www-data:www-data   <- correct, set by hand
  content/<uuid>             2700 www-data:www-data   <- created by PHP-FPM
    source/audio.mp3         0664 www-data:www-data
```

`deploy` is in `www-data` and still cannot enter `content/<uuid>`, so
`render:preflight` reports the recording as missing while `sudo` finds it
immediately. The next upload recreates the problem however many times you
re-run `chmod`.

`config/filesystems.php` now sets this explicitly:

```php
'visibility' => 'private',
'permissions' => [
    'file' => ['private' => 0660, 'public' => 0664],
    'dir'  => ['private' => 02770, 'public' => 02775],
],
```

`visibility` matters as much as `permissions`: without it Flysystem never
chmods a written file at all, leaving the mode to the writing process's umask.

#### umask

`chmod` is absolute, but **`mkdir` is masked**. At the common default of `022`
the group-write bit is stripped and `02770` lands as `2750` — readable and
traversable by the group, but not writable. Set `0002` for both runtime
services so directories keep group-write:

```ini
; /etc/php/8.2/fpm/pool.d/www.conf
[www]
umask = 0002
```

Supervisor passes the environment through, so set it on the worker too:

```ini
[program:keje-worker]
umask=0002
```

Verify: `sudo chmod 2770` on a parent, upload something, then check the new
directory really is `2770` and not `2750`.

#### One-time remediation

Run once, on the host, after checking the current layout with
`php artisan media:diagnose`:

```bash
# 1. Group membership. Requires a NEW login session to take effect —
#    `id` in the current shell will keep showing the old groups.
sudo usermod -aG www-data deploy

# 2. Shared group on the runtime trees only. Not the repo, not vendor,
#    not .env.
sudo chgrp -R www-data storage bootstrap/cache

# 3. Directories: group rwx + setgid, nothing for the world.
sudo find storage bootstrap/cache -type d -exec chmod 2770 {} +

# 4. Files: group rw, nothing for the world.
sudo find storage bootstrap/cache -type f -exec chmod 0660 {} +

# 5. Owner stays the web user; the deploy user reaches them via the group.
sudo chown -R www-data:www-data storage bootstrap/cache
```

Then log out and back in, and confirm with `php artisan media:diagnose` **as
the deploy user** — running it as `root` proves nothing, because root passes
every permission check. The command says so when you do.

Do not apply any of this to `.env`, the repository files, `vendor/` or
`node_modules/`.

#### What survives what

| Event | Why it stays correct |
|---|---|
| New browser upload | disk config sets `2770`/`0660`; umask `0002` keeps group-write |
| New render | same config; the worker is the same user as PHP-FPM |
| Deploy | `deploy` is in `www-data`; setgid keeps the group off the creator |
| Queue restart | Supervisor `user=www-data`, `umask=0002` |
| Reboot | nothing here is runtime state |

The deploy workflow still re-applies group-write and setgid as a safety net,
but it is not the mechanism — the disk config is.

### Production environment

```dotenv
APP_ENV=production
APP_DEBUG=false
```

`APP_DEBUG=true` in production serves Laravel's full debug page — stack traces,
file paths, and configuration — to anyone who can trigger an error. It also
pulls in the framework's exception-renderer Blade views, which are compiled on
demand and therefore need a writable `storage/framework/views` at exactly the
moment something is already going wrong.

Source recordings and rendered videos live under `storage/app/private/content/{project-uuid}/` and are **never** served from a public directory.

### Local retention

The VPS is working space, not an archive — a lecture recording alone can be hundreds of megabytes. Once Drive confirms it holds the rendered MP4, the files that produced it are deleted:

| Removed | When |
|---|---|
| `source/` (audio, artwork), `text/`, `temp/` | once the Drive backup succeeds **and** the correction window has closed |
| `renders/output.mp4` | once Drive **and** YouTube both hold a copy, and the correction window has closed |

**The correction window.** Pruning used to run the moment YouTube confirmed the upload — which is precisely when the video becomes visible and its mistakes become findable. Someone who spotted a wrong speaker name the next morning had to find the original recording again, if they still had it.

The working files now survive `MEDIA_CORRECTION_WINDOW_DAYS` (default 14) after publication, so **correct → re-render → replace** works without the original MP3. Two things end the window:

- **Finalise project** on the project page — the usual path, and the honest one: the person who has just watched the video knows whether it is right far better than a clock does.
- The window elapsing.

Because pruning is otherwise opportunistic — it happens when a backup or upload finishes, and a project retained at that moment is never revisited — a sweeper collects whatever is left:

```bash
php artisan media:prune-expired --dry-run   # what would go
php artisan media:prune-expired             # do it
```

This is optional, not a requirement: Finalise frees a project immediately. `deploy/systemd/keje-prune.timer` automates it for hosts that want it. Set `MEDIA_CORRECTION_WINDOW_DAYS=0` to restore the previous prune-on-publish behaviour.

A replacement in flight always retains the render it is uploading, whatever the window says.

The MP4 is held back for YouTube because that upload reads the same local file; set `MEDIA_RETAIN_OUTPUT_FOR_YOUTUBE=false` if Drive is your only destination.

**Nothing is deleted without a confirmed Drive backup** — a failed or in-flight upload, or an `uploaded` status with no file id, prunes nothing.

This is a real trade. A pruned project **cannot be re-rendered**: its source audio is gone, so a title fix or template change means uploading the recording again. Every text and metadata field stays in the database, and the project points at its Drive copy. Set `MEDIA_PRUNE_SOURCES_AFTER_BACKUP=false` and `MEDIA_PRUNE_OUTPUT_AFTER_BACKUP=false` to keep everything.

To reclaim space from projects rendered before this existed:

```bash
php artisan media:prune --dry-run   # what would go, and how much
php artisan media:prune             # do it
```

---

## Vercel

Vercel imports the whole repository and deploys **`apps/web`** only.

| Setting | Value |
|---|---|
| Framework | Next.js |
| Root Directory | `apps/web` — not `web`, not `/apps/web` |

Frontend environment variables:

```
NEXT_PUBLIC_APP_NAME=Keje
NEXT_PUBLIC_API_BASE_URL=https://api.yourapp.com/api/v1
NEXT_PUBLIC_AUTH_MODE=bearer
API_PROXY_TARGET=https://api.yourapp.com
```

Sprint 1 adds **no new frontend environment variables**. FFmpeg runs on the VPS, not on Vercel. Google client secrets belong on the VPS, not on Vercel, and must never appear in a `NEXT_PUBLIC_*` variable.

`NEXT_PUBLIC_API_BASE_URL` does double duty: besides pointing the API client at Laravel, its **origin** is baked into the Content-Security-Policy at build time (`connect-src`, `img-src`, `media-src`). Because the API is a different origin from the Vercel deployment, a missing or stale value means the browser blocks every API call, background image and video with `(blocked:csp)`. It is read during `next build`, so changing it in the Vercel dashboard requires a **redeploy** to take effect.

---

## Security

- Uploads are authenticated and owner-scoped; a foreign resource returns `404`, not `403`.
- Media lives on a private disk, outside the web root.
- Filenames are server-generated from the project UUID; the original name is kept only as a display label.
- Uploads are verified with ffprobe, not by extension or browser MIME type.
- FFmpeg runs through Symfony Process with an argument array — never a shell string.
- User text reaches FFmpeg only through `textfile=`, with `expansion=none`.
- The frontend cannot supply FFmpeg filters or expressions. Every graph is built from application-owned template config.
- OAuth tokens are encrypted at rest, hidden from serialisation, and never returned by the API.
- OAuth `state` is single-use and bound to the user who started the flow.
- Video playback links are short-lived signatures, not permanent public URLs.

---

## Development status

### Sprint 1

- [x] Content projects
- [x] Topics
- [x] Speakers
- [x] Audio upload with ffprobe validation
- [x] Background upload with image validation
- [x] Kajian Tematik template (all 8 elements)
- [x] Text fitting and balanced subtitle wrapping
- [x] Browser preview from the shared layout contract
- [x] FFmpeg rendering on the queue
- [x] Real render progress
- [x] Video preview and download
- [x] `php artisan media:diagnose`
- [x] Google OAuth (server-side, encrypted tokens, channel verification)
- [x] Google Drive resumable backup
- [x] YouTube resumable upload
- [x] YouTube scheduling (private + `publishAt`)
- [x] Dashboard and Content Studio UI

**Verified end to end** against a live API and queue worker: register → topic → speaker → project → upload MP3 → upload artwork → preview → render → poll progress → download a 1280×720 H.264/AAC MP4.

**Verified with mocks only** — the Google code paths have full test coverage but have not been exercised against real Google APIs, because that needs live credentials and a real channel. Expect to shake out details on first connection.

### Not in Sprint 1

Creating YouTube playlists from Keje; automatic cleanup of local renders; analytics, comments and subscriber management; AI transcription, titles, summaries or chapters; subtitles and captions; Shorts; thumbnail generation; a drag-and-drop layout editor; multiple channels; cross-posting; team collaboration.

The architecture leaves room for these — `TemplateRegistry` and the template directories in particular mean a second template needs no changes to `ContentProject` or the renderer — but none of them are implemented.

---

See `STRUCTURE.md` for the layout map and where to put new code.
