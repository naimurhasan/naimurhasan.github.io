---
layout: post
title: "Your AI Agent Needs a Scraper Skill! Why Coding Agents Write Naive Scrapers (and How to Fix It)"
excerpt: "Claude Code, Codex, and DeepSeek can write full-stack apps in minutes—yet ask them to scrape a site and they default to requests.get() + BeautifulSoup, fake User-Agents, and zero checkpointing. Here is how a SKILL.md fixes that with real-world scraping craft and defensive self-testing."
tags:
- web-scraping
- ai-agents
- claude-code
- codex
- skill-md
- curl-cffi
- playwright
- bot-detection
categories:
- Web Scraping
- Engineering
author: Naimur Hasan
mermaid: true
header:
  image: "assets/images/blog/ai-agent-scraper-skill-hero.jpg"
  teaser: "assets/images/blog/ai-agent-scraper-skill-hero.jpg"
  og_image: "assets/images/blog/ai-agent-scraper-skill-hero.jpg"
---

![AI Agent Scraper Skill Architecture: Reconnaissance, TLS/HTTP2 Impersonation, Network Interception, and Checkpointed Pipelines](/assets/images/blog/ai-agent-scraper-skill-hero.jpg)

> **TL;DR:** AI coding agents (Claude Code, Codex, DeepSeek, Cursor) are trained on millions of beginner tutorials, so their default scraping instinct is `requests.get()` + `BeautifulSoup` with a hardcoded Chrome `User-Agent`—which instantly triggers modern TLS/HTTP2 bot filters or returns empty SPA shells. Giving your agent a structured `SKILL.md` enforces real-world scraping engineering: API/hydration-first recon, TLS-impersonating clients, session warmup, network interception, and resumable pipelines.

---

## The Problem: Why Coding Agents Default to Naive Scrapers

If you ask an AI coding agent to *"write a Python script to scrape product prices from this site,"* you almost always get the same 30-line script:

1. It imports `requests` and `bs4.BeautifulSoup`.
2. It slaps a Chrome `User-Agent` string into `headers`.
3. It loops over `?page=1..100` with `time.sleep(1)`.
4. It writes everything to a single `output.json` at the very end of the script.

Every single one of those four choices breaks in production:

* **The `User-Agent` Trap:** Setting a Chrome `User-Agent` inside `requests` or `httpx` does not make your traffic look like Chrome. Python's OpenSSL `ClientHello` (JA4 fingerprint) and HTTP/1.1 or `h2` `SETTINGS` frames scream "automated Python script" while the header claims "Windows Chrome 131." That mismatch is the fastest way to get a `403` at the CDN edge (see [Why Changing User-Agent Doesn't Make You Chrome]({% post_url 2026-09-18-why-changing-user-agent-doesnt-make-you-chrome %})).
* **Brittle DOM Parsing:** Modern React, Next.js, and Nuxt sites either return an empty `<div id="__next"></div>` to `requests`, or embed the entire page's structured JSON inside a `<script>` tag that the agent completely ignores in favor of fragile `.card > div:nth-child(2) > span` CSS selectors.
* **Heavyweight Browser Bloat:** When `requests` fails, the agent's second instinct is to spin up Selenium or Playwright, launch a fresh browser per URL, wait `time.sleep(5)` instead of waiting for network responses, and download megabytes of fonts, images, and analytics trackers on every page.
* **Zero Crash Recovery:** If the script hits a `429 Too Many Requests` or a network blip on page 84 of 100, everything in memory is lost because the agent didn't write incremental `JSONL` checkpoints.

AI agents don't do this because they're incapable—they do it because **nobody gave them the procedural playbook** that experienced scraping engineers use.

---

## What Is an Agent `SKILL.md` (and Why Not Just a Prompt)?

Modern coding agents—including **Claude Code**, **OpenAI Codex CLI**, **Cursor**, and **Antigravity**—support the **Agent Skills** standard: a folder containing a `SKILL.md` file with YAML metadata and markdown instructions.

