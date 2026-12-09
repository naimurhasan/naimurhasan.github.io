---
layout: post
title: "1TB of JSON in Under a Minute: Why Python Takes an Hour and simdjson Takes Seconds"
excerpt: "Benchmarking 8 JSON parsers on a 1 TB Wikidata dump (65M+ records): how SIMD vectorization and On-Demand parsing cut parse time from 1h 09m to 1m 48s."
tags:
- json
- simdjson
- python
- orjson
- performance
- benchmarks
- simd
categories:
- Engineering
- Benchmarks
author: Naimur Hasan
header:
  image: "assets/images/blog/1tb-json-parsing-hero.jpg"
  teaser: "assets/images/blog/1tb-json-parsing-hero.jpg"
  og_image: "assets/images/blog/1tb-json-parsing-hero.jpg"
---

<style>
.content p, .post-content p { text-align: left; }
.kpi-strip {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
  margin: 1.25rem 0 1.5rem;
}
@media (max-width: 720px) { .kpi-strip { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
@media (max-width: 440px) { .kpi-strip { grid-template-columns: 1fr; } }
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
.viz-box svg { width: 100%; height: auto; display: block; }
.bench-wrap { overflow-x: auto; margin: 1rem 0 1.5rem; }
.bench-wrap table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.78rem;
  font-variant-numeric: tabular-nums;
}
.bench-wrap th, .bench-wrap td { white-space: nowrap; padding: 7px 8px; }
</style>

**1 TB of Wikidata JSON. 65M+ records. Python `json`: 1h 09m. Multi-core `simdjson`: 1m 48s.**

That **38&times; speedup** has nothing to do with "C vs. Python" syntax—it comes down to CPU branch mispredictions, heap allocations, and whether your parser builds a full object tree for fields you never read. Inspired by [Lewis Menelaws' 1 TB JSON benchmark](https://www.youtube.com/watch?v=lZwEsLGBbOw) and [Daniel Lemire's `simdjson` architecture](https://github.com/simdjson/simdjson), here are the facts, visual metrics, and a 10-second mental model for how SIMD works.

<div class="kpi-strip">
  <div class="kpi-card">
    <div class="kpi-label">Workload</div>
    <div class="kpi-val">1 TB / 65M+</div>
    <div class="kpi-sub">Wikidata JSON dump records</div>
  </div>
  <div class="kpi-card warn">
    <div class="kpi-label">Python Baseline</div>
    <div class="kpi-val">1h 09m</div>
    <div class="kpi-sub">Built-in <code>json</code> (single-core DOM)</div>
  </div>
  <div class="kpi-card">
    <div class="kpi-label">Fastest Run</div>
    <div class="kpi-val">1m 48s</div>
    <div class="kpi-sub"><code>simdjson</code> across 20 CPU cores</div>
  </div>
  <div class="kpi-card">
    <div class="kpi-label">Speedup</div>
    <div class="kpi-val">~38&times;</div>
    <div class="kpi-sub">CPU ceiling &rarr; SSD read ceiling</div>
  </div>
</div>

> #### ⚡ Quick Pick Decision Rubric
> - **Stay in Python (APIs / ETL):** Use **`orjson`** — fastest drop-in, spec-compliant Rust-backed parser.
> - **Stay in Python (Huge NDJSON logs, few keys needed):** Use **`pysimdjson`** — SIMD structural scan without full Python dict bloat.
> - **100+ GB/s or Terabyte Scale:** Use **C++ `simdjson` (On-Demand + multi-core)** — skips unread subtrees and saturates NVMe bandwidth.
> - **Skip GPU (`cuDF`) if** your JSON is deeply nested or irregular — PCIe copy overhead eats the compute gain.

```mermaid
graph TD
    A["JSON Workload"] --> B{"Dataset > 10 GB?"}
    B -- "No" --> C["Python: orjson"]
    B -- "Yes" --> D{"Need all fields?"}
    D -- "Yes (full object)" --> E["Multi-core orjson / simdjson DOM"]
    D -- "No (selective keys)" --> F{"Language?"}
    F -- "Python" --> G["pysimdjson + multiprocessing"]
    F -- "C++ / Rust" --> H["simdjson On-Demand (20+ cores)"]
```

---

## 1. Visual Benchmark: 8 Approaches on 1 TB

The gap between naive parsing and SIMD-accelerated parsing is not linear—it is an order-of-magnitude cliff.

<div class="viz-box">
  <div class="viz-title">1 TB Wikidata Parse Time: Baseline vs. Multi-Core SIMD (Lower is Faster)</div>
  <svg viewBox="0 0 680 190" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="1 TB JSON Parse Time Comparison">
    <!-- Grid -->
    <line x1="175" y1="20" x2="175" y2="155" stroke="var(--rule)" stroke-width="1"/>
    <line x1="300" y1="20" x2="300" y2="155" stroke="var(--rule)" stroke-dasharray="3,3" stroke-width="1"/>
    <line x1="425" y1="20" x2="425" y2="155" stroke="var(--rule)" stroke-dasharray="3,3" stroke-width="1"/>
    <line x1="550" y1="20" x2="550" y2="155" stroke="var(--rule)" stroke-dasharray="3,3" stroke-width="1"/>

    <!-- Row 1: Python json (69 min) -->
    <text x="165" y="47" text-anchor="end" fill="var(--ink)" font-family="var(--mono)" font-size="12" font-weight="600">Python json</text>
    <rect x="175" y="32" width="415" height="22" rx="3" fill="var(--heart)" opacity="0.88"/>
    <text x="598" y="47" fill="var(--ink)" font-family="var(--mono)" font-size="12" font-weight="600">69.0 min (1h 09m)</text>

    <!-- Row 2: C / Python fast DOM tier -->
    <text x="165" y="87" text-anchor="end" fill="var(--ink)" font-family="var(--mono)" font-size="12">ujson / orjson / cJSON</text>
    <rect x="175" y="72" width="120" height="22" rx="3" fill="var(--ink-faint)" opacity="0.55"/>
    <text x="303" y="87" fill="var(--ink-soft)" font-family="var(--mono)" font-size="11">C / Rust DOM tier (single-core bound)</text>

    <!-- Row 3: simdjson 20-core (1.8 min) -->
    <text x="165" y="127" text-anchor="end" fill="var(--ink)" font-family="var(--mono)" font-size="12" font-weight="600">simdjson (20 cores)</text>
    <rect x="175" y="112" width="12" height="22" rx="2" fill="var(--accent)"/>
    <text x="195" y="127" fill="var(--accent)" font-family="var(--mono)" font-size="12" font-weight="700">1.8 min (1m 48s) — 38&times; faster</text>

    <!-- Axis labels -->
    <text x="175" y="175" text-anchor="middle" fill="var(--ink-faint)" font-family="var(--mono)" font-size="10">0m</text>
    <text x="300" y="175" text-anchor="middle" fill="var(--ink-faint)" font-family="var(--mono)" font-size="10">20m</text>
    <text x="425" y="175" text-anchor="middle" fill="var(--ink-faint)" font-family="var(--mono)" font-size="10">40m</text>
    <text x="550" y="175" text-anchor="middle" fill="var(--ink-faint)" font-family="var(--mono)" font-size="10">60m</text>
  </svg>
</div>

<div class="bench-wrap">
  <table>
    <thead>
      <tr>
        <th>Parser / Approach</th>
        <th>Core Tech</th>
        <th>Strategy</th>
        <th>Multi-Core</th>
        <th>Primary Bottleneck</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Python <code>json</code></strong></td>
        <td>C extension + PyObjects</td>
        <td>Full DOM tree</td>
        <td>No (GIL)</td>
        <td>Python dict/string allocation + branching</td>
      </tr>
      <tr>
        <td><strong><code>ujson</code></strong></td>
        <td>C</td>
        <td>Full DOM tree</td>
        <td>No (GIL)</td>
        <td>PyObject creation overhead</td>
      </tr>
      <tr>
        <td><strong><code>orjson</code></strong></td>
        <td>Rust</td>
        <td>Fast DOM</td>
        <td>Via multiprocessing</td>
        <td>Still materializes full Python dicts</td>
      </tr>
      <tr>
        <td><strong><code>cJSON</code></strong></td>
        <td>ANSI C</td>
        <td>Linked-list DOM</td>
        <td>Manual</td>
        <td>Byte-by-byte loop + malloc per node</td>
      </tr>
      <tr>
        <td><strong><code>pysimdjson</code></strong></td>
        <td>C++ SIMD + Python</td>
        <td>Lazy / DOM</td>
        <td>Via multiprocessing</td>
        <td>Python boundary crossing on small keys</td>
      </tr>
      <tr>
        <td><strong>GPU (<code>cuDF</code>)</strong></td>
        <td>CUDA DataFrames</td>
        <td>Columnar GPU</td>
        <td>GPU SMs</td>
        <td>PCIe transfer + irregular nested schemas</td>
      </tr>
      <tr>
        <td><strong>Parallel Wrappers</strong></td>
        <td>Chunked workers</td>
        <td>Split NDJSON</td>
        <td>Yes (N cores)</td>
        <td>Process IPC &amp; disk seek contention</td>
      </tr>
      <tr>
        <td><strong><code>simdjson</code> (C++)</strong></td>
        <td>AVX2 / NEON SIMD</td>
        <td>On-Demand</td>
        <td>Yes (20+ cores)</td>
        <td><strong>NVMe / SSD read bandwidth</strong></td>
      </tr>
    </tbody>
  </table>
</div>

---

## 2. How SIMD Works (Explained So Anyone Can Picture It)

Think of a **1 TB JSON file** like a giant warehouse full of closed boxes.

- **Normal Parser (1 letter at a time):** Like reading a book by pointing at **one letter at a time** with your finger and asking: *"Is this a quote? Is this a comma? Is this a bracket?"* Millions of tiny stop-and-go questions stall the CPU.
- **SIMD (64-Window X-Ray Stamp):** **SIMD** (*Single Instruction, Multiple Data*) is like pressing a **64-window X-ray stamp** onto an entire line of text at once. In **one single CPU instruction**, every `"`, `{`, `}`, `:`, and `,` lights up simultaneously—zero guessing, zero stopping.
- **On-Demand (Skip the Rest):** Instead of unpacking every box in the warehouse (building a full DOM tree in RAM), `simdjson` uses those lit-up markers to jump straight to the **one field** you asked for.

<div class="viz-box">
  <div class="viz-title">1-by-1 Finger Reading vs. 64-Byte SIMD X-Ray Stamp</div>
  <svg viewBox="0 0 680 220" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Normal 1-by-1 parsing vs 64-byte SIMD stamp">
    <!-- Top: Normal Parser -->
    <text x="16" y="26" fill="var(--heart)" font-family="var(--mono)" font-size="12" font-weight="700">NORMAL PARSER: 1 Byte = 1 Question (Slow Stop-and-Go)</text>
    <rect x="16" y="38" width="648" height="44" rx="5" fill="var(--paper)" stroke="var(--rule)"/>
    <text x="30" y="65" fill="var(--ink)" font-family="var(--mono)" font-size="14" letter-spacing="2">{"id":"Q42","name":"Douglas Adams"}</text>
    <!-- Little check arrows -->
    <text x="30" y="96" fill="var(--heart)" font-family="var(--mono)" font-size="10">&uarr; if?  &uarr; if?  &uarr; if?  &uarr; if?  &uarr; if?  &uarr; if?  &uarr; if?  &uarr; CPU guesses wrong &rarr; pipeline flush</text>

    <!-- Divider -->
    <line x1="16" y1="112" x2="664" y2="112" stroke="var(--rule)" stroke-dasharray="4,4"/>

    <!-- Bottom: SIMD Stamp -->
    <text x="16" y="136" fill="var(--accent)" font-family="var(--mono)" font-size="12" font-weight="700">SIMD STAMP: 64 Bytes in 1 CPU Instruction (Zero Guessing)</text>
    <rect x="16" y="148" width="648" height="44" rx="5" fill="var(--paper)" stroke="var(--accent)" stroke-width="1.5"/>
    <text x="30" y="175" fill="var(--ink)" font-family="var(--mono)" font-size="14" letter-spacing="2">{"id":"Q42","name":"Douglas Adams"}</text>
    <!-- Highlight markers -->
    <rect x="28" y="153" width="12" height="32" rx="2" fill="var(--accent)" opacity="0.22"/>
    <rect x="40" y="153" width="12" height="32" rx="2" fill="var(--accent)" opacity="0.22"/>
    <rect x="75" y="153" width="12" height="32" rx="2" fill="var(--accent)" opacity="0.22"/>
    <rect x="87" y="153" width="12" height="32" rx="2" fill="var(--accent)" opacity="0.22"/>
    <rect x="99" y="153" width="12" height="32" rx="2" fill="var(--accent)" opacity="0.22"/>
    <rect x="147" y="153" width="12" height="32" rx="2" fill="var(--accent)" opacity="0.22"/>
    <rect x="159" y="153" width="12" height="32" rx="2" fill="var(--accent)" opacity="0.22"/>
    <text x="30" y="208" fill="var(--accent)" font-family="var(--mono)" font-size="10.5" font-weight="600">All quotes, braces, colons &amp; commas light up at once &rarr; On-Demand jumps straight to "name"</text>
  </svg>
</div>

---

## 3. Three Hardware Bottlenecks (Facts Only)

1. **Branch Misprediction:** Classic parsers run `if/else` on every byte. When JSON structure changes unpredictably, modern CPUs flush their instruction pipeline—burning 15–20 cycles per miss.
2. **DOM Allocation Tax:** Creating a full dictionary/hash-map for 65M records allocates billions of heap objects. On-Demand parsing reads **only** the bytes your query touches.
3. **The NVMe Wall:** As Daniel Lemire notes, once SIMD + On-Demand parsing scales across cores (pushing 100+ GiB/s in research setups), **your SSD/NVMe read speed—not the CPU—becomes the bottleneck**.

---

## 4. Test It Locally in 30 Seconds

Run this on a sample NDJSON file to see the gap between `json`, `orjson`, and `pysimdjson` on your own CPU:

```python
import json, time
import orjson, simdjson

# Generate 200,000 JSON lines (~25 MB)
lines = [b'{"id":42,"name":"Douglas Adams","tags":["scifi","comedy","42"]}\n'] * 200_000
parser = simdjson.Parser()

for name, fn in [
    ("stdlib json", lambda b: json.loads(b)["name"]),
    ("orjson",      lambda b: orjson.loads(b)["name"]),
    ("pysimdjson",  lambda b: parser.parse(b)["name"]),
]:
    t0 = time.perf_counter()
    for line in lines:
        _ = fn(line)
    print(f"{name:12s}: {time.perf_counter() - t0:.3f}s")
```

For multi-terabyte files, skip Python loops entirely: split by newline boundaries and feed chunks to **C++ `simdjson` On-Demand** across all physical cores.
