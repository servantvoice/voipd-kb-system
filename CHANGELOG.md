# Changelog

All notable changes to the `voipd-kb-system` monorepo are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions are date-based (`YYYY-MM-DD`) since the system is deployed continuously rather than versioned releases.

## [Unreleased]

### Added
- **`npm run export:crawl` (`scripts/export-crawl.ts`).** Downloads one crawl (latest by default, or `--date`) from `crawls/{date}/` through the Cloudflare R2 REST API and writes two zips to `./exports`: the raw objects plus `_manifest.json`, and a copy run through `stripPageChrome` with upstream names and links left intact, for feeding the upstream docs to a review agent. Skips pages the crawler captured behind a login wall and warns when the crawl was incremental. Needs `CLOUDFLARE_API_TOKEN` with Workers R2 Storage Read, `CF_ACCOUNT_ID` and `R2_BUCKET`; runs on Node's native TypeScript support with no extra dependencies.

## [2026-05-29]

### Added
- **Manifest collapse guards (`isManifestCollapse` in `shared/config.ts`, `MANIFEST_FLOOR = 50` / `MANIFEST_COLLAPSE_RATIO = 0.5`).** Three independent layers stop a degenerate crawl from publishing a near-empty site over a healthy one: (1) the crawl worker skips the pipeline notify and sends a failure email when pages crawled collapse versus the live `_site-manifest.json` count; (2) the pipeline worker refuses to overwrite a healthy manifest with a near-empty one — it leaves the live site untouched, skips the Pages rebuild and image sync, and sends an abort email; (3) the pipeline backs up the current `_site-manifest.json` and `_search-index.json` to `processed/_backups/{date}/` before each overwrite, since R2 has no object versioning. A run only counts as collapsed when there is a prior baseline worth protecting, so a fresh run with no history — and recovery from an already-empty manifest — still proceed.

### Fixed
- **A failed crawl could blank both KBs.** On 2026-05-24, Browser Rendering returned empty markdown for 511 of 512 sitemap URLs; the only page written was the site root, which the pipeline filters out. With no guard, the pipeline rebuilt the site manifest from ~0 articles and overwrote `processed/_site-manifest.json` and `_search-index.json` with `[]`, taking both the public and internal KBs dark — while still sending a "Refresh Complete" email (with zero counts) because nothing errored. Both sites read that single manifest, so both went empty. Recovered by rebuilding the aggregates from the surviving per-article `processed/<slug>/_meta.json` files (the pipeline never deletes per-article content, and each `_meta.json` retains its correct status); prevented going forward by the manifest collapse guards above.

## [2026-05-11]

### Added
- **Review queue "Approve as Internal/Public" button.** `/.admin/review` now renders a second approval button next to the existing one that flips visibility as part of approval, so admins can internalize a newly-discovered public article without first opening the metadata editor. `handlePostApproveReview` accepts an optional `{ category }` JSON body to drive the override.
- **"Needs Review" nav item for admins.** Top-nav now exposes the crawl-discovery review queue directly alongside the existing editor-submission queue. The two queues serve different purposes, so they remain separate pages: "Needs Review" (`/.admin/review`) for newly-crawled articles, "Pending Updates" (`/.admin/pending`, renamed from "Pending Review") for editor-submitted edits. Editor role only sees Pending Updates since /review requires admin.

### Fixed
- Slugs containing `/` (e.g. `hosted-voice/professional-services-migration-projects`) broke the review-queue links to Edit Metadata and Edit Content. The queue UI URL-encoded the slash to `%2F`, but the GET handlers for `/.admin/override/`, `/.admin/edit-meta/`, and the matching `/api/admin/override/` (POST/DELETE) and `/api/admin/custom/` (POST) routes did a plain `path.replace()` without `decodeURIComponent`, so R2 lookups ran against literal `%2F` keys and returned not-found / empty forms. All five routes now decode before looking up the article.
- Breadcrumb links to category pages broke for category names containing `&` (and any other characters `urlize` mangles). `public-kb/layouts/partials/breadcrumbs.html` now resolves each category through `site.GetPage` and uses its real `RelPermalink`, falling back to plain unlinked text when no category page exists, instead of constructing the href with `urlize`.

## [2026-04-30]