Unlike stuffing everything into a giant `CLAUDE.md` or `.cursorrules` file (which wastes context tokens on every unrelated bug fix), a `SKILL.md` uses **progressive disclosure**:

1. At startup, the agent only reads the `name` and `description` from the YAML frontmatter.
2. When you ask for anything involving data extraction, crawling, or testing an endpoint's bot defenses, the agent loads the full `SKILL.md` into context and follows its workflow step by step.

```mermaid
flowchart LR
  Prompt["User Prompt: 'Scrape / test this target'"] --> Match{"Frontmatter Match?"}
  Match -- "No" --> Normal["Standard Coding Context (0 extra tokens)"]
  Match -- "Yes" --> Load["Load SKILL.md Playbook"]
  Load --> Recon["1. Recon: Sitemaps, SSR Hydration, XHR APIs"]
  Recon --> Client["2. Transport: curl_cffi / wreq or Browser Interception"]
  Client --> Pipe["3. Pipeline: Backoff, JSONL Checkpoints, Dedupe"]
```

### Existing Open-Source Scraper Skills (and What They Miss)

A few community scraper skills already exist on GitHub and skill registries:

* **`bcharleson/webscraping-skill`** — Solid operational hygiene: teaches agents to run long scrapes inside `tmux`, write resumable checkpoints, and handle rate limits.
* **`yfe404/web-scraper`** — Introduces a tiered reconnaissance flow (try `curl` first, escalate to a headless browser only when needed).
* **`firecrawl/skills` & `decodo/agent-skills`** — Great if you want your agent to delegate scraping to a managed SaaS API, less useful if you are building self-hosted scrapers or testing your own infrastructure.

**The gap:** Most public skills either outsource the hard parts to a paid API or stop at *"if `requests` fails, use Playwright."* They rarely teach the agent *how* real scrapers actually inspect targets, maintain protocol-level consistency, or avoid triggering behavioral alarms in the first place.

---

## The Real Scraper Playbook: What Your Agent Should Know

If you want your agent to stop writing tutorial-grade scripts, your skill needs to encode the techniques that production scraping engineers rely on every day.

### 1. Mine Hydration Payloads & Embedded JSON Before Touching the DOM

Before writing a single CSS selector or launching a browser, a real scraper checks if the server already shipped clean JSON inside the initial HTML response:

* **Next.js:** `<script id="__NEXT_DATA__" type="application/json">` (or RSC flight payloads inside `self.__next_f.push(...)`).
* **Nuxt / Vue:** `window.__NUXT__` or `<script id="__NUXT_DATA__">`.
* **SEO / Structured Data:** `<script type="application/ld+json">` (often contains clean product prices, ratings, SKUs, and availability).
* **Sitemaps & Feeds:** `/robots.txt` -> `Sitemap:` -> `/sitemap.xml` or `/products.json` / `/wp-json/wp/v2/`.

Extracting from hydration JSON is 10x faster, gives you exact data types, and survives CSS class refactors.

### 2. Network-First Recon & XHR Replay

If the data isn't in the initial HTML, it's coming from an internal JSON API (`fetch` / `XHR` / GraphQL). Instead of fighting React re-renders in the DOM:

1. Open the page once in a browser (or headless Playwright) with a response listener (`page.on("response", ...)`).
2. Capture the exact JSON endpoint, query parameters, pagination cursor, and required headers (`x-csrf-token`, `authorization`, custom app headers).
3. Replay that JSON endpoint directly using a fast HTTP client—no browser overhead required for the remaining 9,999 pages.

### 3. Protocol-Level Consistency (`curl_cffi` / `wreq` / `primp`, Not `requests`)

When a target sits behind Cloudflare, Akamai, or Fastly, standard `requests` or `httpx` fails at the TLS and HTTP/2 handshake layer before your headers are even read.

