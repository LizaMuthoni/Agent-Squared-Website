# AgentSq marketing site

The public website for AgentSq (agentsq.co): a static site built on the Base44 design (https://agent-squared-hub.base44.app/). The home page, menu and footer follow Josh's website copy (Nov 2026): the menu is Sign in · Request access (the logo goes home), and the footer is AgentSq · Home · Sign in · Request access.

The client app, sign-in and backend API live in the AI-Visibility-Dashboard repo (app.agentsq.co). This site calls that app for three things only: study requests, access requests and sign-in.

## What's here

```
site/
  index.html              Home (Josh's copy)
  request-access/         The Request access form
  signin/                 Forwards to the app's sign-in page
  404.html                Shown for any unknown address (wrangler.jsonc: not_found_handling); absolute paths
  index.md                The home page in Markdown, for agents   } keep in step with index.html: same
  llms.txt                Plain-text summary for agents (llmstxt.org) } words, no new claims (TL-24)
  icon.svg
  og-image.png            The image shown when a link to the site is shared (1200x630)
  robots.txt, sitemap.xml For search engines; the sitemap lists the pages in the menu
  assets/
    agent-squared.css     Base44's compiled Tailwind styles (generated, don't edit by hand)
    site-header.css       The nav bar, with the design-token colours
    harness.css           The Claude Code session replay on the home page (TL-21)
    agent-squared.js      Radar reveal and parallax, View-as switch, FAQ accordion, mobile menu,
                          study and request-access forms, app links
docs/
  DESIGN-TOKENS.md        Colours, fonts and sizes
  og-image.svg            Source of site/og-image.png
worker/index.js           Cloudflare Worker entry: serves site/, redirects agentsquared.co and the removed pages, routes /api/request-access
functions/api/            request-access.js: the site's own Request access handler (emails the team through Resend)
wrangler.jsonc            Worker config (name, entry point, assets, observability)
```

## Search and link previews

For agents (TL-24): `llms.txt` and `index.md` repeat the home page's own words, the home page carries structured data (Organization, WebSite and the FAQ, word for word), and `robots.txt` points agents to both files. When the home page copy changes, update `index.md`, `llms.txt` and the FAQ structured data with it.


Every page has a canonical URL, Open Graph tags and a Twitter card pointing at `https://agentsq.co`. These are the only absolute URLs in the site, so a staging copy shares links to production. `signin/` is marked `noindex` because it only forwards to the app. To change the share image, edit `docs/og-image.svg` and run `rsvg-convert -w 1200 -h 630 docs/og-image.svg -o site/og-image.png`.

All paths are relative, so the site works from a domain root, a sub-folder, or opened straight from disk. There is no build step.

## Run it

```bash
cd site
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Talking to the app

- **The app address** defaults to `https://app.agentsq.co`.
  - A page can set its own with `<meta name="agentsq-api" content="https://...">`, for example for a staging app.
  - On localhost, `?api=http://localhost:3100` points the page at a local app.
- **The Request access form** (`request-access/`) posts to the app's `POST /api/public/access-request`. The app only accepts requests from agentsq.co, www.agentsq.co and localhost, unless its `PUBLIC_SITE_ORIGINS` setting says otherwise. The request is stored and emailed to the team; accounts are still set up by the team. Every page links to it from the header, the mobile menu and the footer.
- **Log in** links go straight to the app's `/signin`. The old `signin/` page forwards there and keeps a `?next=` path.

**Release the app before the site.** The Request access form needs the app's `/api/public/access-request` and its `access_requests` table.

## Hosting

The site is served by a Cloudflare Worker with static assets (`wrangler.jsonc`, `worker/index.js`), brought in from `main`. Deploy with `npx wrangler deploy`, or push to `main` if Cloudflare builds from this repo. The workers.dev address is off (`workers_dev: false`), and `keep_vars: true` stops deploys from deleting variables set in the Cloudflare dashboard.

Two things here don't match the pages yet, and need settling before staging is released:

- **Domain.** The Worker treats `www.agentsquared.co` as the main address and redirects `agentsquared.co` to it, while the pages' canonical and share tags use `agentsq.co` (TL-04, TL-14).
- **Request access.** The Worker still routes `/api/request-access` to `functions/api/request-access.js`, which only emails the team (it needs `RESEND_API_KEY`, and optionally `RESEND_FROM` and `ACCESS_REQUEST_TO`). The form on these pages posts to the app's `/api/public/access-request` instead, which stores the request so the team can invite the client from the admin pages (J-05, J-07). Once that's agreed, the site's own handler can go.

## Removed pages

Method, Sample report and the Study form were removed in J-02 (Tal's go-ahead, 7 Dec); the Worker sends their old URLs to the home page. They remain in git history. "Get a sample report" now opens the app's Request access page with the sample report box ticked.

The home page's one figure ("considered in 71% of video API sessions, and planned to install it in none") is labelled as an early test until a measured install figure replaces it (J-01, J-11, J-12).

## History

Earlier versions of this repo held a compiled Next.js export (`site/next/`), a radar layer appended to it (`radar-layer/`, `tools/build.py`) and its data file (`data/study.json`). The Base44 port replaced all of that. They were removed in T-22 and remain in git history.
