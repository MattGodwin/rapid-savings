<div align="center">

# Rapid Savings

**A community deals platform for UK shoppers, built and run in production by one developer.**

[**rapidsavings.co.uk**](https://rapidsavings.co.uk) · [Deals](https://rapidsavings.co.uk) · [Voucher codes](https://rapidsavings.co.uk/voucher-codes) · [Blog](https://rapidsavings.co.uk/blog) · [How the blog is written](https://rapidsavings.co.uk/blog/how-we-write)

![Next.js 16](https://img.shields.io/badge/Next.js-16-000?logo=nextdotjs)
![React 19](https://img.shields.io/badge/React-19-149eca?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-SQLite-2d3748?logo=prisma)
![Tailwind CSS v4](https://img.shields.io/badge/Tailwind-v4-38bdf8?logo=tailwindcss&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude-API-d97757?logo=anthropic&logoColor=white)

</div>

> The source code is private because this is a live commercial site. This repository is a write-up
> of what the project does and the engineering decisions behind it. I'm happy to walk through the
> code itself in an interview.

![Rapid Savings home page: the vote-ranked deal feed with voucher codes and categories in the sidebar](screenshots/home.png)

## What it is

Members post deals they've found, the community votes them up or down, and the best ones rise to the
top of the feed. Around that core loop sit voucher codes, retailer and category landing pages, deal
alerts with web push, reputation and badges, a weekly email digest, an automated deal importer, and
a blog written by an AI pipeline that has to cite a source for every fact before it can publish.

| | |
|---|---|
| **Codebase** | ~46,000 lines of TypeScript across 319 files |
| **Surface** | 57 pages, 99 API route handlers, 34 Prisma models, 45 migrations |
| **Tests** | ~1,280 test cases (Vitest unit and integration suites plus `node:test`) |
| **History** | 375 commits since June 2026, deployed continuously to production |

## Screenshots

| Deal page (dark theme) | Voucher codes |
|---|---|
| ![Deal page in dark mode with price, vote control and "Still working?" check](screenshots/deal-dark.png) | ![Voucher code directory](screenshots/voucher-codes.png) |
| **Retailer landing page** | **Blog post with fact-check date** |
| ![Amazon retailer landing page](screenshots/retailer.png) | ![AI-written blog post showing its fact-checked date and contents](screenshots/blog-post.png) |

<p align="center">
  <img src="screenshots/mobile-home.png" width="260" alt="Home feed on a phone">
  &nbsp;&nbsp;
  <img src="screenshots/mobile-deal.png" width="260" alt="Deal page on a phone">
  &nbsp;&nbsp;
  <img src="screenshots/home-dark.png" width="440" alt="Home feed in dark mode">
</p>

## Architecture

```mermaid
flowchart LR
    subgraph Client
        B[Browser / installed PWA]
    end
    subgraph Edge
        CF[Cloudflare] --> NX[nginx]
    end
    subgraph VM["Ubuntu VM (PM2)"]
        MW[Middleware<br/>auth gate + visitor cookie]
        APP[Next.js 16 App Router<br/>Server Components + route handlers]
        DB[(SQLite via Prisma)]
        IMG[(Local image store<br/>sharp → AVIF/WebP)]
        CRON[system crontab] -->|signed requests| APP
    end
    B --> CF
    NX --> MW --> APP
    APP --> DB
    APP --> IMG
    APP -->|blog pipeline, copy assist| CL[Claude API]
    APP -->|email| RS[Resend]
    APP -->|push| WP[Web Push / VAPID]
    APP -->|SSRF-safe fetch| RT[Retailer sites]
    GH[GitHub Actions] -->|CI then SSH deploy| VM
```

| Area | Choice | Why |
|---|---|---|
| Framework | **Next.js 16** App Router, React 19 Server Components | Most pages are read-heavy and SEO-critical, so they render on the server with almost no client JavaScript. Interactive pieces (voting, comments, alerts) are small client islands. |
| Data | **SQLite + Prisma** | One box, one writer, reads dominate. SQLite removes a network hop and a whole service to operate, and Prisma migrations keep the schema versioned. Integration tests build a real database from the same migrations. |
| Auth | **NextAuth v5** (credentials + Google OAuth) | Email verification, password reset, role-based admin access enforced in middleware and again in each admin route. |
| Styling | **Tailwind CSS v4** | Design tokens in CSS variables give a full light and dark theme from one set of components. |
| AI | **Anthropic Claude** | A multi-stage blog pipeline with separate writer and checker models, plus admin copy assist. |
| Hosting | **Self-hosted VM**, PM2, nginx, Cloudflare | Predictable cost, full control of crons, images and the database file. Separate dev and prod environments run on the same box. |
| Delivery | **GitHub Actions** | Type-check, lint and the full test suite gate every deploy. |

## Engineering highlights

### 1. An AI blog pipeline that can't publish what it can't source

Every day a pipeline plans a post, researches it, writes it, checks it and either publishes it or
holds it for a human. The problem it solves is that a language model will produce confident,
plausible, wrong facts, and a deals site that publishes them loses trust fast.

- **Research produces a fact sheet, and nothing outside it may be stated.** Claude searches the web
  and returns facts, each with a source URL and a verbatim quote. The server then fetches that page
  itself and drops any fact whose quote isn't actually on it. Sources must come from an allowlist of
  reputable domains.
- **First-party evidence.** Figures about the site itself, such as how many deals a retailer had this
  month or the best-voted deal of the week, are computed from the database and handed to the writer
  as citable facts with IDs (`[D3]`). The writer may only quote numbers that appear in a fact.
- **An independent checker.** A second model with a different prompt reads the draft against the
  fact sheet and marks every specific claim *supported*, *unsupported* or *contradicted*.
- **Deterministic lint.** No model is involved, so these checks are cheap, repeatable and impossible
  to talk round: unsourced figures, broken links, banned filler phrases, invented first-hand
  experience, and structural rules for each post type.
- **Repair, then gate.** Failing drafts get one targeted repair pass. Anything that still fails a
  hard check is held, and the admin is emailed the reasons.
- **Crash-safe stages.** Each stage writes its output to a `BlogRun` row before the next begins, so a
  deploy or process restart resumes from the last finished stage instead of paying for research
  twice or publishing twice. A short lease stops the cron and a manual "run now" from working on the
  same run.
- **A feedback loop.** Google Search Console clicks, impressions and positions are imported per post
  per day (service-account JWT signed with `node:crypto`, no Google SDK), so the planner can refresh
  posts that are close to page one or slipping.
- An offline evaluation script (`npm run blog:eval`) scores the pipeline against a fixed set of
  topics, so prompt changes can be compared rather than guessed at.

The public side of this is the [How we write our guides](https://rapidsavings.co.uk/blog/how-we-write)
page, and each post shows the date it was fact-checked and the sources it used.

### 2. Click fraud: from header heuristics to proof of visit

Outbound "Get this deal" clicks go through `/go/[type]/[id]`, which records the click and applies
affiliate tags. In August 2026 a proxy pool started generating thousands of fake clicks.

The first defences were header heuristics: a broad crawler user-agent list, a "URL in the UA" rule
that catches unlisted crawlers, and checks on browser-controlled `Sec-Fetch-*` headers, which
`fetch()` scripts can't forge. Each one worked for a few hours. Within hours of checks on
`Sec-Fetch-User`, `Sec-CH-UA`, `Accept` and `Accept-Language` shipping, every fake click carried all
four, correctly formed.

The data showed what the attack *couldn't* do. Of 143 addresses whose clicks still got through, 142
had never requested a single page. They forged a Referer for a page they had never loaded. So the
fix stopped trusting what a request says about itself and asked for evidence:

- Middleware issues a **signed, HttpOnly proof-of-visit cookie** on any rendered page. `/go/` is
  deliberately excluded, so a client that jumps straight there has nothing to present.
- Clicks are **rate-limited per visitor ID** rather than per IP, which makes rotating addresses
  pointless.
- The cookie holds no personal data and has no cross-site scope. It is built on **Web Crypto** so the
  same module runs in middleware, which issues it, and in the route handler, which checks it.
- The bot heuristics live in a **pure, dependency-free module** shared by the live route and an
  offline reclassification script, so historical data is re-scored with exactly the same rules.

### 3. SSRF-hardened fetching

Members can submit deal URLs and image URLs that the server fetches. `safeFetch` (built on `undici`):

- resolves the host and rejects loopback, private, link-local and CGNAT ranges, for IPv4 and IPv6;
- follows redirects **manually**, re-validating every hop, so `amzn.to` short links work but can't
  bounce a request onto an internal address;
- re-checks the address **at connect time inside a custom socket factory**, which closes the
  DNS-rebinding gap between the pre-flight lookup and the connection. This was an accepted risk
  while only admins could trigger fetches, and was fixed when member-submitted image ingestion made
  the input untrusted.

### 4. Image pipeline

Retailer CDNs often hotlink-block server-side fetches, which had forced deal cards to skip
`next/image` optimisation: a 590 KB JPEG was being downloaded to fill a 96 px thumbnail. Now artwork
is fetched once through `safeFetch`, size-capped, re-encoded with **sharp**, content-addressed by
hash, and served from a local store outside the repo at `/i/<key>`. `next/image` can then resize it
and serve AVIF or WebP, and images no longer disappear when a retailer rotates its URLs.

### 5. A pluggable deal importer with a clear ethical line

An importer draws deals from several retailer sources (Amazon, Joybuy, Steam, LEGO, Dunelm, and
Shopify stores) through one `DealSource` interface. Adding a retailer means adding one module.
Nothing in the importer changes. Each source returns a stable per-product identity (an ASIN, a
Steam app ID, a Shopify variant ID) that decides "have we posted this already" ahead of any title
comparison. A categoriser weighs the retailer's own taxonomy alongside the title, replacing a
first-match-wins regex list that filed about one deal in six as "Other" and sent "Iron Man Epic
Collection" to Home & Garden on the word *iron*.

Retailers that block server requests (Akamai, Cloudflare challenges, silent drops) are documented in
the code and **deliberately not worked around**. Defeating bot management would be a bad trade for
a site whose income depends on good standing with those same retailers.

### 6. Correctness in the data layer

Small decisions here prevent silent bugs. For example, deal expiry has one source of truth that
exists both as a TypeScript predicate and as a Prisma `where` builder. The "expired" filter is written
as an explicit positive complement rather than `NOT(live)`, because `expiresAt > now` on a NULL
column yields SQL NULL, `NOT(NULL)` is still NULL, and every deal that expires by age would quietly
vanish from the set. The comment in the code explains this so nobody "simplifies" it back.

Affiliate tags are applied **at render time, not write time**. Stored URLs stay raw, so changing a
tag re-tags every historical link instantly without a backfill.

### 7. SEO and discoverability

- Server-rendered retailer, category, voucher and seasonal landing pages with self-canonical URLs,
  `BreadcrumbList`, `FAQPage` and product structured data, and generated Open Graph images.
- Dynamic `sitemap.ts` and `robots.ts`, RSS feeds for deals and the blog, and `llms.txt` /
  `llms-full.txt` for AI crawlers.
- The dev environment (`NEXT_PUBLIC_IS_DEV`) disables indexing and ads, so staging never competes
  with production in search results.

### 8. Product features

- **Feeds:** Popular (vote-ranked over a recent window), New, All, and a personalised *For You*
  feed built from a member's votes and viewing history. Search and price filtering.
- **Community:** voting, threaded comments with reactions and comment votes, "still working?"
  verification, reporting, follows, reputation badges, a weekly leaderboard and monthly winners.
- **Notifications:** keyword and category deal alerts, in-app inbox, Web Push (VAPID), and a weekly
  email digest through Resend with one-click unsubscribe.
- **PWA:** installable, with a service worker for offline caching.
- **Admin:** moderation queue, reports, an audit log of every privileged action, user
  impersonation (itself audited), import runs, click analytics with bot reclassification, a voucher
  manager, newsletter tools, and a TikTok slideshow generator for promoting deals.

## Testing and delivery

- **Unit tests** cover pure logic: slugs, expiry, ranking, affiliate tagging, bot rules, blog lint,
  and more. They run in about a second.
- **Integration tests** build a fresh SQLite database from `prisma/migrations` once per run. Each
  worker gets its own copy and every table is emptied before each test, so tests own their data and
  can run in any order. Route handlers are called directly. Auth, cookies, email, push and every
  external service are mocked, so nothing leaves the machine.
- **CI** (GitHub Actions) runs type-check, lint and the full suite on every push and pull request.
  The dev and prod deploy workflows call the same job and **refuse to deploy if it fails**.
- **Two environments:** `develop` deploys automatically to an isolated dev site with its own port,
  directory, database and `.env`. `main` deploys to production. Deploys are serialised with a
  concurrency group that queues rather than cancels, so a deploy is never killed halfway through a
  build.
- **Scheduled work** (deal publishing, imports, expiry, digests, newsletter reminders) runs from the
  server's own crontab, calling secret-authenticated cron endpoints. I moved off GitHub's scheduler
  because its shared runners delayed and skipped runs.

## Operations notes

A few things I learned running this in production:

- PM2's `max_memory_restart` was set to 512 MB. The process idles around 310 MB, and building import
  pools pushed it past 650 MB, so it had recycled more than 960 times, sometimes mid-import. Raising
  the limit to 1 GB on a 7.7 GB box kept a safety net for real leaks without killing normal work.
- The in-memory sliding-window rate limiter is deliberately simple because there is one instance.
  It sweeps expired keys once a minute so the map can't grow without bound.
- Cloudflare IP ranges are refreshed by script so nginx always sees the real client address.

## Links

- Live site: **[rapidsavings.co.uk](https://rapidsavings.co.uk)**
- Voucher codes: [rapidsavings.co.uk/voucher-codes](https://rapidsavings.co.uk/voucher-codes)
- Retailer landing page example: [rapidsavings.co.uk/retailers/Amazon](https://rapidsavings.co.uk/retailers/Amazon)
- Blog: [rapidsavings.co.uk/blog](https://rapidsavings.co.uk/blog)
- How the blog pipeline sources facts: [rapidsavings.co.uk/blog/how-we-write](https://rapidsavings.co.uk/blog/how-we-write)
- Leaderboard: [rapidsavings.co.uk/leaderboard](https://rapidsavings.co.uk/leaderboard)
- Machine-readable site summary: [rapidsavings.co.uk/llms.txt](https://rapidsavings.co.uk/llms.txt)

---

Built by [Matt Godwin](https://github.com/MattGodwin). Screenshots taken from the live site in
November 2026.