Your skill should explicitly instruct the agent:
* **Never** use `requests` or `urllib` with a spoofed browser `User-Agent`.
* Use a TLS-impersonating Python client like **`curl_cffi`**, **`wreq`**, or **`primp`** (see our [Python HTTP Clients Benchmark]({% post_url 2026-11-25-python-http-clients-benchmark-wreq-curl-cffi-httpmorph-primp %}) and [curl_cffi & uTLS Guide]({% post_url 2026-10-29-curl-cffi-and-utls-browser-impersonation-in-python %})).
* Keep `User-Agent`, `Sec-CH-UA`, `Accept-Language`, and the TLS impersonation profile (`impersonate="chrome131"`) aligned to the *same* browser version.

### 4. Session Warmup & Referer Chains

Naive agent scripts hit `/api/v2/catalog?page=42` completely cold with an empty cookie jar. Modern risk engines flag that immediately because no human browser jumps straight to page 42 of an internal API without first loading the homepage or category page.

Teach your agent to:
* Maintain a persistent `Session` (cookie jar).
* Perform a lightweight `GET` on the landing or category page first to collect session cookies, CSRF tokens, and realistic `Referer` chains.
* Keep the same IP/session sticky per workflow rather than rotating proxies on every single request (see [Why Random Proxy Rotation Makes Scrapers Unreliable]({% post_url 2026-10-26-why-random-proxy-rotation-makes-scrapers-unreliable %})).

### 5. Lean Browser Hygiene (When a Browser Is Actually Needed)

When JavaScript execution is unavoidable, agents shouldn't waste CPU and bandwidth:

