---
layout: post
title: "7 Live System Design Blueprints You Can Clone for Your Next Project"
excerpt: "Stop designing from scratch. 90% of real-world software fits into 7 beginner-friendly architecture blueprints—explained with everyday stories, 3D animated diagrams, live interactive simulators, and copyable MVP-to-Scale stacks."
tags:
- system-design
- architecture
- distributed-systems
- scaling
- backend
- blueprints
categories:
- Engineering
- Architecture
author: Naimur Hasan
mermaid: true
---

<style>
.content p, .post-content p { text-align: left; }
.book-banner {
  background: var(--paper-sunk);
  border: 1px solid var(--rule);
  border-left: 4px solid var(--accent);
  border-radius: 6px;
  padding: 16px 18px;
  margin: 1rem 0 1.35rem;
}
.book-banner-kicker {
  font-family: var(--mono);
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--accent);
  margin: 0 0 6px;
  font-weight: 700;
}
.book-banner p { margin: 0; font-size: 0.95rem; line-height: 1.55; }

.kpi-strip {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
  margin: 1.15rem 0 1.5rem;
}
@media (max-width: 720px) { .kpi-strip { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
.kpi-card {
  background: var(--paper-sunk);
  border: 1px solid var(--rule);
  border-top: 2px solid var(--accent);
  border-radius: 6px;
  padding: 12px 14px;
}
.kpi-card.good { border-top-color: var(--good); }
.kpi-card.warn { border-top-color: var(--heart); }
.kpi-label {
  font-family: var(--mono);
  font-size: 0.67rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--ink-faint);
  margin: 0 0 4px;
}
.kpi-val {
  font-family: var(--mono);
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--ink);
  margin: 0 0 3px;
}
.kpi-sub { font-size: 0.78rem; color: var(--ink-soft); margin: 0; line-height: 1.35; }

.story-lead {
  background: var(--paper-sunk);
  border-radius: 6px;
  padding: 14px 16px;
  margin: 0.75rem 0 1.1rem;
  border-left: 3px solid var(--heart);
  font-size: 0.94rem;
  line-height: 1.65;
}
.story-lead strong { color: var(--heart); }

.analogy-box {
  background: var(--paper-sunk);
  border-radius: 6px;
  padding: 13px 16px;
  margin: 0.8rem 0 1.1rem;
  border-left: 3px solid var(--accent);
  font-size: 0.92rem;
  line-height: 1.6;
}
.analogy-box strong { color: var(--accent); }

.tradeoff-box {
  background: var(--paper);
  border: 1px solid var(--rule);
  border-left: 3px solid var(--good);
  border-radius: 6px;
  padding: 13px 15px;
  margin: 0.9rem 0 1.2rem;
  font-size: 0.89rem;
  line-height: 1.6;
}

.viz-box {
  background: var(--paper-sunk);
  border: 1px solid var(--rule);
  border-radius: 8px;
  padding: 16px 18px 14px;
  margin: 1.25rem 0 1.4rem;
}
.viz-title {
  font-family: var(--mono);
  font-size: 0.7rem;
  letter-spacing: 0.07em;
  text-transform: uppercase;
  color: var(--ink-faint);
  margin: 0 0 8px;
  font-weight: 600;
}
.viz-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin: 0 0 10px;
  font-family: var(--mono);
  font-size: 0.72rem;
  color: var(--ink-soft);
}
.viz-swatch {
  display: inline-block;
  width: 9px;
  height: 9px;
  margin-right: 6px;
  vertical-align: -1px;
}
.viz-note {
  margin: 10px 0 0;
  font-size: 0.82rem;
  color: var(--ink-soft);
  line-height: 1.5;
}
.viz-box svg { width: 100%; height: auto; display: block; }

.lab-box {
  background: var(--paper-sunk);
  border: 1px solid var(--rule);
  border-top: 3px solid var(--accent);
  border-radius: 8px;
  padding: 16px 18px;
  margin: 1.35rem 0 1.6rem;
}
.lab-controls {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 10px 0 12px;
}
.lab-btn {
  font-family: var(--mono);
  font-size: 0.77rem;
  padding: 7px 12px;
  border-radius: 5px;
  border: 1px solid var(--rule);
  background: var(--paper);
  color: var(--ink);
  cursor: pointer;
  transition: all 0.15s ease;
}
.lab-btn:hover { border-color: var(--accent); color: var(--accent); transform: translateY(-1px); }
.lab-btn.active { background: var(--accent); color: #fff; border-color: var(--accent); }
.lab-btn.good-active { background: var(--good); color: #fff; border-color: var(--good); }
.lab-btn.danger { border-color: var(--heart); color: var(--heart); }
.lab-btn.danger:hover { background: var(--heart); color: #fff; }

.meter-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 10px;
  margin: 10px 0;
}
@media (max-width: 600px) { .meter-grid { grid-template-columns: 1fr; } }
.meter-card {
  background: var(--paper);
  border: 1px solid var(--rule);
  border-radius: 6px;
  padding: 10px 12px;
}
.meter-label {
  font-family: var(--mono);
  font-size: 0.68rem;
  text-transform: uppercase;
  color: var(--ink-faint);
  margin-bottom: 4px;
}
.meter-val {
  font-family: var(--mono);
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--ink);
  margin-bottom: 6px;
}
.bar-track {
  width: 100%;
  height: 8px;
  background: var(--paper-sunk);
  border-radius: 99px;
  overflow: hidden;
  border: 1px solid var(--rule);
}
.bar-fill {
  height: 100%;
  width: 10%;
  border-radius: 99px;
  transition: width 0.35s ease, background 0.25s ease;
  background: var(--good);
}
.lab-log {
  font-family: var(--mono);
  font-size: 0.8rem;
  background: var(--paper);
  border: 1px solid var(--rule);
  border-radius: 6px;
  padding: 11px 13px;
  line-height: 1.6;
  margin-top: 8px;
}

.clone-card {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin: 1rem 0 1.6rem;
}
@media (max-width: 680px) { .clone-card { grid-template-columns: 1fr; } }
.clone-col {
  background: var(--paper-sunk);
  border: 1px solid var(--rule);
  border-top: 2px solid var(--accent);
  border-radius: 6px;
  padding: 13px 15px;
  font-size: 0.87rem;
  line-height: 1.55;
}
.clone-col.scale { border-top-color: var(--good); }
.clone-kicker {
  font-family: var(--mono);
  font-size: 0.68rem;
  text-transform: uppercase;
  letter-spacing: 0.07em;
  color: var(--ink-faint);
  margin: 0 0 6px;
  font-weight: 700;
}

.picker-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
  gap: 8px;
  margin: 10px 0 12px;
}
.chip-row { display: flex; flex-wrap: wrap; gap: 7px; margin: 10px 0 12px; }
.quiz-item {
  background: var(--paper-sunk);
  border: 1px solid var(--rule);
  border-radius: 6px;
  padding: 13px 15px;
  margin: 0.9rem 0;
}
.quiz-opts { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px; }
.quiz-fb { margin-top: 8px; font-family: var(--mono); font-size: 0.8rem; min-height: 18px; }
</style>

