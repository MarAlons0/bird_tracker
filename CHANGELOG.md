# Changelog

All notable changes to Bird Tracker are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.7.10] – 2026-12-05

### Fixed
- **Five Latin American bird kinds no longer fall to "Other"**: added `potoo`
  and `sheartail` (Aerial Specialists), `motmot` (Tree Specialists), and
  `saltator` and `peppershrike` (Perching Birds). Found when Looking4Nature
  started labelling its bird photos with these groups (Looking4Nature v0.15.0
  copies this file's keywords). `--taxonomy` audit unchanged: 35 in "Other",
  1 deliberate wrong-group (Hawaii Creeper).

## [1.7.9] – 2026-11-11

### Fixed
- **Annual keyword review: 325 more North American species now get the right
  colour.** A new full-taxonomy audit (below) found 360 of the 1,438 species on
  eBird's US + Canada lists falling to "Other" — including Bobolink, Dickcissel,
  Brant, American Goshawk and Gyrfalcon (compound words never matched `hawk` /
  `falcon`), Clark's Nutcracker, Great Kiskadee, every shearwater, petrel,
  storm-petrel and albatross, the murrelets, and Painted Whitestart (renamed by
  eBird from Painted Redstart). Added ~140 keywords, mostly family words
  (`petrel`, `murrelet`, `waxbill`, `lovebird`, `wagtail`…). Now 35 remain, all
  deliberate: Hawaiian endemics and escaped cage birds, for which "Other" is
  honest.
- **Birds named after another bird are classified by what they are.** Matching
  now checks the name's head noun first — the last word, or the last part of a
  hyphenated one — and only then the whole name. "Crane Hawk" was a waterbird
  (`crane` matched first); it's now a raptor. Same rule fixes "Parrot-billed
  Seedeater", and makes future keyword additions safe from these collisions
  (the new `amazon` keyword would otherwise have turned Amazon Kingfisher into a
  parrot). Wrong-group species on the US + Canada lists: 3 → 1 (Hawaii Creeper,
  a honeycreeper that is genuinely called a creeper). The live map and the newsletter agree on all 11,201 eBird species.

### Changed
- **`scripts/audit_categories.py --taxonomy`** — classifies every US + Canada
  species and checks it against the group implied by its eBird order/family,
  reporting both "Other" and wrong-group species. The old regional mode (last 14
  days at four sites) remains the default.
- The map's classifier compiles its keyword patterns once and caches results,
  instead of building a regex per keyword on every call.

---

## [1.7.8] – 2026-11-11

### Changed
- **One bird classifier instead of five.** `app/services/bird_categories.py` is
  now the single source of truth for bird groups, keywords, colours, and labels.
  The live map no longer carries a hand-copied JS keyword list — `home.html` gets
  the data injected from the Python module, so the map and the newsletter can't
  drift apart. Data is sent as ordered pairs because classification is
  first-match: a plain `tojson` would sort the groups alphabetically and, e.g.,
  turn Turkey Vulture into a ground bird.
- **`/api/sightings` `category` field uses the shared classifier** — the same
  seven groups as the map, replacing an old substring matcher with four
  different labels (`raptor`/`waterfowl`/`shorebird`/`songbird`).
- **Keyword audit script moved to `scripts/audit_categories.py`** and now audits
  the shared classifier instead of its own drifted copy of the keyword list.

### Fixed
- **Prairie-chickens and Chuck-will's-widow are no longer "Other".** Merged the
  two keywords the audit script had but the app was missing
  (`prairie-chicken` → Ground Birds, `chuck-will` → Aerial Specialists).

### Removed
- **Legacy `/map` page (`map.html`).** Unlinked from the nav since Home's map
  replaced it, still on Google Maps, and running its own substring classifier.
  Removed the page and its two duplicate route definitions (plus an orphaned
  `app/main.py`); `/map` now redirects to Home so old bookmarks still work.

---

## [1.7.7] – 2026-10-27

### Security
- **`certifi` CA bundle raised to ≥ 2026.10.19** for the eMudhra intermediate-certificate compromise (disclosed 2026-10-19). `requests`/`httpx` trust `certifi`'s bundled CA list, not the system store, so a rebuild alone could keep trusting the compromised intermediates; `certifi` is now listed in `requirements.txt` so every build installs a fixed version.

---

## [1.7.6] – 2026-09-11

### Changed
- **Pinned the `anthropic` SDK to `==1.5.0`.** `requirements.txt` had
  `anthropic>=0.19.1` with no ceiling, so a fresh Render build silently pulled a
  newer SDK — the 1.x rewrite that dropped the `temperature` kwarg and broke
  every AI call (v1.7.5). Pinned to the version verified in production so a
  future redeploy can't drift into another breaking change. Review the AI code
  before bumping.

---

## [1.7.5] – 2026-09-11

### Fixed
- **AI narrative (and the AI Analysis page) restored — the real cause.** Every
  Claude call was failing instantly with
  `TypeError: Messages.create() got an unexpected keyword argument 'temperature'`,
  caught by the service's `try/except` and returning `None` — so the weekly
  report silently degraded to stats-only and the Analysis page returned nothing.
  A newer `anthropic` SDK (pulled on a fresh Render build; `requirements.txt`
  pins `anthropic>=0.19.1` with no upper bound) dropped the `temperature` kwarg
  from `messages.create()`. Removed `temperature` from both call sites
  (`analyze_observations`, `chat`). This — not the timeout (v1.7.4) — is why the
  narrative was missing; it never reached the network. Couldn't be reproduced
  locally because the local venv still has the older SDK that accepts the kwarg.

---

## [1.7.4] – 2026-09-11

### Fixed
- **Restore the AI narrative in the weekly report.** v1.7.3 tightened the
  Anthropic call timeout to 30s, but a real narrative call takes ~40s — so it was
  being cut off every time and the email silently degraded to stats-only (no
  "This week around you" section, no rare-species list). Raised the timeout to
  50s, which lets the call finish while staying under gunicorn's 120s worker
  timeout (`max_retries=0` still prevents the retry-stacking that caused the
  original `502`).

---

## [1.7.3] – 2026-09-11

### Fixed
- **Weekly newsletter delivery restored (Brevo).** Sends had silently failed
  since ~July 20: SendGrid returned `401 "Maximum credits exceeded"` (its free
  tier is a time-limited trial, now exhausted). Email now goes through the
  **Brevo** HTTP API (`BREVO_API_KEY` + `BREVO_FROM_EMAIL`) first, reusing the
  same free-tier account TripPlanner already uses (300 emails/day over HTTPS,
  no SMTP — which Render's free tier blocks). SendGrid is kept as a legacy
  fallback, then SMTP for local dev.
- **AI narrative can no longer hang the send (`502`).** The Anthropic client used
  the SDK's default 2 retries, so a slow call became 40s × 3 = 120s and tripped
  gunicorn's worker timeout — killing the whole newsletter (`502`) before the
  best-effort `try/except` could degrade to a stats-only email. Set
  `max_retries=0` and tightened the per-call timeout to 30s so a slow/failing AI
  call fails fast and the email still goes out.
- **Newsletter now fails loud.** The trigger endpoint returned `200` even when
  every send failed, so the GitHub Actions cron showed green and the breakage
  went unnoticed for weeks. It now returns `500` when any send fails, turning the
  run red and emailing a failure notice (operator-alert pattern).

---

## [1.7.2] – 2026-07-14

### Security
- **No weak default password.** `DEFAULT_USER_PASSWORD` is now required at
  startup — the app refuses to boot without it, and the `'user123'` fallback in
  the registration and admin-approval flows is removed. Also stopped logging the
  plaintext password when creating a user.
- **Removed hardcoded-password scripts.** Deleted the redundant admin/user
  creation scripts and `reset_admin_password.py`, which hardcoded default
  passwords (the app already provisions the admin from `ADMIN_EMAIL` /
  `ADMIN_PASSWORD`). Any account whose password was set by those scripts should
  be reset.

---

## [1.7.1] – 2026-07-14

### Security
- **Removed the legacy `quarantine/` directory from the repo and its entire git
  history.** It held old scripts, logs, and a database backup that should never
  have been committed to a public repo. Purged from all history via
  `git filter-repo` + force-push (all commit SHAs and the 16 tags were rewritten),
  and the credential it had exposed was rotated. The deployed app is unchanged.

---

## [1.7.0] – 2026-07-14

### Removed
- **Retired the TripPlanner trip-report integration.** TripPlanner now sources
  bird sightings directly from the eBird API into its nightly Daily Digest, so
  the pushed-itinerary path is no longer used. Removed the `/api/trip-reports`
  (POST/DELETE) and `/api/send-due-reports` endpoints, the `ScheduledReport`
  model, the `send_report_for_location()` helper, the `_authorize` helper, and
  the Daily Trip Reports GitHub Actions workflow. The `scheduled_reports` table
  is left in the database (empty, harmless) and the `TRIP_REPORT_*` env vars can
  be deleted from Render at leisure. `docs/TRIPPLANNER_INTEGRATION.md` is kept,
  marked deprecated, for history. The weekly newsletter is unaffected.

---

## [1.6.4] – 2026-06-20

### Changed
- **"Top species" now ranks by abundance, not record count.** eBird's geo/recent
  endpoint returns one record per species, so the old per-record count was always
  1 (every line read "1 sightings"). The report now ranks by `howMany` —
  individual birds — e.g. "Purple Martin — 42 birds", and renames the section to
  "Most abundant species". The summary's misleading "Total Observations" (which
  equalled the species count) is replaced with "Individual birds counted".

---

## [1.6.3] – 2026-06-20

### Changed
- **Report deep links open the report's location.** The "View on map" / "See full
  analysis" links in report emails now carry the report's coordinates
  (`?lat&lng&name&radius`), and the map + analysis pages honor those params
  (persisting them as the active location so the whole app follows). Previously
  the links opened the viewer's *last-used* location — wrong for a trip report
  about a different place. Applies to both trip reports and the weekly newsletter.

---

## [1.6.2] – 2026-06-20

### Fixed
- **Restore Flask-Bcrypt** — the v1.6.1 dependency trim removed it, but the
  root-level `extensions.py` imports `flask_bcrypt`, so the app failed to boot
  with `No module named 'flask_bcrypt'` (served the wsgi fallback error page).
  Re-added. A whole-repo import scan confirms it was the only over-trimmed
  package; the other 17 removals stand.

---

## [1.6.1] – 2026-06-20

### Removed
- **Trimmed 18 unused dependencies** from `requirements.txt` — none were imported
  by the app: folium, py-staticmaps, staticmap, Flask-SocketIO, Flask-Security,
  Flask-User, Flask-Admin, Flask-Babel, Flask-Caching, Flask-RESTful,
  Flask-JWT-Extended, Flask-OAuthlib, Flask-Principal, Flask-DebugToolbar,
  Flask-Testing, Flask-Bcrypt, Flask-Marshmallow, Flask-Session, flask-bootstrap.
  Drops the heavy numpy/branca/s2sphere/socketio transitive trees, cutting build
  time and image size to ease free-tier deploys.

---

## [1.6.0] – 2026-06-19

### Added
- **TripPlanner integration — scheduled trip reports.** New endpoints let
  TripPlanner schedule pre-arrival bird reports for a trip's stops:
  `POST /api/trip-reports` (idempotent upsert by `trip_id`) and
  `DELETE /api/trip-reports/<trip_id>`, both authed with a shared
  `TRIP_REPORT_TOKEN` and limited to an allowlisted recipient
  (`TRIP_REPORT_ALLOWED_EMAILS`, default `alonsoencinci@gmail.com`). A new
  `ScheduledReport` model stores each stop with `send_date = arrival_date − 1`,
  and a daily `POST /api/send-due-reports` cron
  (`.github/workflows/trip-reports.yml`) sends the ones due — reusing the weekly
  report pipeline (map + AI narrative + links) via the tracker's new
  `send_report_for_location()`. Contract: `docs/TRIPPLANNER_INTEGRATION.md`.

---

## [1.5.2] – 2026-06-19

### Changed
- **Notable rarities now feed the AI narrative instead of a separate box.** The
  standalone "Notable sightings nearby" box was redundant with the narrative's
  rare-species list, prone to duplicate rows (a lingering rarity logged on
  multiple days), and surfaced messy eBird location strings. The eBird notable
  feed is now deduped by species and passed into the AI prompt, so the
  narrative's "unusual or rare species" section is grounded in eBird's
  authoritative flags with context — and the redundant box is removed.

---

## [1.5.1] – 2026-06-19

### Changed
- **Newsletter map now mirrors the app's categories** — pins use the app's full
  6-group palette via a shared `bird_categories` classifier (kept in sync with
  `home.html`) instead of the earlier 4-group approximation that rendered most
  pins green. Sightings are deduped by location so busy hotspots no longer
  collapse to one pin (up to 40 spots, each colored by its most notable group),
  and a color legend now appears beneath the map.

---

## [1.5.0] – 2026-06-19

### Added
- **Richer weekly newsletter** — the report now leads with a Mapbox static
  **hotspot map** (pins colored by bird group), an **AI-written narrative**
  (summary, rare/migratory species, birds of prey), a **"Notable sightings
  nearby"** box from eBird's geo notable-observations endpoint, and **"View on
  map" / "See full analysis"** deep links back into the app. Adds a
  `get_notable_observations_geo()` eBird client method and a new `MAPBOX_TOKEN`
  env var for the map. Every new section degrades gracefully if its data source
  is unavailable (no token → no map; AI failure → stats only; etc.), and the AI
  call is timeout-bounded so it can't hang the send.

---

## [1.4.4] – 2026-06-19

### Added
- **Newsletter manage/unsubscribe link** — the weekly report email footer now
  links to the subscription page, and `/newsletter-preferences` is reachable
  from the main nav (authenticated users). Basic CAN-SPAM hygiene. The page
  stays login-gated; a tokenized one-click unsubscribe remains a possible
  follow-up.

---

## [1.4.3] – 2026-06-19

### Fixed
- **`/admin/` panel 500** — the admin root view (`admin_panel`) ran raw SQL that
  selected `is_approved` / `newsletter_subscription` columns absent from the
  `users` table. It duplicated the working ORM-based `/admin/users` page (its
  template already posts every form there), so `/admin/` now simply redirects to
  it. Removed the same dead-column references from the registration-approval
  INSERT (`process_registration_request`) and the `--init-db` bootstrap, which
  would have failed identically.

---

## [1.4.2] – 2026-06-19

### Changed
- **Email transport → SendGrid HTTP API.** Render's free tier blocks outbound
  SMTP, so the Gmail/Flask-Mail send hung for 120s and the worker was OOM-killed.
  `EmailService` now sends via the SendGrid HTTP API (`requests`, 10s timeout)
  when `SENDGRID_API_KEY` + `SENDGRID_FROM_EMAIL` are set, mirroring the
  domino-tracker approach. Flask-Mail/SMTP is retained only as a local-dev
  fallback. No new dependency (`requests` was already required).

---

## [1.4.1] – 2026-06-19

### Fixed
- **Weekly report cold-start failures** — the GitHub Actions cron hit the
  spun-down free-tier service and the cold boot collided with the request,
  causing worker OOM kills and transient `psycopg2 SSL error: decryption failed
  or bad record mac` on the first DB query. The workflow now wakes the service
  (auth-free `/favicon.ico` poll) before triggering the report, and SQLAlchemy
  is configured with `pool_pre_ping` + `pool_recycle` so dropped connections
  reconnect transparently.

---

## [1.4.0] – 2026-06-19

### Added
- **Weekly newsletter scheduler** — `POST /api/send-weekly-reports` trigger
  endpoint (bearer-token auth via `REPORT_CRON_TOKEN`, CSRF-exempt) sends the
  weekly bird sighting report to subscribed users. Driven by a GitHub Actions
  cron (`.github/workflows/weekly-report.yml`, Mondays 09:00 UTC) since Render
  has no built-in scheduler. Subscription is stored on
  `UserPreferences.notification_enabled`; users with no preference row default
  to subscribed.
- **Newsletter preferences page** — working subscribe/unsubscribe toggle at
  `/newsletter-preferences` (previously rendered a missing template).

---

## [1.3.1] – 2026-06-18

### Fixed
- AI Analysis page returning 500 error — updated Claude model from deprecated
  `claude-sonnet-4-20250514` to `claude-sonnet-4-6`.

---

## [1.3.0] – 2026-05-30

### Added
- **Marker clustering** — Cluster toggle button (next to Heatmap) groups dense
  observations using Leaflet.markercluster. Zooming in spiderifies clusters so
  every individual sighting is clickable. Cluster icons are neutral gray in
  all-groups view, switch to the active group's color in drill-down mode.
  Mutually exclusive with Heatmap mode.

---

## [1.2.0] – 2026-04-05

### Added
- **Species drill-down** — clicking a category in the filter panel zooms into
  that group and colors each species individually using a 20-color palette.
  Back button returns to tier-1 group view.
- **Trend heatmap** — Heatmap toggle overlays a blue→white→red heat layer
  showing whether sightings at each location are increasing, stable, or
  decreasing (compares days 1–15 vs 16–30 of the 30-day window).
- **Category filter panel** — checkboxes to show/hide individual bird groups;
  counts update live as observations load.
- **Golden-angle jitter** — stacked markers at the same hotspot are spread into
  a ~39 m sunflower pattern so every dot is individually clickable.
- **Heatmap legend** — context-sensitive legend updates to show trend scale
  when heatmap is active and reverts to group/species legend otherwise.
- **New favicon** — bird/map-pin icon replacing the default browser icon.

### Changed
- Map markers use category-matched colors (waterbirds blue, raptors red, etc.)
  instead of a single color.
- Heatmap button label always shows the *action* ("Heatmap" at rest,
  "Observations" when active) rather than the current state.

### Fixed
- Heatmap markers not restoring after toggle off (`circleMarker` is `L.Path` —
  fixed by using `setStyle` instead of `setOpacity`).
- Heatmap layer invisible with sparse data (raised `minOpacity` to 0.4).

---

## [1.1.0] – 2026-01-11

### Added
- **Render deployment** — app ported from Heroku to Render with gunicorn,
  PostgreSQL, and proper static/template path resolution.
- **User-specific locations** — each user's selected location and radius are
  stored independently in the database.
- **Radius selector** — 1 / 5 / 25 / 50 mile options (25 miles default).
- **Admin panel** — create, activate, and manage users; view all locations.
- **Password reset** — email-based reset flow using Flask-Mail.

### Changed
- Session cookies set to `SameSite=Lax` and `Secure` in production.
- Database migrations managed via Flask-Migrate.

---

## [1.0.0] – 2025-03-23

### Added
- Initial release: eBird API integration fetching observations within a
  configurable radius over the past 7 days.
- Interactive Leaflet map with circle markers per sighting.
- Claude AI analysis summarizing recent sightings.
- User authentication (login, register, logout).
- Email report scheduler (Heroku deployment).