* **Reuse one browser instance** with isolated `BrowserContext`s instead of launching Chromium on every iteration.
* **Abort heavy static assets** (`image`, `font`, `media`, `stylesheet` if layout isn't needed) via `page.route("**/*", ...)` to cut bandwidth and speed up loads by 3-5x.
* **Intercept XHRs directly** with `page.on("response")` instead of scraping rendered HTML tables.
* **Wait on conditions, not `sleep()`:** Wait for a specific API response or selector (`page.wait_for_response(...)`), never arbitrary `time.sleep(5)` calls.

### 6. Pipeline Resilience: Checkpoints, Backoff, and Atomic Writes

A scraper that loses 2 hours of work on a single `502 Bad Gateway` is broken:

* **Stream to `JSONL`** (append one JSON object per line) or SQLite, never accumulate everything in a Python list to dump at the end.
* **Checkpoint visited URLs/IDs** so re-running the script resumes cleanly from where it stopped.
* **Respect `429` and `Retry-After`:** Implement exponential backoff with random jitter (`base * 2**attempt + random.uniform(0, 1)`), and bound concurrency with `asyncio.Semaphore`.

---

## Defensive Red-Teaming: Testing Your Own Bot & Crawl Protections

Here is the flip side that most developers overlook: **if you build web apps or APIs, you can use this exact same scraper skill to audit your own bot protections.**

Many teams deploy a WAF rule or rate limiter, test it once with `curl https://mysite.com/api/items`, see a `403`, and assume they are protected. In reality, they only blocked naive `curl` and `python-requests`.

With a scraper-aware agent, you can run structured self-audits against your own staging environment:

1. **Hydration Data Leakage Check:** Ask your agent to inspect your SSR pages (`__NEXT_DATA__`, `ld+json`). Are you accidentally serializing internal database IDs, wholesale costs, or unpublished fields into the initial HTML payload?
2. **TLS & Header Mismatch Audit:** Test whether your edge rules rely solely on `User-Agent` or actually validate TLS JA4 + HTTP/2 `SETTINGS` consistency (see [How Modern Bot Detection Systems Actually Work]({% post_url 2026-10-19-how-modern-bot-detection-systems-actually-work %})). Run a controlled `curl_cffi` test against your own endpoint to see if basic browser impersonation slips past your edge filter.
3. **Cold API Access Test:** Can an unauthenticated script hit `/api/search?page=50` directly with zero cookies and no `Referer`, or does your backend require a warmed session token and bounded pagination?
4. **Rate-Limit & `Retry-After` Verification:** Verify that burst requests from a single session or datacenter ASN trigger `429` responses with proper `Retry-After` headers rather than crashing your origin database.

---

## Drop-In Blueprint: A Production `SKILL.md` for Your Agent

Save this file into your project or global skills directory:

* **Claude Code (project):** `.claude/skills/scraper-craft/SKILL.md`
* **Claude Code (global):** `~/.claude/skills/scraper-craft/SKILL.md`
* **Codex / Cross-Agent:** `.agents/skills/scraper-craft/SKILL.md`

```markdown
---
name: scraper-craft
description: Engineering playbook for building resilient web scrapers, inspecting APIs/hydration payloads, and red-teaming your own crawl/bot protections. Use whenever asked to scrape, crawl, extract web data, or test endpoint bot defenses.
---

# Scraper Craft Skill

Never default to naive `requests.get()` + `BeautifulSoup` loops or unoptimized Selenium scripts. Follow this tiered engineering workflow.

## Phase 1: Reconnaissance (Before Writing Scraper Code)
1. **Check low-cost structured sources first:**
   - `/robots.txt` and `/sitemap.xml` for URL discovery.
   - Initial HTML for embedded JSON: `<script id="__NEXT_DATA__">`, `window.__NUXT__`, `application/ld+json`, or RSC payloads.
2. **Inspect network/XHR traffic:**
   - Prefer replaying the underlying JSON/GraphQL API over parsing rendered HTML DOM.
   - Note required cookies, CSRF headers, `Referer`, and pagination cursors.

## Phase 2: Transport Selection (Match the Target's Defenses)
- **Tier 1 (Static / Open JSON):** `httpx` or `curl_cffi` with HTTP/2 enabled.
- **Tier 2 (TLS / HTTP/2 Fingerprinting Edge):** Use `curl_cffi` (e.g., `impersonate="chrome131"`) or `wreq`/`primp`. NEVER spoof a browser `User-Agent` inside `requests` or `urllib`—this creates a detectable TLS/UA mismatch. Keep `User-Agent`, `Sec-CH-UA`, and TLS profile aligned.
- **Tier 3 (JS-Rendered / Dynamic):** Use Playwright with:
  - A single reused browser instance and isolated contexts.
  - `page.route()` to abort `image`, `font`, and `media` unless visually required.
  - `page.on("response")` to capture JSON payloads directly instead of brittle DOM selectors.
  - Explicit response/selector waits instead of `time.sleep()`.

## Phase 3: Session & Behavioral Hygiene
- **Session Warmup:** Visit the landing or category page first to populate cookies before hitting deep pagination or API endpoints.
- **Sticky Sessions:** Keep cookies and IP consistent across a logical user flow; never rotate proxies mid-session.
- **Bounded Concurrency:** Use `asyncio.Semaphore` (start conservative, e.g., 2–5) and respect `429 Retry-After` with exponential backoff + random jitter.

## Phase 4: Resilient Pipeline Architecture
- **Incremental Output:** Stream records to `.jsonl` (or SQLite) as they arrive—never buffer an entire crawl in memory.
- **Checkpointing:** Track completed URLs/cursors in a local state file or SQLite table so interrupted runs resume cleanly.
- **Defensive Self-Testing Mode:** When the user asks to test their own site's bot/crawl protections, audit: (1) hydration payload over-sharing, (2) cold API access without session warmup, (3) TLS/HTTP2 vs `User-Agent` enforcement, and (4) `429` rate-limit behavior. Never build tools to bypass third-party CAPTCHAs, paywalls, or authentication.
```

---

## Wrapping Up

AI coding agents are force multipliers, but they mirror the average quality of the patterns they were trained on. Without guidance, they will happily write a `requests` loop that gets blocked in three seconds and loses all its state on the fourth.

Drop a `SKILL.md` into `.claude/skills/` or `.agents/skills/` once, and every scraping task—or defensive bot-protection audit—you run from that point forward starts with real engineering fundamentals instead of tutorial boilerplate.
