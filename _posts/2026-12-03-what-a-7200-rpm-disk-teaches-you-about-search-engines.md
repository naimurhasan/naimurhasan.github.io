---
layout: post
title: "Cheap Disks, Expensive Seeks: Benchmarking 5 Search Engines on an HDD"
excerpt: "We tested Tantivy, Apache Solr, Elasticsearch, Meilisearch, and Typesense on a 7200 RPM hard drive to see if cheap storage works for search. Here is what happened, what broke, and why your index still belongs on an SSD."
tags:
- rust
- tantivy
- elasticsearch
- solr
- meilisearch
- typesense
- benchmarks
- storage
- performance
categories:
- Engineering
- Benchmarks
author: Naimur Hasan
header:
  image: "assets/images/blog/onubik-hdd-benchmarks-hero.jpg"
  teaser: "assets/images/blog/onubik-hdd-benchmarks-hero.jpg"
  og_image: "assets/images/blog/onubik-hdd-benchmarks-hero.jpg"
---

<style>
.content p, .post-content p {
  text-align: left;
}
.kpi-strip {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
  margin: 1.25rem 0 1.5rem;
}
@media (max-width: 720px) {
  .kpi-strip { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 440px) {
  .kpi-strip { grid-template-columns: 1fr; }
}
.kpi-card {
  background: var(--paper-sunk);
  border: 1px solid var(--rule);
  border-top: 2px solid var(--accent);
  border-radius: 6px;
  padding: 12px 14px;
}
.kpi-card.warn { border-top-color: var(--heart); }
.kpi-label {
  font-family: var(--mono);
  font-size: 0.68rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--ink-faint);
  margin: 0 0 6px;
}
.kpi-val {
  font-family: var(--mono);
  font-size: 1.15rem;
  font-weight: 600;
  color: var(--ink);
  margin: 0 0 4px;
}
.kpi-sub {
  font-size: 0.78rem;
  color: var(--ink-soft);
  margin: 0;
  line-height: 1.35;
}
.viz-box {
  background: var(--paper-sunk);
  border: 1px solid var(--rule);
  border-radius: 6px;
  padding: 16px 18px 14px;
  margin: 1.5rem 0;
}
.viz-title {
  font-family: var(--mono);
  font-size: 0.7rem;
  letter-spacing: 0.07em;
  text-transform: uppercase;
  color: var(--ink-faint);
  margin: 0 0 10px;
}
.viz-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin-bottom: 10px;
  font-family: var(--mono);
  font-size: 0.7rem;
  color: var(--ink-soft);
}
.viz-legend span { display: inline-flex; align-items: center; gap: 6px; }
.viz-swatch { width: 10px; height: 10px; border-radius: 2px; display: inline-block; }
.viz-note {
  font-size: 0.8rem;
  color: var(--ink-faint);
  margin: 10px 0 0;
  line-height: 1.45;
}
.viz-box svg { width: 100%; height: auto; display: block; }
.bench-wrap {
  overflow-x: auto;
  margin: 1rem 0 1.5rem;
}
.bench-wrap table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.74rem;
  font-variant-numeric: tabular-nums;
}
.bench-wrap th,
.bench-wrap td {
  white-space: nowrap;
  padding: 6px 7px;
}
</style>

> **TL;DR:** I tested five search engines on a cheap 7200 RPM hard drive to see if we could save money at large scale, and the disk punished every engine with a large index—Meilisearch grew 26&times; larger than Tantivy and slowed down to nearly two seconds on cold queries while Typesense got stuck completely. Hard drives are great for cheap backups, but your live search index still needs an SSD.

## Why I Tried Running Search on a Cheap Hard Drive

When you dream about building a search engine that can hold billions—or even trillions—of pages, the first thing that scares you is the storage bill. Hard drives (HDDs) are dirt cheap per terabyte, while fast NVMe SSDs cost real money. So while building my Rust search engine, **Onubik Search**, I wanted to test a simple question: *can you actually run live search on a cheap spinning disk?*

I took five popular search engines—**Tantivy**, **Apache Solr**, **Elasticsearch**, **Meilisearch**, and **Typesense**—and fed them the exact same 100,000 Wikipedia articles in English and Bangla. Every engine ran inside Docker with a 4 GB memory limit, and I moved Docker's virtual disk directly onto a 7200 RPM hard drive (`Toshiba HDWD110`) on a Ryzen 5 desktop.