### Added
- **Vendor email/domain swaps in `transformMarkdown`.** `support@oit.co` is replaced with the bare word `support`; standalone `oit.co` and `oitvoip.com` mentions are rewritten to `BRAND_DOMAIN` (new env var on the pipeline worker). Order matters: the email rule runs before the domain rule so the email's domain isn't rewritten before the email pattern can match.
- `BRAND_DOMAIN` env var added to `SystemConfig` (`shared/config.ts`), `.env.private`, `workers/pipeline/.dev.vars{,.example}`, and `scripts/setup-env.sh` distribution.
- **Client-side search page (`public-kb/layouts/_default/search.html`).** `/search/` loads `_search-index.json` and filters by title and excerpt in the browser, rendering links to matching articles. The 404 page already linked here; the 404 copy was also reworded to point users at search/support.

### Fixed
- `workers/internal/src/admin.ts` `handlePostOverride` (override editor save) now (1) writes `processed/{slug}/_meta.json` in addition to `index.md`, (2) calls `updateSiteManifest` so Hugo's `category === "public"` filter sees the new state, and (3) fires `PAGES_DEPLOY_HOOK` whenever the article was or is public — covering public→internal transitions where the public site needs to drop the article. Previously, saving an override never triggered a Pages rebuild and never updated the manifest, so category changes silently stayed visible on the public site until the next weekly pipeline run.
- `handlePostOverride` and `handlePostEditMeta` now derive `wasPublic` from the live site manifest instead of `existingMeta.category`. Loading from `overrides/_meta.json` could be stale if a prior broken save corrupted that file without updating the manifest; reading the manifest is the right "what does the public site actually see today" signal so recovery saves still trigger the rebuild.
- `public-kb/scripts/fetch-content.ts` now wipes `content/articles/` before writing. CF Pages preserves gitignored directories as a build cache between deployments, so articles whose category flipped public→internal (or were deleted) would otherwise be carried over from a prior build's cached files and silently rebuilt by Hugo into the new deployment, even though the manifest correctly excluded them.
- New `public-kb/static/_headers` sets `Cache-Control: max-age=3600, s-maxage=3600` (1 hour) for HTML pages. Default CF Pages edge TTL was effectively 7 days (`s-maxage=604800`) on the public KB (`KB_DOMAIN`), which meant removed/internalized articles could continue serving for up to a week after deploy without a manual purge. CSS/JS keep a 1-day TTL.
- New `public-kb/layouts/404.html` so Hugo emits a real `404.html` in the build output. Without it, CF Pages was serving `index.html` (the homepage) with HTTP 200 for any unknown path — a soft-404 that confused both users and tooling (Cloudflare cache happily stored homepage HTML at deleted-article URLs, and removed articles appeared to "still work"). With the layout in place, missing paths return HTTP 404 from CF Pages.
- New `public-kb/static/_redirects` to drop the cloudieai article URL to a homepage redirect while its CF Pages cache entry serves out its original 7-day TTL. Standard zone-level purges (Custom Purge by URL, Purge Everything) don't reach the Pages-platform cache layer; redirects bypass that cache. Remove the rule once the entry expires or if the article is later re-published.

## [2026-04-19]

### Added
- **Review gate for newly-discovered crawl articles.** The pipeline compares each run's slugs against the previous `processed/_site-manifest.json` and marks unknown ones `status: "pending-review"` with a `firstSeen` date. Hugo fetch filters them out of the public build; internal KB shows a "Needs Review" banner with inline Approve button. New `/.admin/review` admin page groups pending items by category with Approve / Edit Metadata / Edit Content actions.
- `ArticleMeta.status` (`"pending-review" | "approved"`) and `ArticleMeta.firstSeen` in `shared/types.ts`. Override `_meta.json` may carry `status` so admin approvals persist across pipeline runs.
- **Failure notification emails.** Both crawl and pipeline workflow `run()` methods are wrapped in try/catch. On failure they send a one-shot email with the error stack before re-throwing. Crawl calls `POST /notify` on the pipeline worker via service binding (no new secrets on the crawl worker).
- `shared/email.ts` centralizes Postmark / Resend dispatch so both workers reuse one implementation.
- Pipeline notification email now reports pending-review count, lists newly-pending slugs (up to 20), and links to the internal KB review queue.
- `scripts/regenerate-starter.sh` rebuilds `category-overrides-starter.json` from the live R2 site manifest in a single network call. Meant for re-baselining the fresh-onboarding starter JSON, not a deploy step.

