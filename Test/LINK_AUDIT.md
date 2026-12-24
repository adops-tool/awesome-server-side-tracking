# Link Audit Notes

- **Audit date:** 2026-12-24
- **Scope:** all 185 external URLs in `README.md` (119 GitHub URLs, 66 other URLs)
- **Decision rule:** remove a link only when it is 100% confirmed dead (HTTP 404 / NXDOMAIN). Anything with ambiguous or incomplete verification stays in the list and is documented below.

## Method

- **GitHub URLs:** GitHub REST API (`repos/<owner>/<repo>` and `contents` for file/tree paths) plus HTTP requests with redirects followed on `github.com`.
- **Other URLs:** full page fetch and DNS resolution; ambiguous failures cross-checked with web search and archive/index signals.

## Summary

No links were removed in this pass. All 185 URLs resolve at the DNS level and all GitHub targets return HTTP 200. The entries below remain in `README.md` but have caveats worth reviewing manually.

### 1. Failed automated open checks (kept — not 100% confirmed dead)

| README line | Link | Observed result | Why kept |
| --- | --- | --- | --- |
| 45 | https://tagmux.com/ | Automated page fetch fails consistently; DNS resolves via Cloudflare. A third-party review of PR #3 reported HTTP 404 for this URL. | Conflicting signals: search index still contains the full homepage ("Tagmux — Open-Source Server-Side Tag Management") and blog pages, and related pages on `app.tagmux.com` exist. Not proven dead, so kept — verify in a browser. Questionable reputation / stability. |
| 431 | https://www.reddit.com/r/GoogleAnalytics/ | HTTP 403 to the automated fetcher. | Reddit blocks non-browser clients; the subreddit is active and indexed elsewhere. Not a broken link. |
| 433 | https://www.reddit.com/r/analytics/ | HTTP 403 to the automated fetcher. | Same bot protection as above; community is active and indexed elsewhere. |
| 9 | https://awesome.re/badge.svg | Page fetcher returns HTTP 500. | SVG image asset, not an HTML page; the parent site https://awesome.re loads normally. |
| 10 | https://img.shields.io/badge/PRs-welcome-brightgreen.svg | Page fetcher returns HTTP 500. | SVG badge from Shields.io; fetcher cannot parse SVG responses. |
| 11 | https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg | Page fetcher returns HTTP 500. | Same SVG badge rendering limitation. |
| 451 | https://img.shields.io/badge/CC0-1.0-lightgrey?style=flat-square | Page fetcher returns HTTP 500. | Same SVG badge rendering limitation. |

### 2. Redirects and destination changes (working, but note the change)

| README line | Link in README | Resolves to | Note |
| --- | --- | --- | --- |
| 199 | https://segment.com/docs/connections/sources/ | https://www.twilio.com/docs/segment/connections/sources | Segment documentation is now served on Twilio's domain after the acquisition. |
| 435 | https://discourse.snowplow.io/ | https://support.snowplow.io/ | The old Discourse forum is being retired; the destination labels community as "Soon" and currently serves a help center. |
| 263 | https://github.com/facebook/facebook-nodejs-business-sdk | https://github.com/meta/facebook-nodejs-business-sdk | GitHub organization rename; old URL redirects with HTTP 200. |
| 265 | https://github.com/facebook/facebook-python-business-sdk | https://github.com/meta/facebook-python-business-sdk | Same organization rename; redirect works. |
| 419 | https://www.rfc-editor.org/rfc/rfc6265 | https://www.rfc-editor.org/info/rfc6265/ | Redirects to the canonical RFC info page. |
| 183 | https://tagmanager.google.com/gallery/ | https://tagmanager.google.com/gallery/#/?page=1 | Adds a hash route; page loads normally. |

### 3. Repository and resource quality caveats (links resolve)

| README line | Link | Caveat |
| --- | --- | --- |
| 55 | https://github.com/analytics-debugger/tagpiper | Repository returns HTTP 200 but contains only `README.md`; no source code or published releases yet. The README describes self-hosting software that is not released, so the resource quality is questionable. |
| 63 | https://github.com/scale8/scale8-tag-manager-and-analytics | Repository is archived (already labeled "(archived)" in the list). |
| 153 | https://github.com/facebookincubator/ConversionsAPI-Client-for-GoogleTagManager | Repository is archived (already labeled "(archived)" in the list). |
| 429 | https://join.measure.chat/ | Resolves to a Google Form for requesting a #Measure Slack invitation; access is manually moderated rather than instant. |

### 4. Confirmed-dead links removed in the previous pass (reference)

| Removed link | Reason |
| --- | --- |
| https://github.com/addingwell/meta-conversion-api-tag | HTTP 404; repository appears renamed to `addingwell/meta-capi-tag` |
| https://github.com/addingwell/pinterest-conversion-api-tag | HTTP 404; repository appears renamed to `addingwell/pinterest-capi-tag` |
| https://www.simonahava.com/ | DNS NXDOMAIN; the author's site is `https://www.simoahava.com/` |

## Recommendation

Recheck https://tagmux.com/ and https://discourse.snowplow.io/ in a regular browser. If `tagmux.com` returns 404 there, replace or remove the Tagmux entry; if the Snowplow Discourse community is no longer available, point the entry at https://support.snowplow.io/ or remove it.
