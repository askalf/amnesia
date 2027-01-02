# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Your browser no longer connects to image hosts.** The API gate rewrites each
  thumbnail in a search answer to a signed `/img` URL on itself and fetches
  the image for you, so Flickr, Pinterest, Wikimedia and Google's thumbnail
  CDN get a connection from a Cloudflare address instead of from yours (the
  privacy model says what the gate controls about that request and what it
  does not). `/img` serves only URLs it
  signed, only to a session cookie or a configured bridge IP, and only raster
  types. It fetches only from the image engines' own thumbnail CDNs, a
  fixed list of hostnames, on every redirect hop too. The site's CSP now allows images from the gate alone.

### Removed
- **The Sponsors links, for now.** The page footers, the README badge and the
  README section pointed at a GitHub Sponsors page that is not public yet. The
  daily sync stays and leaves the README block empty until there is a sponsor
  to name.
- **The Cloudflare Web Analytics beacon.** It contradicted "no analytics":
  the page loaded a third-party script and reported page views. It is gone
  from the page, and the CSP no longer allows its two origins.

### Fixed
- **Wikipedia, Wikidata and OpenStreetMap answer again.** The current
  SearXNG release loads these three only when the instance names a contact,
  and the settings named none, so they dropped out after the update. The
  settings now name the amnesia site; SearXNG adds it to the User-Agent it
  sends as itself, which says nothing about who is searching. If you run the
  image under your own name, set `general.contact_url` to your own page: the
  image's default names the amnesia project, not your instance. The image's
  smoke test now fails when any of the three is missing from `/config`.
  That release also drops the Reddit, Ask and Presearch engines, so their
  entries are gone (Ask and Presearch were already disabled).
- **The image starts on the current SearXNG release.** Newer SearXNG
  images carry their version in `__SEARXNG_VERSION` instead of
  `SEARXNG_VERSION`, and the entrypoint, which stops on an unset name,
  exited before the server came up. It reads the new name, and the image
  and both hosted Compose files move to that release together
  (`649ac02`), so the three pins still match.
- **The fuzz toolchain no longer carries a vulnerable `tar`.** `@jazzer.js/core`
  reaches `tar` 7 through `cmake-js`, and every open advisory against it
  (19 Dependabot alerts, and the 23 behind Scorecard's Vulnerabilities 0)
  is fixed only in `tar` 8.0.2 or later. An `overrides` entry pins `tar`
  to `^8.0.2`. Only the fuzz devDependency used it; nothing the site or
  the Worker ships changes. `tar` 8 needs Node 22, so the repo's tooling
  now asks for Node 22 too, the version every workflow already uses.
- **The deploy docs point at the right steps.** `infra/DEPLOY.md` step 4
  now holds the deploy token's recipe (the three permissions the Worker
  deploy needs, and how to renew it), which the canary's error names; it
  named step 5, the front-end. The CORS note and the Turnstile front-end
  step no longer describe an edge rule and a manual Pages deploy that are
  gone.
- **Back and Forward work.** Loading a `?q=` link or pressing Back re-pushed
  the search into history, so a link left a duplicate entry, Back wiped the
  forward stack, and repeated Back never left the site.
- **Only the newest search renders.** A slow search's answer no longer lands
  over a newer one, and suggestions no longer reopen over the results after
  Enter.
- **Image search prefers thumbnails** over each full-size original from its
  own host, and loads the original only when a result has no thumbnail.
- The page works with site data blocked (a throwing `localStorage` used to
  stop the whole script), validates `?cat=`/`?p=`, leaves Enter to an IME
  mid-composition, and counts only the results it shows.
- **The API gate's Turnstile binding can't skip itself.** A siteverify
  success with no hostname was accepted; it is now `403
  turnstile_hostname_mismatch`, like one for another hostname. An
  `ALLOWED_ORIGIN` that isn't a URL, or a non-numeric
  `SESSION_TTL`/`SESSION_MAX_AGE` (`6h` was read as 6 seconds), is now
  `500 misconfigured`.
- **Empty answers stay out of the edge cache.** An upstream blip (SearXNG
  answering 200 with no results or no suggestions) was served to everyone
  for the whole TTL.
- The self-host image's timeouts are the hosted ones (3 s for every enabled
  engine, no retry); they were 4–8 s. Every enabled engine on the hosted
  instance is now 3 s too.
- `infra/DEPLOY.md` and the tunnel snippet provision `search-origin`, the
  Worker's origin, instead of `api.amnesia.tax`; `worker/DEPLOY.md` sets
  `SESSION_SECRET`.
- **Image and translation searches hold the 3 s ceiling too.** 500px (5 s
  upstream) and Lingva (6 s) are on by default and were not pinned, so an
  image search could wait 5 s for 500px. Both are pinned to 3 s in the hosted
  settings and in the image's.