![Onubik Search interface showing live query timing, Banglish/Bangla spelling suggestion, and Cached/Chunks/Terms debug links](/assets/images/blog/onubik-search-ui.png)

A spinning hard drive is actually very good at reading one big file in a straight line. The trouble starts when a program jumps around to different spots on the disk. On this drive, jumping around for small reads is **281&times; slower** than reading in a straight line. I wanted to see which search engines could survive that, and which ones would fall apart.

<div class="kpi-strip">
  <div class="kpi-card">
    <div class="kpi-label">Fastest Ingest</div>
    <div class="kpi-val">1,965 docs/s</div>
    <div class="kpi-sub">Tantivy finished in under a minute</div>
  </div>
  <div class="kpi-card">
    <div class="kpi-label">Index Size Spread</div>
    <div class="kpi-val">26.2&times;</div>
    <div class="kpi-sub">404 MB (Tantivy) vs 10,595 MB (Meilisearch)</div>
  </div>
  <div class="kpi-card">
    <div class="kpi-label">Cold p99 Range</div>
    <div class="kpi-val">106–1,745 ms</div>
    <div class="kpi-sub">Solr stayed fast; Meilisearch struggled</div>
  </div>
  <div class="kpi-card warn">
    <div class="kpi-label">Finished the Test</div>
    <div class="kpi-val">4 / 5</div>
    <div class="kpi-sub">Typesense froze and never recovered</div>
  </div>
</div>

---

## 1. A Quick Guide to the Terms & Engines

Before we look at the charts, here is what the labels in the tables mean in plain English:

* **Ingest:** How fast an engine reads your documents and saves them into its search index.
* **Cold vs. Warm:** **Cold** means we cleared the operating system's memory cache first so the engine was forced to read from the slow hard drive. **Warm** means the data was already sitting in RAM from an earlier search.
* **p50 / p90 / p99:** **p50** is the middle (typical) search speed. **p90** and **p99** show how slow the worst 10% and 1% of searches feel when things go wrong.
* **RSS:** How much RAM the search server holds onto while it is running.

And here are the five engines we put on the disk, along with when they came out and who uses them in the real world:

| Engine | Released | How It Works | Popular Users |
|---|---:|---|---|
| **Apache Solr 9.8** | 2004 | Java / Lucene index files | Netflix, Apple, eBay, Disney |
| **Elasticsearch 9.1.0** | 2010 | Java / Lucene + full JSON stored | Wikipedia, Uber, Slack, GitHub |
| **Tantivy 0.27** | 2017 | Rust / compact memory-mapped files | Quickwit, ParadeDB |
| **Meilisearch v1.13** | 2018 | Rust / LMDB database (`data.mdb`) | Hugging Face, Bookshop.org |
| **Typesense 28.0** | 2018 | C++ / lives in RAM + RocksDB | SaaS &amp; e-commerce storefronts |

---

## 2. The 5-Engine Results at a Glance

One lesson I learned the hard way during testing: most "cold" benchmarks on the internet are not actually cold. At first, I used Windows `RAMMap -Ew` to clear memory, and everything looked super fast—until I realized `-Ew` leaves the OS file cache untouched. Switching to `RAMMap -Et` truly emptied the file cache down to a few megabytes before every cold run, and suddenly the hard drive showed its real face.