### Changed
- Regenerated `scripts/category-overrides-starter.json` (504 entries) from live R2. Previous starter had stale entries (e.g. `talent-lms-course-requirements` marked public) that would have silently reverted admin overrides if the apply script was ever re-run.
- `scripts/apply-category-overrides.sh` now refuses to run against a populated deployment without `--force`, and the header explicitly warns it is fresh-onboarding priming only.

### Fixed
- `workers/internal/src/admin.ts` `handlePostOverride` (content editor) no longer wipes `displayCategory`, `breadcrumb`, `sourceUrl`, `lastCrawled`, or `status` from `_meta.json` when saving. Previously, using the content editor after setting custom metadata via the metadata editor reverted the metadata on the next pipeline run.
- `handlePostEditMeta` and `handlePostOverride` both now set `status: "approved"` on save — explicit admin action = approval.
- `scripts/apply-category-overrides.sh` and `scripts/regenerate-starter.sh` use macOS-compatible `mktemp -t` templates; the previous `mktemp /tmp/foo-XXXXXX.json` pattern returned the literal path on macOS and caused "File exists" errors on repeat runs.
- Crawl workflow `runInner()` defaults `event.payload` to `{}` so manual `wrangler workflows trigger` (which passes no params) doesn't NPE on `params.url`.

## [2026-04-07]

### Added
- **Callout styling for Scope / Requirements / Troubleshooting sections.** `wrapCallouts()` in `shared/transforms.ts` wraps those headings in `<div class="callout callout-{scope,req,warn}">` blocks; matching CSS in Hugo and internal worker templates (rounded borders, colored backgrounds).
- `scripts/category-overrides-starter.json` and `scripts/apply-category-overrides.sh` for priming overrides on a fresh deployment.
- `CRAWL_PAGE_LIMIT` and `CRAWL_MAX_AGE_SECONDS` env vars for crawl worker tuning; pipeline detects and warns on crawl truncation in manifest and notification email.
- `ROADMAP.md` capturing open content-review items, feature ideas, and a running changelog of completed pipeline fixes.

### Changed
- **Crawl worker restructured to a single 6-step workflow.** Previously batched URLs in groups of 50 with separate `step.do()` loops per batch, hitting CF Workflows' ~512 step limit at 438+ steps. Now uses a single CF Browser Rendering `/crawl` job with `source: "sitemaps"` (up to 100k pages per job). Total runtime cut from 30–60 min to ~5 min.
- **Pipeline image sync flow is now fire-and-forget.** Pipeline no longer blocks for up to 2 min on the image sync HTTP response. It triggers sync, then reads sync stats from the R2 log file in a separate `notify-email` step (3 min initial wait + up to 3×1 min retries). Images worker always writes a result log to R2 (not only on failure) so pipeline can reliably read stats.
- Slug display-name humanization (`OneBill`, `SNAPbuilder`, `TeamMate`, `UC`, `VoIPMonitor`, `CDRs`, `NDP`, `SIP`, `PBX`, `mFax`, `Hardware & Software`, `Caller ID`, `API`, `Local & Toll Free Porting`) applied in internal and public breadcrumb builders for consistency.

### Fixed
- **Image sync reverse-mapping for helpjuice.** `imgdocs/helpjuice_production/...` URLs were being mapped back to `cdn.elev.io` (the primary source) instead of `static.helpjuice.com` because both sources had empty `pathPrefix`. Added optional `pathSignature` field to `ImageSource`; helpjuice paths are now disambiguated by the `helpjuice_production` signature. Resolved ~568 403 failures per sync.
- **Image sync missing slash separator for clickup URLs.** Reverse-mapped URLs like `t24555569.p.clickup-attachments.comt24555569/...` (malformed — missing `/`) now reconstruct correctly.
- **Feedback-footer stripping in crawled markdown** (`shared/strip-chrome.ts`). Upstream feedback blocks no longer bleed into article content.
- Branding transforms made safer — narrower regex anchors to avoid rewriting partial matches inside URLs or code spans.

## [2026-04-06] — Initial Release

First deployment of the Cloudflare-Workers-based KB system. Supersedes the previous n8n-based pipeline.

