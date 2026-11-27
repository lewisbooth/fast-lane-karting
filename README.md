# Fast Lane Karting

Website for https://www.fastlanekarting.co.uk, built with Vite, Pug and Stylus.
Most pages and all first-party assets are static; the track layout page includes
a live lap record rendered by the Cloudflare Worker.

## Development

Use the Node version in `.node-version` (24.19.0), then:

```sh
npm ci
npm run dev
```

Vite serves the site with CSS hot updates and reloads when Pug templates change.
Named routes such as `/contact` work in development and production.

## Build and verify

```sh
npm ci
npm run build
npm run preview
```

`npm run build` creates a complete `dist/` from source, removing old output first.
It fingerprints the copied media and fonts, rewrites CSS and page references,
then fingerprints the final CSS. Each page includes only its applicable styles
in the HTML so its first paint does not wait for a stylesheet request. Browser
interaction states are retained explicitly by `scripts/page-styles.mjs`. Fonts,
media and scripts keep immutable content-addressed URLs. The published lap snapshot is rendered directly
into the layout HTML, so it is visible without JavaScript or a separate request.
`dist/` is generated and is not committed. Any existing host serving `dist/`
must run the build after updating this repository.

```sh
npm test
npm run verify
```

Tests exercise newsletter validation, input limits, fixed recipients, the Mailchimp
and email transports, and delivery errors using mocks; they never send email.
Lap-record tests cover editor validation, password checks, storage failures,
route handling and the public HTML fallback without modifying live KV data.
Verification runs two builds, starting with no `dist/`, compares every output
file by SHA-256, checks stale-output removal, checks all page routes and local
asset references, content hashes, cache rules, and verifies that copied static
files are byte-identical. It also checks that layout HTML contains the published
lap record without its old browser script and that only the intended dynamic
routes run the Worker first in production and staging.

The dependency lockfile and Node version are committed. Builds do not fetch
live business data or insert timestamps. Vite gives compiled JavaScript
content-based filenames; the post-build step fingerprints the rewritten CSS,
fonts, images and video under `/immutable/`. The Vite migration changes compiled bytes from the old
Gulp output while preserving the existing page content, styling and behaviour.
The browser target is Vite's modern-browser default; the previous ES5/IE11
transpilation is no longer part of the build.

## Source layout

| Path | Purpose |
| --- | --- |
| `src/pages/*.pug` | Active page templates; `contact.pug` becomes `dist/contact.html` |
| `src/pages/_partials/` | Shared layout, navigation and footer |
| `src/css/` | Stylus styles and partials |
| `src/js/` | Browser modules; `site.js` loads shared behaviour |
| `src/js/vendor/` | Existing vendored instant-navigation script |
| `src/worker/index.mjs` | Newsletter API, lap-record routing and Worker asset fallback |
| `src/worker/lap-record.mjs` | Password-protected editor, KV storage and layout HTML rewriting |
| `src/static/` | Original images, fonts, videos, favicon and JSON; `_headers` defines browser caching |
| `functions/api/newsletter.js` | Optional Pages adapter for the same newsletter handler |
| `scripts/pages.mjs` | Generates ignored `src/*.html` entries for Vite |
| `scripts/version-assets.mjs` | Fingerprints media and CSS, rewrites responsive image URLs and embeds page styles |
| `scripts/page-styles.mjs` | Removes styles for absent components while retaining responsive and interaction states |
| `scripts/verify-build.mjs` | Reproducible-build and output-integrity checks |

Edit the Pug templates, not the generated `src/*.html` files. Add a new named
page directly under `src/pages/`; the build discovers it automatically.
`index.pug` is the home page, and `404.pug` is the styled Cloudflare error page.

The seasonal offer is paused. `src/pages/offers.pug.disabled` preserves the
previous campaign but is outside the build's `*.pug` entry list. For the next
campaign, rename it to `offers.pug`, update its copy, dates, links and sharing
metadata, then uncomment the Offers link in `navigation.pug` and the banner in
`layout.pug` under `src/pages/_partials/`.

## Cloudflare Workers deployment

The primary target is the existing `fast-lane-karting` Worker:
https://fast-lane-karting.lewis-02c.workers.dev