<div class="book-banner">
  <div class="book-banner-kicker">Part 2 &middot; Beginner-Friendly Architecture Playbook</div>
  <p>In <a href="/blog/engineering/architecture/system-design-blueprint-storage-scaling-cap-theorem/">Part 1 (16 Key System Design Lessons from DDIA)</a>, you learned the individual LEGO bricks. <strong>This post is the assembly manual.</strong> No scary jargon—just <strong>7 everyday stories and copyable blueprints</strong> that cover ~90% of real-world apps.</p>
</div>

<div class="kpi-strip">
  <div class="kpi-card">
    <div class="kpi-label">Blueprints</div>
    <div class="kpi-val">7 Core</div>
    <p class="kpi-sub">Covers ~90% of SaaS, AI, &amp; consumer apps</p>
  </div>
  <div class="kpi-card good">
    <div class="kpi-label">Live Labs</div>
    <div class="kpi-val">5 Simulators</div>
    <p class="kpi-sub">Break &amp; fix real bottlenecks yourself</p>
  </div>
  <div class="kpi-card">
    <div class="kpi-label">No Jargon</div>
    <div class="kpi-val">Story First</div>
    <p class="kpi-sub">Plain-English analogy before every diagram</p>
  </div>
  <div class="kpi-card warn">
    <div class="kpi-label">Ready to Clone</div>
    <div class="kpi-val">MVP + Scale</div>
    <p class="kpi-sub">Day-1 starter stack &amp; 100k-user upgrade</p>
  </div>
</div>

### Find Your Blueprint in 3 Seconds

<div class="lab-box">
  <div class="viz-title">Interactive Picker &middot; What Is Your App Trying to Do?</div>
  <div class="picker-grid">
    <button class="lab-btn" id="pk-1" onclick="pickBlueprint(1)">Show posts, feeds, or products</button>
    <button class="lab-btn" id="pk-2" onclick="pickBlueprint(2)">Take money or book tickets</button>
    <button class="lab-btn" id="pk-3" onclick="pickBlueprint(3)">Live chat or instant alerts</button>
    <button class="lab-btn" id="pk-4" onclick="pickBlueprint(4)">Run slow AI, video, or emails</button>
    <button class="lab-btn" id="pk-5" onclick="pickBlueprint(5)">Track clicks, logs, or sensors</button>
    <button class="lab-btn" id="pk-6" onclick="pickBlueprint(6)">Build a smart search bar / AI RAG</button>
    <button class="lab-btn" id="pk-7" onclick="pickBlueprint(7)">Match nearby drivers / couriers</button>
  </div>
  <div id="picker-out" class="lab-log">Click what sounds most like your project to jump straight to the right blueprint.</div>
</div>

---

## 1. The Read-Heavy Feed & Content Blueprint {#bp-1}

**Clone this for:** Blogs, Social Feeds (X/Instagram), E-commerce Catalogs, URL Shorteners, News Sites.

<div class="story-lead">
  <strong>The Story:</strong> You launch a cool sneaker store. A famous YouTuber shares your link. Suddenly, <strong>80,000 people</strong> open the exact same sneaker page in 4 seconds. Your database tries to look up the same sneaker 80,000 times, overheats to 100% CPU, and crashes—even though the sneaker's price didn't change once!
</div>

<div class="analogy-box">
  <strong>Think of it like a Café Menu:</strong> If 500 customers ask <em>"What's today's special?"</em>, the cashier shouldn't walk into the kitchen and ask the chef 500 times. Write it on a <strong>chalkboard at the front door (CDN)</strong> and keep a <strong>sticky note at the register (Redis Cache)</strong>. The chef (your database) only gets bothered when the menu actually changes.
</div>