- **The canary reads the Scorecard result, not a cached copy of it.** The
  Scorecard API's CDN held a 404 for the project for 13 hours while the result
  was there, and the canary went red on a score nobody had lost (2026-12-24).
  The check now asks with a query the CDN has not cached, tries three times,
  and reports an unreadable result as that, not as a drop.

### Changed
- **The API gate reaches SearXNG over a private connection.** The hosted gate
  has a Workers VPC Service binding (`SEARXNG`) to the backend, through the
  host's Cloudflare Tunnel, and no longer calls the public backend hostname.
  That hostname (`amnesia-origin.sprayberrylabs.com`) is gone, with the WAF
  rule that locked it and the daily check of its 403. A gate without the
  binding works as before, through `ORIGIN_HOST`.
- **The hosted instance moved to `amnesia.sprayberrylabs.com`.** The site, the
  API gate (`amnesia-api.sprayberrylabs.com`) and the backend hostname
  (`amnesia-origin.sprayberrylabs.com`) left the `amnesia.tax` domain, which
  this project no longer holds: whatever is served there from now on is not
  amnesia. The page and the SearXNG instance now call themselves amnesia. For a
  backend with a hostname, the lock is a WAF rule on the Worker's zone
  (`cf.worker.upstream_zone`); the gate still sends its `x-amnesia-gate`
  header, which the rule no longer needs. **If your browser saved amnesia as a search engine, remove that entry
  and add it again from the new address:** the saved one keeps the old domain
  and would send your address-bar searches there.
- `x-amnesia-cache` is sent to `BRIDGE_IPS` only, and the privacy model now
  states the shared edge cache's timing side channel.
- The pre-1.1.0 `exp.sig` cookie format is no longer accepted (all such
  cookies expired days after 1.1.0).
- The self-host one-liner binds `127.0.0.1`, the image's `USER` is numeric
  (977), and `infra/` compose refuses to start without `AMNESIA_SEARXNG_SECRET`.
- The fuzz target checks arbitrary input against an independent HMAC oracle.
- Dependabot covers `infra/` compose digests (SearXNG, gluetun); the
  ClusterFuzzLite build runs on PRs that change its inputs; the sponsors
  sync closes a bot PR the sponsor list no longer supports.
- **SearXNG 2026.12.12.** The image and both hosted Compose files move to
  the build the hosted instance runs (`2c7656a`), so the three pins match
  each other and the host. Its engine defaults are the same as the 2026.12.6
  build's (`649ac02`), so no engine is added, dropped or retimed by the move.

## [1.1.0] - 2026-09-25

### Added
- **Releases from tags.** Pushing a `v*` tag runs `release.yml`, which
  publishes a GitHub release whose notes are that version's CHANGELOG section
  (`scripts/release-notes.mjs`). A tag without a section fails instead of
  publishing empty notes. The same workflow can be run by hand from the
  Actions tab with a version, and then creates the tag as well.