`wrangler.jsonc` serves `dist/` as Static Assets, using slashless named routes
and the styled `404.html` for missing pages. Only `/api/*`, `/layout` and its
redirect aliases, and `/admin/lap-record` and its trailing-slash alias run the
Worker first. Other requests are served as static assets. `/contact/` and
`/contact.html` redirect to `/contact`. No custom-domain or DNS changes are included.
Cloudflare serves `/assets/*` and `/immutable/*` with a one-year `immutable`
browser cache policy. Their URLs change with their contents, so subsequent page
loads can use cached first-party assets without revalidation. Static HTML still
revalidates to discover updates. The dynamic `/layout` HTML and editor responses
use `Cache-Control: no-store`; their linked assets keep the immutable policy and
bypass the Worker. External analytics and embeds follow their own cache policies.

The previous unversioned asset paths are still included for pages already open
when this change is deployed. Fresh builds include current content hashes; if a
later edit changes an asset, an old page kept open across deployments could
request its former hash after that file has left the new asset manifest. Retain
old hashes in future builds if supporting those long-lived pages is required.

Connect Workers Builds to this repository with these settings:

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Root directory | Repository root |
| Build command | `npm run build` |
| Deploy command | `npx wrangler deploy` |
| Node version | Read from `.node-version` |

Set the required secret for the selected newsletter transport before deployment.
This feature branch requires `MAILCHIMP_API_KEY`; see the activation steps below.
The lap-record editor also requires `LAP_RECORD_PASSWORD` and its `LAP_RECORDS`
KV binding; see Fastest-lap data below.
Cloudflare Builds runs `npm run build` once, then deploys `dist/` with Wrangler.
After an authenticated `npm ci`, `npm run deploy` builds and deploys manually.
For the complete site and API locally, run `npm run dev:worker`. Plain
`npm run dev` and `npm run preview` serve only the Vite frontend, so they show the
published lap fallback and cannot process signup submissions or lap-record edits.

## Optional Cloudflare Pages deployment

Connect this GitHub repository as a **Pages** project using Git integration.
The separate `wrangler.pages.jsonc` contains Pages settings. For Pages Git
integration, use the build command below to select it as the default config in
the isolated build checkout; the repository's default remains Workers.

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Framework preset | None |
| Root directory | Repository root |
| Build command | `cp wrangler.pages.jsonc wrangler.jsonc && npm ci && npm run build` |
| Build output directory | `dist` |
| Build environment variable | `SKIP_DEPENDENCY_INSTALL=1` |
| Node version | Read from `.node-version` |

Pages serves `contact.html` as `/contact`, and `404.html` handles unknown routes.
The `functions/` adapter runs the same newsletter API. For a manual Pages
deployment use `npm run deploy:pages`. Neither host uses an SPA catch-all or a
server process. No deployment or DNS change is performed by `npm run build`.

The two videos remain below Pages' 25 MiB per-file limit. If replacing either
with a larger video, reduce its size or host it separately.
The live lap-record editor and HTML rewriting described below target Workers.
The optional Pages setup serves the published fallback unless equivalent
lap-record routing and bindings are added for that host.

## Fastest-lap data

Open `https://fastlanekarting.co.uk/admin/lap-record` to update the live record.
Enter the driver name, lap time in seconds and editor password, then save.
Names may contain up to 80 characters; times must be greater than zero and less
than 600 seconds, with up to three decimal places. Saves are password-protected
and rate-limited. The editor confirmation means KV accepted the write; allow
at least 60 seconds, and possibly longer, for propagation to every location.

The Worker stores the record in the `LAP_RECORDS` KV namespace under the key
`current`. On `/layout`, it reads that record and uses `HTMLRewriter` to replace
the name and time in the page's initial HTML response. There is no browser JSON
request, Google Sheets polling or scheduled Sheets job. Only `/layout` becomes
dynamic public HTML; its images, fonts, CSS, JavaScript and video remain static
with their existing immutable URLs and Worker bypass.

Before deploying, provision a KV namespace and configure it as `LAP_RECORDS`,
then set the encrypted Worker secret `LAP_RECORD_PASSWORD` using Variables and
Secrets in the Cloudflare dashboard or `npx wrangler secret put
LAP_RECORD_PASSWORD`. Configure `LAP_RECORD_RATE_LIMITER` as declared in
`wrangler.jsonc`. Production and staging must use separate KV namespaces,
password secrets and rate-limit namespaces; add `--env staging` when setting
the staging secret. Feature-branch testing must not write to production KV.