### Added
- **Monorepo layout** under `voipd-kb-system/` with 4 Cloudflare Workers (`crawl`, `pipeline`, `internal`, `images`), a Hugo public site (`public-kb/`), and shared TypeScript code (`shared/`).
- **Crawl worker** — weekly `0 2 * * SUN` UTC cron triggers a workflow that fetches the sitemap, submits a CF Browser Rendering batch crawl, polls for completion, and writes raw markdown to `crawls/{date}/{path}/index.md`. Webhook-triggers the pipeline on completion via service binding.
- **Pipeline worker** — strips page chrome, applies branding transforms, categorizes URLs as `public | internal | excluded` from hardcoded pattern lists (`shared/categorization.ts`), merges admin overrides from `overrides/`, writes `processed/{path}/{index.md, _meta.json}` and the aggregate `processed/{_site-manifest.json, _search-index.json}`. Fires the CF Pages deploy hook and the images worker. Sends a completion email via Postmark or Resend.
- **Internal worker** — serves `staffdocs.*` behind Cloudflare Access (Entra ID SSO). Renders all articles (public + internal), provides an admin UI for override content, override metadata, custom articles, editor-submission approval queue, and delete flows. Admin writes go to `overrides/` and `custom-articles/`; editor writes go to `editorial/pending/` for review.
- **Images worker** — mirrors image assets from upstream CDNs (elev.io, helpjuice, clickup, imgur, etc.) to R2 under `images/`, rewriting article image links to the local CDN.
- **Hugo public site (`public-kb/`)** — fetches public articles from R2 at build time via `scripts/fetch-content.ts`, generates static site. All branding parameterized via `HUGO_PARAMS_*` env vars. Deployed to CF Pages with auto-rebuild via deploy hook.
- **Shared code (`shared/`)** — `config.ts` (SystemConfig + R2 prefixes), `branding.ts` (BrandingConfig with env-driven names), `categorization.ts` (URL categorization rules), `transforms.ts` (branding / URL / link rewriting + `wrapCallouts`), `strip-chrome.ts` (crawl chrome removal), `types.ts` (ArticleMeta, CrawlWebhookPayload, etc.).
- **Deployment automation** — `scripts/setup-env.sh` interactively creates `.dev.vars` files from examples; `scripts/push-vars.sh` pushes env vars and secrets to CF via `wrangler secret bulk`. `docs/deployment-guide.md` walks through fork → deploy from scratch.
- **White-labeling** — every brand-specific value (`BRAND_NAME`, `CONNECT_NAME`, `CONNECT_DESKTOP_NAME`, `SITE_TITLE`, `KB_DOMAIN`, `INTERNAL_KB_DOMAIN`, `IMAGE_DOMAIN`, `MANAGER_PORTAL_URL`, `SOURCE_IMAGE_CDN`) lives in env vars or `.dev.vars`; none committed to code.
- **Service binding** from crawl → pipeline (lower latency than HTTP, same-account); `PIPELINE_URL` HTTP fallback documented.
- **Email notifications** via Postmark (`POSTMARK_API_TOKEN`, `POSTMARK_MESSAGE_STREAM`) or Resend (`RESEND_API_KEY`) — pick one.

### Fixed
- **Image URL corruption in crawled markdown.** CF Browser Rendering wrapped images in `_` emphasis (`_![](url)_`), consuming underscores from URL hashes. Crawl worker now strips `_` emphasis wrapping from images before writing to R2.
- **"Manager Portal" link injection** — transform rule links bare "Manager Portal" text in article content to the `MANAGER_PORTAL_URL`.
- **CF email-obfuscation artifacts** (`[email protected]`, `cdn-cgi/l/email-protection` links) — linked variants rewrite to "*[see original article for email address](sourceUrl)*"; bare text variants rewrite to "*(email address — see original article)*".
- **Voicemail category page** — Hugo template fixed to use `.Page.RelPermalink`; `transcriptio → transcription` typo corrected in `shared/categorization.ts`.
- **Blank article `voicemail/enable-voicemail-transcription`** — `shared/strip-chrome.ts` updated to detect `[+ More](#)` as the nav-end marker and accept bold text / any heading level as the content-start marker (the article starts with `**bold**` text, not a heading).
- URL cruft stripping in `shared/transforms.ts` (`?from_search`, `/version/1`, `?kb_language`, etc.).

### Removed
- n8n webhook configuration from the crawl worker (`N8N_WEBHOOK_URL` env var) — replaced by the pipeline service binding.