- **Sponsors.** The page footers link to GitHub Sponsors ("no ads, funded by
  sponsors"): a plain link, no script or request, and `Referrer-Policy:
  same-origin` means GitHub is not told the visitor came from amnesia. The
  README gains a Sponsor section whose block `scripts/sponsors.mjs` rebuilds
  from the public sponsor list; `sponsors-readme.yml` runs it daily and opens a
  PR when it changes. Private sponsors are never named.
- **Latency benchmarks, `scripts/bench/`.** `live.mjs` times a cold page load,
  a warm reload, a search and a repeat search (edge-cache hit) in a real
  browser against amnesia.tax or a self-host. `engines.mjs` runs the pinned
  SearXNG with `infra/searxng/settings.yml` in Docker and reports per-engine
  p50/p95 from SearXNG's `Server-Timing` header, failures, and how often each
  engine was the one a search waited on. Both zero-dependency Node; the browser
  one needs Playwright installed.
- **Self-host image `ghcr.io/askalf/amnesia`.** `docker run -d -p 8080:8080
  ghcr.io/askalf/amnesia` runs the amnesia page and SearXNG in one container on
  one origin: no API host, no CORS, no bot gate, and no request to Cloudflare
  (the Turnstile loader is stripped and the CSP is `connect-src 'self'`).
  Unprivileged, multi-arch, a per-container secret, and SLSA build provenance
  attested to the registry. `image.yml` builds it and runs `image/smoke.py`
  against the container, plain and with the hardened run line, before main
  publishes it. The README's previous one-liner ran stock SearXNG, not amnesia.
- **Tests.** `npm test` (node:test, zero dependencies): 50 tests driving the
  Worker's real default export (fail-closed, cookie forgery/expiry/splice,
  the Turnstile hostname check, CORS, the edge-cache key) and the SPA's URL
  guards run from the page's own bytes.
- **Score guards.** A PR job scores the PR's own tree with OpenSSF Scorecard
  in `--local` mode and fails if Pinned-Dependencies, Token-Permissions,
  Dangerous-Workflow or Binary-Artifacts drop below 10; the daily canary fails
  if the published score falls under 9.5 or a 10 slips.
- README rebuilt: art, a terminal generated from a live run of the checks
  (`scripts/readme/verify.mjs` writes nothing if a claim fails), the query
  path with what each party sees and keeps, and a README/docs link guard in CI.
- Continuous fuzzing of the API gate's auth boundary (ClusterFuzzLite +
  Jazzer.js). `fuzz/session.fuzz.js` pins the Worker's signed-session-cookie
  contract — the one input an anonymous internet client fully controls: it
  never throws on a hostile cookie value, never verifies a value the operator's
  `SESSION_SECRET` didn't sign (forgery = free, un-gated search past Turnstile),
  and a `buildCookie` result always round-trips under its own secret and never
  under another. The cookie helpers are now named exports beside the Worker's
  default export (no runtime change). `cflite.yml` runs weekly; `npm run fuzz`
  is the local loop. The target is async (WebCrypto HMAC), so it runs in
  Jazzer's async mode — not `--sync`, which fires the promises without awaiting
  and OOMs instead of fuzzing. Closes the OpenSSF Scorecard Fuzzing check.
- Live search suggestions: debounced autocomplete dropdown backed by the API
  gate's `/autocompleter` endpoint (keyboard navigation, click/tap select).
  Best-effort — rides the session cookie and never triggers Turnstile solves.

### Changed
- **The session cookie renews while in use.** A valid cookie with less than
  half of `SESSION_TTL` left is re-issued on the same response, so someone
  searching across the 6-hour mark no longer hits a Turnstile solve there.
  The cookie now signs the solve's time with its expiry (`start.exp.sig`), and
  renewal never passes `SESSION_MAX_AGE` (24 h) from that solve, so one solve
  still buys a bounded session. Cookies issued before this (`exp.sig`) keep
  working until they expire and are not renewed.
- **Faster searches, bounded by 3 s instead of 6 s.** A search waits for its
  slowest engine, and the main engines carried a 6 s timeout above the 4 s
  default; every enabled engine now shares a 3 s timeout (`max_request_timeout`
  5 s), and `retries` is 0, since a retry runs inside the same deadline. The
  global `retry_on_http_error: true` is gone: SearXNG only reads it per engine,
  so it never did anything.
- **No proxy hop on the live stack.** SearXNG already runs inside gluetun's
  network namespace, so `outgoing.proxies` (gluetun:8888) only put an HTTP
  CONNECT relay in front of every engine connection. The live settings drop it
  and gluetun's HTTP proxy is off. The rollback shape still needs it (SearXNG
  ignores `HTTP_PROXY` from the environment), so `docker-compose.yml` mounts
  `infra/searxng-proxy/settings.yml`, generated from the live file by
  `scripts/searxng-proxy-settings.mjs`, and CI refuses a commit where they drift.
- **Blocked providers' other verticals off.** `use_default_settings` keeps every
  upstream engine that is on by default, so Google, Qwant, Startpage and Mojeek
  image, news and video engines still ran although those providers' web
  engines were disabled for refusing VPN IPs. They are disabled by name now.
- **SearXNG metrics on.** `/stats` and `/stats/errors` show per-engine timing,
  timeouts and errors, reachable only on the host's loopback port: the Worker
  forwards nothing but `/search` and `/autocompleter`.
- README rewritten as the project's trust document. Corrects drift (Presearch
  is no longer a live engine, the canary is daily, the SPA is 44 KB), documents
  the 3-minute `/search` edge cache that shipped in #50, and replaces the
  competitor comparison with a "who sees what" threat model plus a
  guarantee / enforced-by / verify-it table whose every command was run against
  the live endpoints. States two limits plainly: the CSP carries
  `'unsafe-inline'` for the single-file SPA, and VPN egress is enforced by
  `HTTP_PROXY` configuration rather than a network namespace. Drops an
  unverifiable "real-browser injection tests" claim (no such test is in the
  tree). Adds a hero capture of the live UI (`.github/readme-hero.webp`, 14 KB) and
  a working self-host path that names the `API_BASE` line to change.
- `deploy.yml` workflow token drops to read-only at the top level; the
  `deployments: write` scope moves to the single deploy job. Closes the
  Scorecard Token-Permissions finding. No behavior change.

### Fixed
- `/opensearch.xml` never existed, so "add amnesia to your browser" received
  the HTML page. The file ships now, and `deploy.yml` builds the site with
  `scripts/build-site.sh` instead of its own copy of the file list.
- Image search kept broken thumbnail tiles: the hash CSP refuses the inline
  `onerror` that hid them. A capture-phase listener does it now.
- The canary checked site 200 and gate 401 but never the origin lock's 403
  the README credited it with. It checks the 403 and the OpenSearch file now.
- Faster first search. The page-load warm-up tries the session cookie on
  `/session` first and solves Turnstile only on a 401, so a returning visitor
  with a valid cookie no longer pays a challenge solve before their first
  search. The Turnstile loader is now `defer` (was `async`) and the page waits
  for it before solving: before, a warm-up that ran ahead of the script gave
  up silently, and a first visit that searched straight from `?q=` could fail
  with "Verification failed". A `<link rel=preconnect>` opens the connection to
  `api.amnesia.tax` during parse; the self-host image strips it.
- Docs said the session cookie lasts 30 minutes; the Worker issues 6 hours.

### Security
- The gate's Turnstile bypass for the operator's verification bridge listed a
  dynamic residential IP from a relay retired on 2026-09-12. Only the box's
  own IP remains, and the privacy model now discloses the bypass.
- The privacy model states two things it used to leave out: image search
  loads each thumbnail from its own host (which sees your IP, but no
  referrer), and the zone's Cloudflare managed transform currently overrides
  some of `src/_headers` at the edge.
- VPN by topology, as an alternative stack shape: `infra/docker-compose.vpn.yml`
  runs its own gluetun and puts SearXNG inside its network namespace
  (`network_mode: "service:gluetun"`), so the only route out is the tunnel and
  gluetun's firewall drops everything while the tunnel is down. Verified on the
  host with the tunnel deliberately down: from inside the namespace DNS fails
  and a direct-IP request times out, while the same image on the default
  bridge leaves by the host IP. `hostname: gluetun` keeps
  `searxng/settings.yml`'s proxy line working unchanged (it now names the
  co-located proxy). Same container names, cache volume and loopback port as
  the proxy shape, so cloudflared and the canary are untouched; cutover and
  rollback are two `docker compose` lines each (DEPLOY.md 1b). **Live since
  2026-09-13** on its own ProtonVPN session: egress leaves by the VPN exit with
  no proxy flag (a US exit, not the host's own address), site 200,
  gate 401, a real browser search returns results, and the README's VPN caveat
  is retired.
- CSP no longer carries `'unsafe-inline'`. The page's one `<script>` and one
  `<style>` are allowed by SHA-256 hash; the four inline `onclick` handlers
  became `data-action` attributes behind one delegated listener, and the two
  inline `style` attributes became a CSS rule. `scripts/csp-hashes.mjs`
  generates the header from the HTML (`--write`) and CI refuses a commit where
  the two disagree (`--check`), because a stale hash would ship a page whose
  script the browser silently refuses to run. Verified in a real browser under
  the new header: zero `securitypolicyviolation` events across page load, a
  full results render, and every button path. Cloudflare's Bot Fight Mode
  injects its own inline script, which this CSP refuses; nothing here depends
  on it, and the README says so.
- Validate result/image URLs against an http(s) scheme allowlist before rendering
  links, blocking `javascript:`/`data:` injection from poisoned upstream results.
- Escape engine names in the results footer (the one unescaped interpolation).
- API-gate Worker now fails closed (HTTP 500) when `SESSION_SECRET` or
  `TURNSTILE_SECRET` is unset, instead of signing cookies with an empty key.
- Worker rejects Turnstile tokens whose `hostname` doesn't match the site origin.
- CI (pull_request, fork-reachable) moved off the self-hosted production runner to
  GitHub-hosted runners; only push-to-main deploys use the self-hosted runner.
- Pinned GitHub Actions to commit SHAs.

## [1.0.0] - 2026-03-17

### Added
- Static HTML search interface for privacy-first web search
- Support for 150+ search engines
- Integration with SearXNG backend
- Cloudflare Pages deployment workflow
- Professional GitHub community files (CODE_OF_CONDUCT, CONTRIBUTING)
- Static assets: OG image, robots.txt, sitemap.xml
- Architecture documentation and privacy comparison
- Self-hosting guide in README
- GitHub workflow automation for deployment
- CODEOWNERS configuration
- Dependabot configuration for dependency updates

### Changed
- Search API calls now route through api.amnesia.tax (Cloudflare Pages frontend)
- Updated HTML with improved UI/UX

### Fixed
- Deploy workflow now includes OG, robots, and sitemap files

## Initial Release

- Multi-source search aggregator
- Privacy-focused implementation