The record can also be edited in Cloudflare's KV dashboard: select the correct
environment's namespace and update `current` with a JSON object containing
`name`, `lapTime` and `updatedAt`. Use a string such as `"26.024"` for `lapTime`
to retain decimal precision, and a valid ISO 8601 timestamp for `updatedAt`.
The same name and time limits apply to dashboard edits. Do not delete or recreate
the namespace during routine deployments: KV data persists when Worker code or
static assets are redeployed.

`src/static/fastest-lap.json` is the committed fallback, rendered into the static
layout HTML during the build and included in the Worker. If `current` has not
been saved, the published fallback is shown. If KV is unavailable or its stored
record is invalid, the Worker shows that fallback with a visible notice. The
name and lap time are available even with JavaScript disabled. Editing this
source file and deploying updates the fallback; it does not overwrite a valid
record already stored in KV. Builds validate the fallback and require no
Google Sheets access. The historical `update:fastest-lap` script remains a
manual source-snapshot helper and is not part of the live editor or build.

## Accessibility and loading checks

All public page templates declare their language, permit browser zoom and use a
main landmark with ordered headings. Interactive menu and video controls are
native buttons with accessible names; newsletter email entry has an explicit
label. Touch targets and small red links meet the audited size and contrast
requirements. Image dimensions reserve layout space.

The home video loads on request instead of downloading automatically. Its
responsive WebP poster selects one matching image for the viewport and pixel
density; the original video remains available with playback, mute and fullscreen
controls. The small heading font is embedded in the page styles so the fixed
navigation has its condensed lettering before first paint, without a font
request or a late swap moving page content. Responsive AVIF track
images and below-fold images reduce downloads. The track tour, map, timing
widgets and onboard video load when requested, with direct links available
without JavaScript. Original JPEGs remain available for sharing metadata and
existing URLs.

Run the build and tests before auditing the production homepage with Lighthouse:

```sh
npm test
npm run verify
npx lighthouse@13.5.0 https://fastlanekarting.co.uk/ --output=html --output-path=lighthouse-mobile.html
npx lighthouse@13.5.0 https://fastlanekarting.co.uk/ --preset=desktop --output=html --output-path=lighthouse-desktop.html
```

Use an installed Chrome/Chromium or set `CHROME_PATH`. Audit linked content pages
as well as the homepage. Lighthouse's diagnostic network graph and manual checks
are not failed automated audits. Keep third-party attribution visible: Google
tags and Facebook Pixel have their own script/cache/cookie findings. Do not
disable tracking or bypass audits to produce a misleading score. The lap editor
and newsletter handler are covered separately by the Worker tests.

## External integrations

Booking, race timing, maps and the track tour retain their existing providers.

## Social sharing previews

Page-specific Open Graph and Twitter titles/descriptions are derived from each
rendered page's title and description. Canonical URLs use the production apex
domain and slashless named routes; the shared 404 page remains `noindex` and does
not claim a canonical route. The layout's `socialImage` block supplies the default
image and can be overridden by an individual page. When enabled, Offers uses a
karting photo and the current campaign's name and expiry in its metadata.

Use root-relative source image paths in that block. The build fingerprints them
alongside other media, then emits absolute HTTPS image URLs on
`fastlanekarting.co.uk`. Images retain the immutable cache policy and bypass the
Worker. `npm run verify` checks required tags, canonical routes, image files and
the removal of the old image host. After an offer changes, ask Meta's Sharing
Debugger to scrape `https://fastlanekarting.co.uk/offers` again and inspect any
existing ad creative separately if it still shows old text.

## Newsletter delivery

The browser submits JSON to same-origin `POST /api/newsletter`. The Worker
accepts only a bounded email request, rejects cross-origin browser requests,
checks delivery status, and returns success only when the selected provider
accepts the request. Failed requests go to the existing `/error` page. The
recipient is server-controlled; a submitted `to` field cannot change it.

**Production remains on `legacy` until this feature branch is promoted.**
This branch configures direct Mailchimp signup instead. Cloudflare's sending domain and destination
are not verified yet, so the Worker temporarily submits to the existing AWS
service. That service retains its existing recipient and gateway throttling.
Configure the existing gateway API key as the Worker secret
`LEGACY_NEWSLETTER_API_KEY` with `npx wrangler secret put
LEGACY_NEWSLETTER_API_KEY`, or in the dashboard under Variables and Secrets.
For Pages, use the same named encrypted secret in the Pages project settings.
For local Worker development, place it in ignored `.dev.vars`. The browser
bundle and tracked configs contain neither that value nor AWS credentials.
This transitional deployment does not yet remove SES.