<figure class="viz-box">
  <figcaption class="viz-title">3D Isometric Flow &middot; Edge CDN + Redis Cache + Read Replicas</figcaption>
  <div class="viz-legend">
    <span><i class="viz-swatch" style="background:#0077B6; border-radius:50%;"></i>Cache Hit (Super Fast: 1ms–20ms)</span>
    <span><i class="viz-swatch" style="background:#2F6B4F; border-radius:50%;"></i>Cache Miss &rarr; Read Copy of DB</span>
  </div>
  <svg viewBox="0 0 720 300" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="3D isometric read-heavy cache architecture">
    <defs>
      <pattern id="iso-grid-1" width="36" height="20.78" patternUnits="userSpaceOnUse">
        <path d="M 18 0 L 36 10.39 L 18 20.78 L 0 10.39 Z" fill="none" stroke="var(--rule)" stroke-width="0.65" opacity="0.6"/>
      </pattern>
      <filter id="iso-sh-1" x="-15%" y="-15%" width="130%" height="135%">
        <feDropShadow dx="0" dy="6" stdDeviation="4" flood-color="#000000" flood-opacity="0.12"/>
      </filter>
    </defs>
    <rect x="0" y="0" width="720" height="300" rx="6" fill="url(#iso-grid-1)"/>
    <g fill="none" stroke="var(--ink)" stroke-width="1.8" stroke-linecap="round" opacity="0.72">
      <path d="M 132 186 L 236 132"/>
      <path d="M 304 132 L 388 176"/>
      <path d="M 442 146 L 520 96"/>
      <path d="M 454 196 L 542 232"/>
    </g>
    <circle r="5" fill="#0077B6" stroke="#fff" stroke-width="1.5">
      <animateMotion dur="1.5s" repeatCount="indefinite" path="M 132 186 L 236 132 L 304 132 L 388 176 L 442 146 L 520 96"/>
    </circle>
    <circle r="4.5" fill="#0077B6" stroke="#fff" stroke-width="1.5" opacity="0.85">
      <animateMotion dur="1.5s" begin="0.75s" repeatCount="indefinite" path="M 132 186 L 236 132 L 304 132 L 388 176 L 442 146 L 520 96"/>
    </circle>
    <circle r="4.5" fill="#2F6B4F" stroke="#fff" stroke-width="1.5">
      <animateMotion dur="2.6s" repeatCount="indefinite" path="M 132 186 L 236 132 L 304 132 L 388 176 L 454 196 L 542 232"/>
    </circle>
    <g filter="url(#iso-sh-1)">
      <polygon points="95,156 150,186 95,216 40,186" fill="#ece8df" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="40,186 95,216 95,238 40,208" fill="#d8d2c5" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="95,216 150,186 150,208 95,238" fill="#c4bdb0" stroke="#2d2d2d" stroke-width="1.6"/>
      <text x="95" y="191" text-anchor="middle" fill="#1a1a1a" font-family="IBM Plex Mono, monospace" font-size="10.5" font-weight="700">80k Users</text>
    </g>
    <g filter="url(#iso-sh-1)">
      <polygon points="270,86 326,116 270,146 214,116" fill="#fbd3a4" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="214,116 270,146 270,172 214,142" fill="#f6be80" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="270,146 326,116 326,142 270,172" fill="#e6a35c" stroke="#2d2d2d" stroke-width="1.6"/>
      <text x="270" y="120" text-anchor="middle" fill="#1a1a1a" font-family="IBM Plex Mono, monospace" font-size="10.5" font-weight="700">Edge CDN</text>
    </g>
    <rect x="206" y="48" width="128" height="22" rx="11" fill="var(--paper-sunk)" stroke="#d97706" stroke-width="1.2"/>
    <text x="270" y="63" text-anchor="middle" fill="#d97706" font-family="IBM Plex Mono, monospace" font-size="9.5" font-weight="600">Chalkboard (80%)</text>
    <g filter="url(#iso-sh-1)">
      <polygon points="415,134 470,164 415,194 360,164" fill="#c7dbf9" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="360,164 415,194 415,218 360,188" fill="#a8c7f5" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="415,194 470,164 470,188 415,218" fill="#8bb2ed" stroke="#2d2d2d" stroke-width="1.6"/>
      <text x="415" y="168" text-anchor="middle" fill="#1a1a1a" font-family="IBM Plex Mono, monospace" font-size="10.5" font-weight="700">API Servers</text>
    </g>
    <g filter="url(#iso-sh-1)">
      <polygon points="565,50 625,82 565,114 505,82" fill="#bbf7d0" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="505,82 565,114 565,138 505,106" fill="#86efac" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="565,114 625,82 625,106 565,138" fill="#4ade80" stroke="#2d2d2d" stroke-width="1.6"/>
      <text x="565" y="86" text-anchor="middle" fill="#1a1a1a" font-family="IBM Plex Mono, monospace" font-size="10.5" font-weight="700">Redis (1ms)</text>
    </g>
    <g filter="url(#iso-sh-1)">
      <polygon points="585,186 645,218 585,250 525,218" fill="#e2e8f0" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="525,218 585,250 585,274 525,242" fill="#cbd5e1" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="585,250 645,218 645,242 585,274" fill="#94a3b8" stroke="#2d2d2d" stroke-width="1.6"/>
      <text x="585" y="222" text-anchor="middle" fill="#1a1a1a" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="700">Read Replica</text>
    </g>
  </svg>
  <p class="viz-note">Only cache misses ever reach your database. Everything else is served straight from fast memory.</p>
</figure>

<div class="lab-box">
  <div class="viz-title">Interactive Lab #1 &middot; Watch a Viral Spike Hit Your Database</div>
  <div class="lab-controls">
    <button class="lab-btn danger" onclick="runCacheLab('none')">No Cache (Direct DB)</button>
    <button class="lab-btn" onclick="runCacheLab('stampede')">Basic Redis (No Protection)</button>
    <button class="lab-btn good-active" onclick="runCacheLab('jitter')">Redis + Random Expiry + Lock</button>
  </div>
  <div class="meter-grid">
    <div class="meter-card">
      <div class="meter-label">Database CPU</div>
      <div class="meter-val" id="c-cpu">12%</div>
      <div class="bar-track"><div class="bar-fill" id="c-cpu-bar" style="width:12%;"></div></div>
    </div>
    <div class="meter-card">
      <div class="meter-label">Page Load Time</div>
      <div class="meter-val" id="c-lat">18 ms</div>
      <div class="bar-track"><div class="bar-fill" id="c-lat-bar" style="width:10%;"></div></div>
    </div>
    <div class="meter-card">
      <div class="meter-label">Crashed Requests</div>
      <div class="meter-val" id="c-err">0.0%</div>
      <div class="bar-track"><div class="bar-fill" id="c-err-bar" style="width:2%;"></div></div>
    </div>
  </div>
  <div class="lab-log" id="c-log">Click a button above to see what happens when 50,000 people open your page at once.</div>
</div>

<div class="clone-card">
  <div class="clone-col">
    <div class="clone-kicker">Starter Stack (Day 1 &middot; Free/Cheap)</div>
    Cloudflare Free CDN + 1 App Server + Postgres + Upstash Redis (free tier).
  </div>
  <div class="clone-col scale">
    <div class="clone-kicker">Scale Stack (100k+ Users)</div>
    Cloudflare + Multiple App Servers + Redis Cluster + Postgres with 2 Read Replicas.
  </div>
</div>

---

## 2. The Transactional Ledger & Booking Blueprint {#bp-2}

**Clone this for:** Payments, E-commerce Checkout, Concert Tickets, Hotel/Flight Booking, Digital Wallets.

<div class="story-lead">
  <strong>The Story:</strong> Sarah is on a train with bad Wi-Fi. She taps <strong>"Pay $50"</strong> for a concert ticket. The loading spinner freezes, so she taps it again. Your server receives both requests and charges her <strong>$100</strong>—and worse, sells the last front-row seat to two different people!
</div>

<div class="analogy-box">
  <strong>Think of it like a Coat Check Ticket:</strong> When Sarah opens the checkout page, your app hands her a unique ticket number (an <strong>Idempotency Key</strong>, like <code>ticket-99</code>). If she taps "Pay" twice, the server says: <em>"Oh! I already processed <code>ticket-99</code> two seconds ago. Here's your receipt—I won't charge you again."</em>
</div>