<div class="bench-wrap">
<table>
  <thead>
    <tr>
      <th>Engine</th>
      <th style="text-align:right">Ingest</th>
      <th style="text-align:right">Index</th>
      <th style="text-align:right">Cold p50</th>
      <th style="text-align:right">Cold p90</th>
      <th style="text-align:right">Cold p99</th>
      <th style="text-align:right">Warm p50</th>
      <th style="text-align:right">RSS</th>
      <th style="text-align:right">QPS (1/8)</th>
      <th style="text-align:right">Top-1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Tantivy 0.27</strong></td>
      <td style="text-align:right"><strong>1,965/s</strong></td>
      <td style="text-align:right"><strong>404 MB</strong></td>
      <td style="text-align:right"><strong>18.8 ms</strong></td>
      <td style="text-align:right">102.4 ms</td>
      <td style="text-align:right">231.0 ms</td>
      <td style="text-align:right"><strong>3.1 ms</strong></td>
      <td style="text-align:right"><strong>13 MB</strong></td>
      <td style="text-align:right"><strong>88 / 705</strong></td>
      <td style="text-align:right">99%</td>
    </tr>
    <tr>
      <td><strong>Solr 9.8</strong></td>
      <td style="text-align:right">631/s</td>
      <td style="text-align:right">475 MB</td>
      <td style="text-align:right">22.5 ms</td>
      <td style="text-align:right"><strong>54.1 ms</strong></td>
      <td style="text-align:right"><strong>106.3 ms</strong></td>
      <td style="text-align:right">10.0 ms</td>
      <td style="text-align:right">2,371 MB</td>
      <td style="text-align:right">65 / 221</td>
      <td style="text-align:right"><strong>100%</strong></td>
    </tr>
    <tr>
      <td><strong>Elasticsearch 9.1</strong></td>
      <td style="text-align:right">266/s</td>
      <td style="text-align:right">1,339 MB</td>
      <td style="text-align:right">95.8 ms</td>
      <td style="text-align:right">158.7 ms</td>
      <td style="text-align:right">271.0 ms</td>
      <td style="text-align:right">9.5 ms</td>
      <td style="text-align:right">2,782 MB</td>
      <td style="text-align:right">15 / 398</td>
      <td style="text-align:right"><strong>100%</strong></td>
    </tr>
    <tr>
      <td><strong>Meilisearch 1.13</strong></td>
      <td style="text-align:right">72/s</td>
      <td style="text-align:right">10,595 MB</td>
      <td style="text-align:right">254.0 ms</td>
      <td style="text-align:right">709.9 ms</td>
      <td style="text-align:right">1,745.2 ms</td>
      <td style="text-align:right">8.4 ms</td>
      <td style="text-align:right">119 MB</td>
      <td style="text-align:right">5 / 383</td>
      <td style="text-align:right"><strong>100%</strong></td>
    </tr>
    <tr>
      <td><strong>Typesense 28.0</strong></td>
      <td style="text-align:right">&mdash;</td>
      <td style="text-align:right">&mdash;</td>
      <td style="text-align:right">&mdash;</td>
      <td style="text-align:right">&mdash;</td>
      <td style="text-align:right">&mdash;</td>
      <td style="text-align:right">&mdash;</td>
      <td style="text-align:right">&mdash;</td>
      <td style="text-align:right">&mdash;</td>
      <td style="text-align:right">&mdash;</td>
    </tr>
  </tbody>
</table>
</div>

---

## 3. Why Index Size Changed Everything

What shocked me most in this test was not who won—it was how differently these engines use disk space. For the exact same 100,000 articles, Tantivy needed only **404 MB**, while Meilisearch ballooned to **10,595 MB**. That is a **26&times;** difference.

<div class="viz-box">
  <div class="viz-title">Index Size on Disk — 100,000 Documents (26.2&times; Spread)</div>
  <svg viewBox="0 0 720 144" role="img" aria-label="Index size on disk comparison">
    <text x="115" y="26" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Tantivy</text>
    <rect x="125" y="10" width="18" height="22" rx="4" fill="#4f7cff"/>
    <text x="151" y="26" fill="var(--ink)" font-family="var(--mono)" font-size="11.5">404 MB (1.0&times;)</text>

    <text x="115" y="58" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Solr 9.8</text>
    <rect x="125" y="42" width="22" height="22" rx="4" fill="#8b5cf6"/>
    <text x="155" y="58" fill="var(--ink)" font-family="var(--mono)" font-size="11.5">475 MB (1.2&times;)</text>

    <text x="115" y="90" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Elasticsearch</text>
    <rect x="125" y="74" width="61" height="22" rx="4" fill="#e2a33c"/>
    <text x="194" y="90" fill="var(--ink)" font-family="var(--mono)" font-size="11.5">1,339 MB (3.3&times;)</text>

    <text x="115" y="122" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Meilisearch</text>
    <rect x="125" y="106" width="480" height="22" rx="4" fill="#e2574c"/>
    <text x="613" y="122" fill="var(--ink)" font-family="var(--mono)" font-size="11.5">10,595 MB (26.2&times;)</text>
  </svg>
  <p class="viz-note">Elasticsearch and Meilisearch also store the original document text inside their index folder, while Tantivy and Solr do not. Even so, Meilisearch's database is nearly 8&times; larger than Elasticsearch's.</p>