The native Cloudflare email handler is implemented and covered by mocked tests.
It sends a notification to `lewis@amp.studio`, matching the connected Gmail
account, with the existing subject and body format and the signup address as
Reply-To. It does not email the person signing up or send newsletter campaigns.

### Direct Mailchimp signup

The `mailchimp` transport adds a contact directly to Fast Lane Karting's Mailchimp
audience. It does not send a notification to the team, use AWS, or alter mail DNS.
Existing unsubscribed and bounced contacts are never resubscribed automatically.
An inactive contact or Mailchimp error returns an error instead of falsely
reporting a subscription. The browser never receives the Mailchimp API key;
Worker logs include neither the key nor submitted email addresses. Static
assets still bypass the Worker.

Verified against Phil's 10 October 2026 email and the read-only Marketing API on
11 October 2026:

| Setting | Value |
| --- | --- |
| Audience | Fast Lane Karting (`eeb6393074`) |
| Subscription method | `single`, matching the audience's disabled double opt-in |
| Required merge fields | None; the existing email-only form is sufficient |
| Worker secret | `MAILCHIMP_API_KEY`, dedicated key named Newsletter Sign-Up |
| Key expiry reported by Phil | 10 October 2027, 16:36 GMT+1 |

New contacts subscribe immediately. The optional `double` mode remains supported:
new contacts become `pending` and the site's `/confirm` page asks them to check
their inbox. Upserts send only `status_if_new`, so existing contacts retain their
subscription state. Provider responses request only `status` and are size-limited.

The `NEWSLETTER_RATE_LIMITER` binding permits ten validated signup attempts per
IP address per minute. These are Cloudflare's best-effort, per-location counters,
not a strict global quota. A blocked request returns 429 with `Retry-After: 60`;
a missing or failing binding fails closed without contacting Mailchimp.

### Staging and production activation

The named `staging` environment targets
`fast-lane-karting-mailchimp-staging`. Its workers.dev and preview URLs are disabled;
do not add a public route while it uses the live audience. The isolated backend
can hold the encrypted key without replacing the production Worker. For a full
authenticated staging deployment, run `npm run build`, then
`npx wrangler deploy --env staging`. Staging and production use separate rate-limit
namespaces. Mocked tests do not create contacts or send confirmation emails.

1. Store the key as the encrypted `MAILCHIMP_API_KEY` secret on the **production**
   `fast-lane-karting` Worker before merging. On an authenticated host use
   `npx wrangler secret put MAILCHIMP_API_KEY`, or use Variables and Secrets in
   the dashboard. For isolated staging, add `--env staging` to that command.
   Keep the value out of source, files, logs and browser code. The Worker derives
   the Mailchimp data center from the suffix of the key.
2. Merge the reviewed feature branch into `main`. Workers Builds then activates
   the configured Mailchimp transport, audience, single opt-in and limiter.
   Feature-branch pushes must not deploy the production Worker.
3. Submit one explicitly approved, controlled signup and verify its subscribed
   status in the audience. Confirm an already-unsubscribed contact is not
   resubscribed. Only after verification should the team stop forwarding signup
   notifications and retire the AWS secret/service. Retain the legacy secret
   until then for rollback.

For a Pages deployment, configure equivalent variables, the encrypted secret
and a `NEWSLETTER_RATE_LIMITER` binding in the Pages project before switching.

Mailchimp API failures return 502 from the Worker without sending anything to
AWS; the user sees the site's existing error page. The Mailchimp Marketing API
key can access the account, so keep it private and rotate it if exposed.

To finish the Cloudflare email cutover:

1. Activate the sending domain on Cloudflare DNS and onboard it to Email Service.
   Verify `lewis@amp.studio` as an Email Routing destination when using the
   verified-destination sending option.
2. Set `NEWSLETTER_FROM` to an address on that onboarded domain and add this
   binding to the deployment's Wrangler config:

   ```json
   "send_email": [{ "name": "EMAIL", "destination_address": "lewis@amp.studio" }]
   ```

3. Set `NEWSLETTER_TRANSPORT` to `cloudflare`, redeploy, and delete the
   `LEGACY_NEWSLETTER_API_KEY` secret. Add a Cloudflare rate-limiting rule
   for `POST /api/newsletter` before removing the legacy gateway's protection.
4. Submit one controlled signup and confirm the notification reaches Gmail.

Native email errors return an error response; they never retry through AWS.
Keep the optional Pages config in sync if switching hosting targets.