<div class="lab-box">
  <div class="viz-title">Interactive Lab #2 &middot; Double-Tap Checkout Simulator</div>
  <div class="lab-controls">
    <button id="idem-toggle" class="lab-btn good-active" onclick="toggleIdem()">Idempotency Key: ON</button>
    <button class="lab-btn danger" onclick="tapPay()">Double-Tap "Pay $50"</button>
    <button class="lab-btn" onclick="resetPay()">Reset ($200)</button>
  </div>
  <div class="meter-grid">
    <div class="meter-card">
      <div class="meter-label">Sarah's Wallet</div>
      <div class="meter-val" id="p-bal">$200</div>
      <div class="bar-track"><div class="bar-fill" id="p-bal-bar" style="width:100%;"></div></div>
    </div>
    <div class="meter-card">
      <div class="meter-label">Tickets Bought</div>
      <div class="meter-val" id="p-ord">0</div>
      <div class="bar-track"><div class="bar-fill" id="p-ord-bar" style="width:0%;"></div></div>
    </div>
    <div class="meter-card">
      <div class="meter-label">Result</div>
      <div class="meter-val" id="p-stat">Safe</div>
      <div class="bar-track"><div class="bar-fill" id="p-stat-bar" style="width:100%;"></div></div>
    </div>
  </div>
  <div id="pay-out" class="lab-log">Try turning Idempotency Key OFF and clicking "Double-Tap Pay $50" to see the bug live!</div>
</div>