</div>

That size gap hit ingest speed just as hard. Tantivy chewed through all 100,000 documents in under a minute, while Meilisearch needed over 23 minutes of heavy disk writing to build all of its typo-tolerance and prefix-search trees.

<div class="viz-box">
  <div class="viz-title">Ingest Throughput — Documents per Second (higher is better)</div>
  <svg viewBox="0 0 720 144" role="img" aria-label="Ingest throughput comparison">
    <text x="115" y="26" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Tantivy</text>
    <rect x="125" y="10" width="480" height="22" rx="4" fill="#4f7cff"/>
    <text x="613" y="26" fill="var(--ink)" font-family="var(--mono)" font-size="11.5">1,965 docs/s (0.8 min)</text>

    <text x="115" y="58" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Solr 9.8</text>
    <rect x="125" y="42" width="154" height="22" rx="4" fill="#8b5cf6"/>
    <text x="287" y="58" fill="var(--ink)" font-family="var(--mono)" font-size="11.5">631 docs/s (2.6 min)</text>

    <text x="115" y="90" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Elasticsearch</text>
    <rect x="125" y="74" width="65" height="22" rx="4" fill="#e2a33c"/>
    <text x="198" y="90" fill="var(--ink)" font-family="var(--mono)" font-size="11.5">266 docs/s (6.3 min)</text>

    <text x="115" y="122" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Meilisearch</text>
    <rect x="125" y="106" width="18" height="22" rx="4" fill="#e2574c"/>
    <text x="151" y="122" fill="var(--ink)" font-family="var(--mono)" font-size="11.5">72 docs/s (23.3 min)</text>
  </svg>
</div>

---

## 4. How They Felt When the Cache Was Cold

Once a query is warm in memory, every single engine feels snappy and finishes in a few milliseconds. On a cold hard drive, though, the story flips completely.

<div class="viz-box">
  <div class="viz-title">Cold Latency (p50 / p90 / p99) on 7200 RPM HDD (ms, lower is better)</div>
  <div class="viz-legend">
    <span><i class="viz-swatch" style="background:#4f7cff"></i> Cold p50</span>
    <span><i class="viz-swatch" style="background:#e2a33c"></i> Cold p90</span>
    <span><i class="viz-swatch" style="background:#e2574c"></i> Cold p99</span>
  </div>
  <svg viewBox="0 0 720 180" role="img" aria-label="Cold latency p50 p90 p99 comparison">
    <text x="115" y="28" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Tantivy</text>
    <rect x="125" y="12" width="5" height="9" rx="2" fill="#4f7cff"/>
    <rect x="125" y="23" width="28" height="9" rx="2" fill="#e2a33c"/>
    <rect x="125" y="34" width="63" height="9" rx="2" fill="#e2574c"/>
    <text x="196" y="32" fill="var(--ink)" font-family="var(--mono)" font-size="11">18.8 / 102.4 / 231.0 ms (warm 3.1 ms)</text>

    <text x="115" y="72" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Solr 9.8</text>
    <rect x="125" y="56" width="6" height="9" rx="2" fill="#4f7cff"/>
    <rect x="125" y="67" width="15" height="9" rx="2" fill="#e2a33c"/>
    <rect x="125" y="78" width="29" height="9" rx="2" fill="#e2574c"/>
    <text x="162" y="76" fill="var(--ink)" font-family="var(--mono)" font-size="11">22.5 / 54.1 / 106.3 ms (warm 10.0 ms)</text>

    <text x="115" y="116" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Elasticsearch</text>
    <rect x="125" y="100" width="26" height="9" rx="2" fill="#4f7cff"/>
    <rect x="125" y="111" width="44" height="9" rx="2" fill="#e2a33c"/>
    <rect x="125" y="122" width="75" height="9" rx="2" fill="#e2574c"/>
    <text x="208" y="120" fill="var(--ink)" font-family="var(--mono)" font-size="11">95.8 / 158.7 / 271.0 ms (warm 9.5 ms)</text>

    <text x="115" y="160" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Meilisearch</text>
    <rect x="125" y="144" width="70" height="9" rx="2" fill="#4f7cff"/>
    <rect x="125" y="155" width="195" height="9" rx="2" fill="#e2a33c"/>
    <rect x="125" y="166" width="480" height="9" rx="2" fill="#e2574c"/>
    <text x="328" y="158" fill="var(--ink-soft)" font-family="var(--mono)" font-size="10.5">254.0 / 709.9 / 1,745.2 ms (warm 8.4 ms)</text>
  </svg>