<div class="tradeoff-box">
  <strong>The Sneaky Bug:</strong> Never just do <code>balance = balance - 50</code>. If something goes wrong, you have no history! Instead, write every payment as a new row in a <strong>Ledger</strong> (like a bank statement: <code>-$50 for Ticket #12</code>). And always lock the seat row while checking out so two people can't buy it at the same millisecond.
</div>

<div class="clone-card">
  <div class="clone-col">
    <div class="clone-kicker">Starter Stack (Day 1)</div>
    Postgres (supports safe transactions) + an <code>idempotency_keys</code> table + Stripe Checkout.
  </div>
  <div class="clone-col scale">
    <div class="clone-kicker">Scale Stack (100k+ Users)</div>
    Postgres + Ledger table + Outbox table (to safely send emails after payment) + Redis 5-min timer to hold seats.
  </div>
</div>

---

## 3. The Real-Time Messaging & Presence Blueprint {#bp-3}

**Clone this for:** Chat Apps (WhatsApp, Slack, Discord), Live Notifications, Live Sports/Stock Scores.

<div class="story-lead">
  <strong>The Story:</strong> You build a chat app on 1 server and it works great. Your app gets popular, so you add a second server. Now Alice is connected to <strong>Server #1</strong> and Bob is connected to <strong>Server #2</strong>. Alice sends "Hi!"—and Bob never gets it, because Server #1 has no idea Bob is sitting on Server #2!
</div>

<div class="analogy-box">
  <strong>Think of it like Walkie-Talkies:</strong> Each chat server is a receptionist talking to users on the phone (<strong>WebSockets</strong>). To let Server #1 talk to Server #2, you give every server a shared radio channel (<strong>Redis Pub/Sub</strong>). When Alice speaks, Server #1 announces it on the radio; Server #2 hears it and immediately whispers it to Bob.
</div>

<figure class="viz-box">
  <figcaption class="viz-title">3D Isometric Flow &middot; Multi-Server Chat + Shared Radio (Redis Pub/Sub)</figcaption>
  <div class="viz-legend">
    <span><i class="viz-swatch" style="background:#0077B6; border-radius:50%;"></i>Alice &rarr; Bob Live Message (&lt;15ms)</span>
    <span><i class="viz-swatch" style="background:#2F6B4F; border-radius:50%;"></i>Save Chat History to DB</span>
  </div>
  <svg viewBox="0 0 720 295" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="3D isometric WebSocket Pub/Sub diagram">
    <defs>
      <pattern id="iso-grid-3" width="36" height="20.78" patternUnits="userSpaceOnUse">
        <path d="M 18 0 L 36 10.39 L 18 20.78 L 0 10.39 Z" fill="none" stroke="var(--rule)" stroke-width="0.65" opacity="0.6"/>
      </pattern>
      <filter id="iso-sh-3" x="-15%" y="-15%" width="130%" height="135%">
        <feDropShadow dx="0" dy="6" stdDeviation="4" flood-color="#000000" flood-opacity="0.12"/>
      </filter>
    </defs>
    <rect x="0" y="0" width="720" height="295" rx="6" fill="url(#iso-grid-3)"/>
    <g fill="none" stroke="var(--ink)" stroke-width="1.8" stroke-linecap="round" opacity="0.72">
      <path d="M 110 86 L 218 86"/>
      <path d="M 282 104 L 385 148"/>
      <path d="M 385 170 L 282 214"/>
      <path d="M 218 222 L 110 222"/>
      <path d="M 465 156 L 560 156"/>
    </g>
    <circle r="5" fill="#0077B6" stroke="#fff" stroke-width="1.5">
      <animateMotion dur="2.2s" repeatCount="indefinite" path="M 110 86 L 218 86 L 282 104 L 385 148 L 385 170 L 282 214 L 218 222 L 110 222"/>
    </circle>
    <circle r="4.5" fill="#2F6B4F" stroke="#fff" stroke-width="1.5">
      <animateMotion dur="2.2s" begin="0.9s" repeatCount="indefinite" path="M 385 156 L 560 156"/>
    </circle>
    <g filter="url(#iso-sh-3)">
      <polygon points="75,58 118,82 75,106 32,82" fill="#ece8df" stroke="#2d2d2d" stroke-width="1.5"/>
      <polygon points="32,82 75,106 75,124 32,100" fill="#d8d2c5" stroke="#2d2d2d" stroke-width="1.5"/>
      <polygon points="75,106 118,82 118,100 75,124" fill="#c4bdb0" stroke="#2d2d2d" stroke-width="1.5"/>
      <text x="75" y="86" text-anchor="middle" fill="#1a1a1a" font-family="IBM Plex Mono, monospace" font-size="10.5" font-weight="700">Alice</text>
    </g>
    <g filter="url(#iso-sh-3)">
      <polygon points="75,194 118,218 75,242 32,218" fill="#ece8df" stroke="#2d2d2d" stroke-width="1.5"/>
      <polygon points="32,218 75,242 75,260 32,236" fill="#d8d2c5" stroke="#2d2d2d" stroke-width="1.5"/>
      <polygon points="75,242 118,218 118,236 75,260" fill="#c4bdb0" stroke="#2d2d2d" stroke-width="1.5"/>
      <text x="75" y="222" text-anchor="middle" fill="#1a1a1a" font-family="IBM Plex Mono, monospace" font-size="10.5" font-weight="700">Bob</text>
    </g>
    <g filter="url(#iso-sh-3)">
      <polygon points="245,54 298,84 245,114 192,84" fill="#c7dbf9" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="192,84 245,114 245,136 192,106" fill="#a8c7f5" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="245,114 298,84 298,106 245,136" fill="#8bb2ed" stroke="#2d2d2d" stroke-width="1.6"/>
      <text x="245" y="88" text-anchor="middle" fill="#1a1a1a" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="700">Server #1</text>
    </g>
    <g filter="url(#iso-sh-3)">
      <polygon points="245,190 298,220 245,250 192,220" fill="#c7dbf9" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="192,220 245,250 245,272 192,242" fill="#a8c7f5" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="245,250 298,220 298,242 245,272" fill="#8bb2ed" stroke="#2d2d2d" stroke-width="1.6"/>
      <text x="245" y="224" text-anchor="middle" fill="#1a1a1a" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="700">Server #2</text>
    </g>
    <g filter="url(#iso-sh-3)">
      <polygon points="425,118 485,152 425,186 365,152" fill="#bbf7d0" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="365,152 425,186 425,212 365,178" fill="#86efac" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="425,186 485,152 485,178 425,212" fill="#4ade80" stroke="#2d2d2d" stroke-width="1.6"/>
      <text x="425" y="156" text-anchor="middle" fill="#1a1a1a" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="700">Redis Radio</text>
    </g>
    <g filter="url(#iso-sh-3)">
      <polygon points="615,118 675,152 615,186 555,152" fill="#fbd3a4" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="555,152 615,186 615,212 555,178" fill="#f6be80" stroke="#2d2d2d" stroke-width="1.6"/>
      <polygon points="615,186 675,152 675,178 615,212" fill="#e6a35c" stroke="#2d2d2d" stroke-width="1.6"/>
      <text x="615" y="156" text-anchor="middle" fill="#1a1a1a" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="700">Chat History</text>
    </g>
  </svg>
  <p class="viz-note"><strong>Bonus tip:</strong> How do apps show the green "Online" dot? Every 15 seconds, the user's app pings "I'm alive!", resetting a 30-second countdown timer in Redis. If they close the app, the timer expires and the dot turns gray.</p>
</figure>

<div class="clone-card">
  <div class="clone-col">
    <div class="clone-kicker">Starter Stack (Day 1)</div>
    Socket.IO or Supabase Realtime + Postgres + Redis Pub/Sub.
  </div>
  <div class="clone-col scale">
    <div class="clone-kicker">Scale Stack (100k+ Users)</div>
    Dedicated WebSocket servers (Go/Elixir) + NATS or Redis Cluster + ScyllaDB for billions of messages.
  </div>
</div>

---

## 4. The Async Job & Media Processing Blueprint {#bp-4}

**Clone this for:** Video Uploads (YouTube), AI/LLM Workflows, Sending Bulk Emails, Generating PDF Reports.

<div class="story-lead">
  <strong>The Story:</strong> You add an "AI Summarize PDF" button to your app. Each summary takes 15 seconds. Ten users click it at the same time. Your web server only has 10 workers, so all 10 get stuck waiting for AI—and nobody else can even open your homepage!
</div>

<div class="analogy-box">
  <strong>Think of it like a Coffee Shop:</strong> The cashier does <em>not</em> stand there steaming milk while 50 people wait in line. They take your order in 5 seconds, hand you a buzzer (<code>202 Accepted</code>), and drop a paper ticket on the <strong>order rail (Queue)</strong>. Baristas in the back (<strong>Background Workers</strong>) make the drinks at their own safe speed.
</div>

<div class="lab-box">
  <div class="viz-title">Interactive Lab #3 &middot; 50 Heavy Jobs Hit Your Server</div>
  <div class="lab-controls">
    <button class="lab-btn danger" onclick="runQueueLab('sync')">Do It Inside HTTP (No Queue)</button>
    <button class="lab-btn good-active" onclick="runQueueLab('async')">Use a Queue + Background Workers</button>
  </div>
  <div class="meter-grid">
    <div class="meter-card">
      <div class="meter-label">Web Server Stuck</div>
      <div class="meter-val" id="q-thr">10%</div>
      <div class="bar-track"><div class="bar-fill" id="q-thr-bar" style="width:10%;"></div></div>
    </div>
    <div class="meter-card">
      <div class="meter-label">Timed-Out Users</div>
      <div class="meter-val" id="q-to">0</div>
      <div class="bar-track"><div class="bar-fill" id="q-to-bar" style="width:0%;"></div></div>
    </div>
    <div class="meter-card">
      <div class="meter-label">Broken Jobs Isolated</div>
      <div class="meter-val" id="q-dlq">0</div>
      <div class="bar-track"><div class="bar-fill" id="q-dlq-bar" style="width:0%;"></div></div>
    </div>
  </div>
  <div id="queue-out" class="lab-log">Click a button above to see how a Queue saves your app from freezing.</div>
</div>

<div class="clone-card">
  <div class="clone-col">
    <div class="clone-kicker">Starter Stack (Day 1)</div>
    Upload big files straight to S3/R2 + BullMQ (Redis) or Inngest/Trigger.dev + 1 Background Worker.
  </div>
  <div class="clone-col scale">
    <div class="clone-kicker">Scale Stack (100k+ Users)</div>
    S3 + Amazon SQS / Kafka + Auto-scaling Workers + Dead-Letter Queue (a "quarantine box" for broken jobs).
  </div>
</div>

---

## 5. The High-Write Ingestion & Analytics Blueprint {#bp-5}

**Clone this for:** Website Analytics, App Logs, IoT Smart Devices, Fitness Trackers, Ad-Click Counting.

<div class="story-lead">
  <strong>The Story:</strong> You want to track every button click on your website. Business is booming—you now get <strong>10,000 clicks every second</strong>. Your app runs 10,000 tiny <code>INSERT</code> commands into Postgres every second. Your database hard drive screams, locks up, and your main website slows to a crawl—all because of analytics!
</div>

<div class="analogy-box">
  <strong>Think of it like Taking Out the Trash:</strong> You don't walk outside to the dumpster every time you throw away one tissue. You toss tissues into a <strong>kitchen bin (Kafka / Buffer)</strong> all day, and then carry <em>one big bag</em> outside at night (<strong>Batch Insert</strong>) into a warehouse built for counting things (<strong>ClickHouse</strong>).
</div>

**How it works step-by-step:**
1. The user's browser collects clicks in a tiny list and sends 1 request every 5 seconds instead of 20 separate requests.
2. A lightweight server drops those raw events into an **append-only log** (like Kafka)—which just writes to the end of a file super fast.
3. A worker grabs **5,000 events at once** and saves them in one single bulk insert into an analytics database (like ClickHouse or TimescaleDB).
4. Your core user database (Postgres) never feels a thing!

<div class="tradeoff-box">
  <strong>Beginner Trap:</strong> Keeping raw click logs forever will blow up your cloud bill. Set an automatic cleanup rule (TTL): keep detailed clicks for 30 days, and keep daily totals forever.
</div>

<div class="clone-card">
  <div class="clone-col">
    <div class="clone-kicker">Starter Stack (Day 1)</div>
    PostHog or Tinybird (managed free tiers), or batch clicks every 5 seconds into Postgres.
  </div>
  <div class="clone-col scale">
    <div class="clone-kicker">Scale Stack (100k+ Users)</div>
    Fast Go/Rust collector + Kafka/Redpanda buffer + ClickHouse analytics DB.
  </div>
</div>

---

## 6. The Search, Discovery & AI RAG Blueprint {#bp-6}

**Clone this for:** E-commerce Search Bars, Notion/Docs Search, Autocomplete, AI "Chat with Your Docs" (RAG).

<div class="story-lead">
  <strong>The Story:</strong> A shopper visits your store and types <code>"runing shoess"</code> (two typos!) into your search bar. Your database runs <code>WHERE title LIKE '%runing shoess%'</code>. It reads every single product row from top to bottom, takes 4 full seconds, and proudly shows: <strong>"0 Results Found."</strong> The shopper leaves and buys from Amazon.
</div>

<div class="analogy-box">
  <strong>Think of it like a Giant Library:</strong> A normal SQL database has no shortcut for words inside sentences—it has to walk down every aisle reading every book cover. A <strong>Search Engine</strong> is the library's <em>index card drawer</em> at the front desk: it already knows which pages contain "running" and "shoes", forgives typos, and answers in 20 milliseconds. And an <strong>AI Vector Search</strong> is a smart librarian who understands <em>meaning</em>—so searching <em>"footwear for jogging"</em> still finds your running shoes!
</div>

<div class="lab-box">
  <div class="viz-title">Interactive Lab #4 &middot; Try Searching "runing shoess" Across 3 Engines</div>
  <div class="lab-controls">
    <button class="lab-btn danger" onclick="runSearchLab('sql')">Normal SQL (LIKE)</button>
    <button class="lab-btn active" onclick="runSearchLab('fts')">Full-Text Search (Meilisearch)</button>
    <button class="lab-btn good-active" onclick="runSearchLab('rag')">AI Vector / Hybrid Search (RAG)</button>
  </div>
  <div id="search-out" class="lab-log">Click each engine above to see what it returns when a user types <code>"runing shoess"</code> or <code>"footwear for jogging"</code>.</div>
</div>

**How it works step-by-step:**
1. Your normal database (Postgres) stays the **Source of Truth** where you create, edit, and delete products.
2. Whenever a product is saved, a tiny background job copies its title and description into your **Search Engine** (so your main database never gets slowed down by search traffic).
3. When a user types in the search bar, the request goes straight to the Search Engine, which fixes typos, filters by price/color, and returns the best matches in ~20ms.

<div class="clone-card">
  <div class="clone-col">
    <div class="clone-kicker">Starter Stack (Day 1)</div>
    Postgres built-in fuzzy search + <code>pgvector</code> (no extra servers needed!) or Meilisearch.
  </div>
  <div class="clone-col scale">
    <div class="clone-kicker">Scale Stack (100k+ Users)</div>
    Postgres + Background Sync Worker + Elasticsearch/OpenSearch (or Qdrant for AI vector search).
  </div>
</div>

---

## 7. The Geo-Spatial & Matching Blueprint {#bp-7}

**Clone this for:** Ride-Hailing (Uber), Food Delivery (DoorDash), Dating Apps, "Find Coffee Near Me".

<div class="story-lead">
  <strong>The Story:</strong> You build a delivery app with 20,000 drivers. Every 4 seconds, each driver's phone sends their GPS coordinates. You save them to Postgres and calculate the distance to every single driver whenever someone orders pizza. Your database melts—and two hungry customers get assigned the exact same driver!
</div>

<div class="analogy-box">
  <strong>Think of it like a City Map Divided into Grid Squares:</strong> If you're in Downtown, you don't need to check drivers 50 miles away in the suburbs! You divide the map into tiny neighborhoods (<strong>Geohash / Hexagons</strong>) and keep live driver pins on a fast <strong>magnetic whiteboard (Redis Memory)</strong>—not carved into stone (a hard drive). When a driver goes offline, their magnet disappears automatically after 15 seconds.
</div>

**How it works step-by-step:**
1. Active drivers ping their `(latitude, longitude)` every 4 seconds into **Redis GEO** (fast memory) with a 15-second expiry timer.
2. When a customer orders, your app only asks Redis for drivers inside the **2km circle** around the restaurant.
3. Before offering the order to Driver #77, your server puts a **15-second lock** on them (`driver:77 = busy`) so no other order can grab them at the same time.
4. Once accepted, the order is saved safely in Postgres (Blueprint #2) and live map dots stream over WebSockets (Blueprint #3).

<div class="clone-card">
  <div class="clone-col">
    <div class="clone-kicker">Starter Stack (Day 1)</div>
    Redis <code>GEOADD</code> / <code>GEOSEARCH</code> (built right into Redis!) + Postgres for completed orders.
  </div>
  <div class="clone-col scale">
    <div class="clone-kicker">Scale Stack (100k+ Users)</div>
    Uber H3 Hexagon Map Index + Sharded In-Memory Location Service + Distributed Locks.
  </div>
</div>

---

## Interactive Builder: Snap Blueprints Together for Your App

Almost no real startup invents a brand-new architecture. They just **snap 2–4 of these blueprints together**. Click the features your app needs below:

<div class="lab-box">
  <div class="viz-title">Interactive Lab #5 &middot; Compose Your Own Architecture</div>
  <div class="chip-row" id="composer-chips">
    <button class="lab-btn" data-bp="1" onclick="toggleFeature(this)">Public Feed / Catalog</button>
    <button class="lab-btn" data-bp="2" onclick="toggleFeature(this)">Payments / Checkout</button>
    <button class="lab-btn" data-bp="3" onclick="toggleFeature(this)">Live Chat / Alerts</button>
    <button class="lab-btn" data-bp="4" onclick="toggleFeature(this)">AI / Video / Emails</button>
    <button class="lab-btn" data-bp="5" onclick="toggleFeature(this)">Click Analytics / Logs</button>
    <button class="lab-btn" data-bp="6" onclick="toggleFeature(this)">Smart Search / AI RAG</button>
    <button class="lab-btn" data-bp="7" onclick="toggleFeature(this)">Maps / Nearby Drivers</button>
  </div>
  <div id="composer-out" class="lab-log">Click 2–3 features above (e.g., Catalog + Payments + Smart Search) to generate your copyable stack!</div>
</div>

---

## Spot the Architecture Bug (3 Quick Questions)

<div class="quiz-item">
  <strong>1.</strong> Your AI app takes 12 seconds to reply, and you run it directly inside your normal web API. When 200 people use it at once, the whole site freezes. Which blueprint fixes this?
  <div class="quiz-opts">
    <button class="lab-btn" onclick="checkQuiz(1, false, this)">#1 Read-Heavy Cache</button>
    <button class="lab-btn" onclick="checkQuiz(1, true, this)">#4 Async Queue + Workers</button>
    <button class="lab-btn" onclick="checkQuiz(1, false, this)">#5 Analytics Buffer</button>
  </div>
  <div class="quiz-fb" id="qfb-1"></div>
</div>

<div class="quiz-item">
  <strong>2.</strong> Users on slow Wi-Fi tap "Buy Now" twice and get charged twice. What simple piece from Blueprint #2 stops this?
  <div class="quiz-opts">
    <button class="lab-btn" onclick="checkQuiz(2, true, this)">Idempotency Key (Coat Check Ticket)</button>
    <button class="lab-btn" onclick="checkQuiz(2, false, this)">CDN Chalkboard (#1)</button>
    <button class="lab-btn" onclick="checkQuiz(2, false, this)">Search Index (#6)</button>
  </div>
  <div class="quiz-fb" id="qfb-2"></div>
</div>

<div class="quiz-item">
  <strong>3.</strong> Your chat app worked on 1 server, but when you added a 2nd server, Alice (on Server #1) couldn't message Bob (on Server #2). What's missing?
  <div class="quiz-opts">
    <button class="lab-btn" onclick="checkQuiz(3, false, this)">ClickHouse (#5)</button>
    <button class="lab-btn" onclick="checkQuiz(3, false, this)">Dead-Letter Queue (#4)</button>
    <button class="lab-btn" onclick="checkQuiz(3, true, this)">Redis Pub/Sub Radio (#3)</button>
  </div>
  <div class="quiz-fb" id="qfb-3"></div>
</div>

<script>
const bpInfo = {
  1: { name: "#1 Read-Heavy Feed & Content", anchor: "#bp-1", stack: "Cloudflare CDN + Redis Cache + Read Replicas", tip: "Put a chalkboard (CDN) and sticky note (Redis) in front of your DB." },
  2: { name: "#2 Transactional Ledger & Booking", anchor: "#bp-2", stack: "Postgres Transactions + Idempotency Keys + Ledger", tip: "Give every checkout a unique ticket number so double-taps never double-charge." },
  3: { name: "#3 Real-Time Messaging & Presence", anchor: "#bp-3", stack: "WebSockets + Redis Pub/Sub Radio + Heartbeat Timer", tip: "Connect your chat servers with Redis Pub/Sub so any server can reach any user." },
  4: { name: "#4 Async Job & Media Pipeline", anchor: "#bp-4", stack: "S3 Direct Upload + Queue (BullMQ/SQS) + Background Workers", tip: "Hand the user a buzzer (202 Accepted) and do slow work in the background." },
  5: { name: "#5 High-Write Ingestion & Analytics", anchor: "#bp-5", stack: "Client Batching + Kafka Buffer + ClickHouse", tip: "Take out one big trash bag (batch) instead of 10,000 tiny database inserts." },
  6: { name: "#6 Search, Discovery & AI RAG", anchor: "#bp-6", stack: "Postgres Source of Truth + Sync Worker + Meilisearch / pgvector", tip: "Never use SQL LIKE for a search bar—use an index card drawer (Search Engine)." },
  7: { name: "#7 Geo-Spatial & Matching", anchor: "#bp-7", stack: "Redis GEO / Map Grid + 15s Driver Lock", tip: "Keep live GPS pins in fast memory with short timers, not on a slow hard drive." }
};

function pickBlueprint(id) {
  for (let i = 1; i <= 7; i++) {
    const el = document.getElementById('pk-' + i);
    if (el) el.classList.toggle('active', i === id);
  }
  const b = bpInfo[id];
  document.getElementById('picker-out').innerHTML =
    `<strong>Clone:</strong> <a href="${b.anchor}">${b.name}</a><br/>` +
    `<strong>Starter Stack:</strong> ${b.stack}<br/>` +
    `<strong>Key Idea:</strong> ${b.tip}`;
}

function setBar(id, pct, color) {
  const el = document.getElementById(id);
  el.style.width = pct + '%';
  el.style.background = color;
}

function runCacheLab(mode) {
  if (mode === 'none') {
    document.getElementById('c-cpu').textContent = '100%';
    document.getElementById('c-lat').textContent = '8,400 ms';
    document.getElementById('c-err').textContent = '64.2%';
    setBar('c-cpu-bar', 100, '#e11d48');
    setBar('c-lat-bar', 100, '#e11d48');
    setBar('c-err-bar', 64, '#e11d48');
    document.getElementById('c-log').textContent = 'CRASH: 50,000 users asked the database the exact same question at once. The chef collapsed!';
  } else if (mode === 'stampede') {
    document.getElementById('c-cpu').textContent = '94%';
    document.getElementById('c-lat').textContent = '3,100 ms';
    document.getElementById('c-err').textContent = '19.5%';
    setBar('c-cpu-bar', 94, '#d97706');
    setBar('c-lat-bar', 75, '#d97706');
    setBar('c-err-bar', 25, '#d97706');
    document.getElementById('c-log').textContent = 'STAMPEDE: The sticky note expired, and 5,000 cashiers all ran into the kitchen at the exact same second.';
  } else {
    document.getElementById('c-cpu').textContent = '14%';
    document.getElementById('c-lat').textContent = '19 ms';
    document.getElementById('c-err').textContent = '0.0%';
    setBar('c-cpu-bar', 14, '#16a34a');
    setBar('c-lat-bar', 12, '#16a34a');
    setBar('c-err-bar', 2, '#16a34a');
    document.getElementById('c-log').textContent = 'SMOOTH: Only 1 cashier asked the chef and updated the sticky note; the other 4,999 waited 12ms and got the answer instantly!';
  }
}

let idemOn = true, bal = 200, orders = 0;
function toggleIdem() {
  idemOn = !idemOn;
  const btn = document.getElementById('idem-toggle');
  btn.textContent = idemOn ? 'Idempotency Key: ON' : 'Idempotency Key: OFF';
  btn.classList.toggle('good-active', idemOn);
  btn.classList.toggle('danger', !idemOn);
}
function tapPay() {
  if (idemOn) {
    bal -= 50; orders += 1;
    document.getElementById('p-bal').textContent = '$' + bal;
    document.getElementById('p-ord').textContent = orders;
    document.getElementById('p-stat').textContent = 'Safe (1x)';
    setBar('p-bal-bar', Math.max(0, bal / 2), '#16a34a');
    setBar('p-ord-bar', Math.min(100, orders * 25), '#2563eb');
    setBar('p-stat-bar', 100, '#16a34a');
    document.getElementById('pay-out').textContent = 'Tap #1 charged $50. Tap #2 showed the same Coat Check Ticket -> Server returned the saved receipt ($0 charged)!';
  } else {
    bal -= 100; orders += 2;
    document.getElementById('p-bal').textContent = '$' + bal;
    document.getElementById('p-ord').textContent = orders;
    document.getElementById('p-stat').textContent = 'DOUBLE CHARGED!';
    setBar('p-bal-bar', Math.max(0, bal / 2), '#e11d48');
    setBar('p-ord-bar', Math.min(100, orders * 25), '#e11d48');
    setBar('p-stat-bar', 100, '#e11d48');
    document.getElementById('pay-out').textContent = 'OOPS: Without a ticket number, both taps charged Sarah $50 each ($100 total)!';
  }
}
function resetPay() {
  bal = 200; orders = 0;
  document.getElementById('p-bal').textContent = '$200';
  document.getElementById('p-ord').textContent = '0';
  document.getElementById('p-stat').textContent = 'Safe';
  setBar('p-bal-bar', 100, '#16a34a');
  setBar('p-ord-bar', 0, '#2563eb');
  setBar('p-stat-bar', 100, '#16a34a');
  document.getElementById('pay-out').textContent = 'Reset! Turn Idempotency Key OFF and click Double-Tap to see the bug.';
}

function runQueueLab(mode) {
  if (mode === 'sync') {
    document.getElementById('q-thr').textContent = '100%';
    document.getElementById('q-to').textContent = '38 / 50';
    document.getElementById('q-dlq').textContent = 'None';
    setBar('q-thr-bar', 100, '#e11d48');
    setBar('q-to-bar', 76, '#e11d48');
    setBar('q-dlq-bar', 0, '#94a3b8');
    document.getElementById('queue-out').textContent = 'FROZEN: Every cashier stopped to steam milk. 38 customers walked out with 504 Timeout errors.';
  } else {
    document.getElementById('q-thr').textContent = '12%';
    document.getElementById('q-to').textContent = '0 / 50';
    document.getElementById('q-dlq').textContent = '1 quarantined';
    setBar('q-thr-bar', 12, '#16a34a');
    setBar('q-to-bar', 2, '#16a34a');
    setBar('q-dlq-bar', 15, '#d97706');
    document.getElementById('queue-out').textContent = 'FAST: Cashiers handed out 50 buzzers in 18ms. Baristas made all drinks smoothly, and 1 broken order went to the quarantine box (DLQ).';
  }
}

function runSearchLab(mode) {
  const out = document.getElementById('search-out');
  if (mode === 'sql') {
    out.innerHTML = '<strong>SQL LIKE ("%runing shoess%"):</strong> 4,100 ms &rarr; <strong>0 results found!</strong><br/>Why? SQL checks exact letters one row at a time. One typo breaks everything.';
  } else if (mode === 'fts') {
    out.innerHTML = '<strong>Full-Text Search (Meilisearch):</strong> 14 ms &rarr; <strong>Found: "Nike Air Running Shoes", "Adidas Trail Running Shoes"</strong><br/>Why? It uses an index card drawer that forgives typos instantly!';
  } else {
    out.innerHTML = '<strong>AI Vector Search (RAG):</strong> 28 ms &rarr; Even for <code>"footwear for jogging"</code> (zero matching words!), it returns <strong>"Nike Air Running Shoes"</strong>.<br/>Why? It compares the <em>meaning</em> of the sentence, not just spelling!';
  }
}

const selectedBps = new Set();
function toggleFeature(btn) {
  const id = Number(btn.getAttribute('data-bp'));
  if (selectedBps.has(id)) { selectedBps.delete(id); btn.classList.remove('active'); }
  else { selectedBps.add(id); btn.classList.add('active'); }
  const out = document.getElementById('composer-out');
  if (selectedBps.size === 0) {
    out.textContent = 'Click 2–3 features above to generate your copyable stack!';
    return;
  }
  const items = Array.from(selectedBps).sort().map(k => `• <strong>${bpInfo[k].name}</strong> &rarr; ${bpInfo[k].stack}`);
  out.innerHTML = `<strong>Your Custom Architecture (${selectedBps.size} Blueprints Combined):</strong><br/>` + items.join('<br/>');
}

function checkQuiz(q, ok, btn) {
  const fb = document.getElementById('qfb-' + q);
  if (ok) {
    btn.classList.add('good-active');
    fb.style.color = 'var(--good)';
    fb.textContent = 'Spot on! You just saved your app from a classic production outage.';
  } else {
    btn.classList.add('danger');
    fb.style.color = 'var(--heart)';
    fb.textContent = 'Not quite—try another one!';
  }
}
</script>