</div>

<div class="viz-box">
  <div class="viz-title">Warm Throughput Scaling — Queries per Second (1 Client vs 8 Clients)</div>
  <div class="viz-legend">
    <span><i class="viz-swatch" style="background:#94a3b8"></i> 1 Client</span>
    <span><i class="viz-swatch" style="background:#4f7cff"></i> 8 Clients</span>
  </div>
  <svg viewBox="0 0 720 156" role="img" aria-label="QPS scaling 1 vs 8 clients">
    <text x="115" y="28" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Tantivy</text>
    <rect x="125" y="10" width="60" height="10" rx="2" fill="#94a3b8"/>
    <rect x="125" y="22" width="480" height="12" rx="2" fill="#4f7cff"/>
    <text x="613" y="31" fill="var(--ink)" font-family="var(--mono)" font-size="11">88 &rarr; 705 QPS</text>

    <text x="115" y="64" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Elasticsearch</text>
    <rect x="125" y="46" width="10" height="10" rx="2" fill="#94a3b8"/>
    <rect x="125" y="58" width="271" height="12" rx="2" fill="#4f7cff"/>
    <text x="404" y="67" fill="var(--ink)" font-family="var(--mono)" font-size="11">15 &rarr; 398 QPS</text>

    <text x="115" y="100" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Meilisearch</text>
    <rect x="125" y="82" width="4" height="10" rx="2" fill="#94a3b8"/>
    <rect x="125" y="94" width="261" height="12" rx="2" fill="#4f7cff"/>
    <text x="394" y="103" fill="var(--ink)" font-family="var(--mono)" font-size="11">5 &rarr; 383 QPS</text>

    <text x="115" y="136" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11.5" text-anchor="end">Solr 9.8</text>
    <rect x="125" y="118" width="44" height="10" rx="2" fill="#94a3b8"/>
    <rect x="125" y="130" width="150" height="12" rx="2" fill="#4f7cff"/>
    <text x="283" y="139" fill="var(--ink)" font-family="var(--mono)" font-size="11">65 &rarr; 221 QPS</text>
  </svg>
</div>

Watching each engine handle the slow disk told a clear story:

* **Tantivy** stayed tiny on disk and barely touched RAM, starting up in just a few seconds and scaling smoothly when eight clients searched at once.
* **Solr** was the biggest surprise on cold queries. Even though it took 15 seconds to boot its Java heap and held over 2 GB of RAM, its worst-case cold searches stayed the tightest of all.
* **Elasticsearch** felt heavy on this hardware. It took 43 seconds just to start up after a cache drop, and its typical cold search was roughly five times slower than Tantivy's.
* **Meilisearch** suffered the most from its own design here. Because its database file grew larger than the free memory cache, a cold query had to jump across the spinning disk over and over—making its slowest searches nearly two seconds long.
* **Typesense** never even made it to the finish line. It froze with `236` write batches stuck in line, zero CPU activity, and `5.8 GB` of free memory still sitting unused, until the health check timed out with `HTTP 503`. That taught me an important lesson: it wasn't out of memory at all, it had just jammed waiting on disk writes.

---

## 5. What I Learned (and What Is Still Missing)

This experiment changed my mind about how to build Onubik Search. Hard drives are wonderful for storing backups and raw downloads because they are cheap, and reading big files in a straight line is fast. But the moment an index starts jumping around on a spinning disk, performance falls off a cliff. Moving our live index and scratch space onto a single **1 TB NVMe SSD** solves the problem cleanly without needing an expensive multi-terabyte setup.

To be completely honest about the limits of this test: **100,000 documents is still small enough to fit inside RAM once warmed up.** Only Meilisearch outgrew the memory cache at this size. The real torture test—running all five engines at half a million documents or more so that even warm searches constantly fight for disk space—is still waiting to be run.

### How to Test Cold Speed Properly

If you ever benchmark your own search engine on Windows, don't trust a cold number unless you clear the OS standby cache (not `-Ew`, which only clears app memory) and verify it dropped:

```powershell
rammap -Et
```
