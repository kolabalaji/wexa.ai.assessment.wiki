<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CognoDB Cloud vs. Managed Graph Database Platforms — A Benchmark Comparison</h1>
<p>A reproducible, honest benchmark comparing <strong>CognoDB Cloud</strong> against four other graph database platforms on identical hardware tiers, the same dataset, and the same query workloads.</p>
<blockquote>
<p><strong>Full setup instructions:</strong> see <a href="https://claude.ai/chat/SETUP.md">SETUP.md</a>
<strong>Raw results:</strong> see <a href="https://claude.ai/chat/results"><code>results/</code></a>
<strong>This README's results tables are auto-generated</strong> by <code>generate_readme_tables.py</code> — see <a href="https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#reproducing-the-results">Reproducing the Results</a> below.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#platforms-compared">Platforms Compared</a></li>
<li><a href="https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#why-these-platforms">Why These Platforms</a></li>
<li><a href="https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#fairness--resource-parity">Fairness &amp; Resource Parity</a></li>
<li><a href="https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#dataset">Dataset</a></li>
<li><a href="https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#methodology">Methodology</a></li>
<li><a href="https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#reproducing-the-results">Reproducing the Results</a></li>
<li><a href="https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#results">Results</a></li>
<li><a href="https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#analysis">Analysis</a></li>
<li><a href="https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#caveats--honest-limitations">Caveats &amp; Honest Limitations</a></li>
<li><a href="https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#repository-structure">Repository Structure</a></li>
</ul>
<hr>
<h2>Overview</h2>
<p>This repository benchmarks <strong>CognoDB Cloud</strong> against four other managed (or resource-matched self-hosted) graph database platforms, measuring:</p>
<ul>
<li>Data ingest throughput</li>
<li>1-hop, 2-hop, and 3-hop traversal latency (p50 / p95)</li>
<li>Point lookup and indexed/filtered lookup latency (p50 / p95)</li>
<li>Aggregation query latency (p50 / p95)</li>
<li>Concurrent read/write throughput under sustained load</li>
</ul>
<p>The goal is <strong>methodology and honesty, not a "winner."</strong> Every platform runs on the smallest/free tier available, against the identical dataset, with the same logical queries translated per query language.</p>
<hr>
<h2>Platforms Compared</h2>

Platform | Query Language | Protocol | Tier Type
-- | -- | -- | --
CognoDB Cloud | Cypher | Bolt | Free (c0 instance)
Neo4j AuraDB / Memgraph Cloud | Cypher | Bolt (self-signed cert) | Free tier
ArangoDB Oasis | AQL | HTTP/REST | Free trial credits
Neo4j (self-hosted, Docker) | Cypher | Bolt | Resource-capped to match CognoDB's tier


&lt;!-- END OF AUTO-GENERATED SECTION --&gt;
<hr>
<h2>Analysis</h2>
<p><em>Fill in after running the full benchmark suite. Suggested structure:</em></p>
<ul>
<li><strong>Which platform was fastest for traversals, and a plausible reason why</strong> (e.g. in-memory vs. disk-backed architecture, index strategy, network hop to the free-tier region).</li>
<li><strong>How ingest throughput varied</strong>, and whether that correlates with the platform's storage engine or batching support.</li>
<li><strong>What the concurrent workload revealed</strong> about free-tier throttling — did any platform's throughput degrade under 10 concurrent clients in a way single-client tests didn't show?</li>
<li><strong>Where the self-hosted Neo4j instance placed</strong> relative to the managed platforms at matched specs — this is one of the more interesting data points in this benchmark, since it isolates "managed service overhead" from raw database performance.</li>
</ul>
<p>Keep this section evidence-based — tie every claim back to a specific number in the Results tables above rather than general impressions.</p>
<hr>
<h2>Caveats &amp; Honest Limitations</h2>
<ul>
<li><strong>Free-tier vs. trial-credit asymmetry</strong>: ArangoDB Oasis was tested on trial credits rather than a perpetual free tier like CognoDB, Memgraph, and the self-hosted instance. Credit expiry and any throttling behavior differ from a true "free forever" tier — noted here rather than hidden.</li>
<li><strong>TLS handling differs by client library</strong>: Memgraph Cloud uses a self-signed certificate. The <code>gqlalchemy</code> client (used for loading) handles this via <code>encrypted=True</code>; the raw <code>neo4j</code> driver (used for benchmarking) required the explicit <code>bolt+ssc://</code> URI scheme instead of <code>bolt+s://</code>, which enforces strict CA verification and would otherwise fail. Both approaches result in an encrypted connection — this is a client-library quirk, not a security difference.</li>
<li><strong>Docker resource capping is not disk-complete</strong>: the self-hosted Neo4j container caps CPU and RAM via Docker's <code>--cpus</code>/<code>--memory</code> flags, but does not enforce a hard disk quota at the volume level (true disk quotas require filesystem-level configuration, e.g. XFS project quotas, which was out of scope here). Disk parity is instead maintained by keeping the dataset small enough (~120k relationships) to stay well under every platform's smallest storage tier regardless.</li>
<li><strong>Query language translation is not always 1:1</strong>: ArangoDB's AQL traversal and aggregation queries are idiomatically different from Cypher's <code>*N</code>-hop syntax and <code>MATCH</code>-based aggregation — the <em>logical</em> query (same hop depth, same aggregation target) is preserved, but the underlying execution plans are not directly comparable operation-for-operation.</li>
<li><strong>ArangoDB's concurrency test uses per-thread connections</strong> rather than a shared connection pool, since <code>python-arango</code>'s client is not guaranteed thread-safe — this may introduce marginally higher per-worker connection overhead for ArangoDB's concurrent workload relative to the Bolt-based platforms' session pooling.</li>
<li><em>(Add any additional caveats you observe during your actual run — timeouts, unexpected throttling, retries needed, etc. Per the assignment: "Honest caveats earn credit; hidden ones lose it.")</em></li>
</ul>
<hr>
<h2>Repository Structure</h2>
<pre><code>.
├── README.md                      # this file
├── SETUP.md                       # full setup instructions for all 4 platforms
├── requirements.txt                # pinned Python dependencies
├── .env.example                    # template for required environment variables
├── data/
│   ├── nodes.csv                   # trimmed SNAP soc-Pokec node list
│   └── edges.csv                   # trimmed SNAP soc-Pokec relationship list
├── loader_cognodb.py
├── loader_memgraph.py
├── loader_arango.py
├── loader_neo4j_local.py
├── benchmark_cypher.py             # CognoDB, Memgraph, Neo4j-Local
├── benchmark_arango.py
├── generate_readme_tables.py       # regenerates the Results section above
├── scripts/
│   ├── test_cognodb.py
│   ├── test_memgraph.py
│   ├── test_arango.py
│   └── test_neo4j_local.py
└── results/
    ├── load_result_cognodb.json
    ├── load_result_memgraph.json
    ├── load_result_arangodb.json
    ├── load_result_neo4j_local.json
    ├── benchmark_results_cypher.json
    ├── benchmark_results_arangodb.json
    └── RESULTS_TABLES.md           # auto-generated, pasted into this README
</code></pre>
<hr>
<h2>Security Note</h2>
<p>No passwords, connection URIs, or CA certificates are committed to this repository. All credentials are read from environment variables via a local <code>.env</code> file (see <code>.env.example</code> for the required keys), which is excluded via <code>.gitignore</code>.</p></body></html><!--EndFragment-->
</body>
</html># CognoDB Cloud vs. Managed Graph Database Platforms — A Benchmark Comparison

A reproducible, honest benchmark comparing **CognoDB Cloud** against four other graph database platforms on identical hardware tiers, the same dataset, and the same query workloads.

> **Full setup instructions:** see [[SETUP.md](https://claude.ai/chat/SETUP.md)](./SETUP.md)
> **Raw results:** see [`[results/](https://claude.ai/chat/results)`](./results)
> **This README's results tables are auto-generated** by `generate_readme_tables.py` — see [[Reproducing the Results](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#reproducing-the-results)](#reproducing-the-results) below.

---

## Table of Contents

- [[Overview](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#overview)](#overview)
- [[Platforms Compared](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#platforms-compared)](#platforms-compared)
- [[Why These Platforms](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#why-these-platforms)](#why-these-platforms)
- [[Fairness & Resource Parity](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#fairness--resource-parity)](#fairness--resource-parity)
- [[Dataset](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#dataset)](#dataset)
- [[Methodology](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#methodology)](#methodology)
- [[Reproducing the Results](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#reproducing-the-results)](#reproducing-the-results)
- [[Results](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#results)](#results)
- [[Analysis](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#analysis)](#analysis)
- [[Caveats & Honest Limitations](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#caveats--honest-limitations)](#caveats--honest-limitations)
- [[Repository Structure](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#repository-structure)](#repository-structure)

---

## Overview

This repository benchmarks **CognoDB Cloud** against four other managed (or resource-matched self-hosted) graph database platforms, measuring:

- Data ingest throughput
- 1-hop, 2-hop, and 3-hop traversal latency (p50 / p95)
- Point lookup and indexed/filtered lookup latency (p50 / p95)
- Aggregation query latency (p50 / p95)
- Concurrent read/write throughput under sustained load

The goal is **methodology and honesty, not a "winner."** Every platform runs on the smallest/free tier available, against the identical dataset, with the same logical queries translated per query language.

---

## Platforms Compared

| Platform | Query Language | Protocol | Tier Type |
|---|---|---|---|
| **CognoDB Cloud** | Cypher | Bolt | Free (c0 instance) |
| **Neo4j AuraDB / Memgraph Cloud** | Cypher | Bolt (self-signed cert) | Free tier |
| **ArangoDB Oasis** | AQL | HTTP/REST | Free trial credits |
| **Neo4j (self-hosted, Docker)** | Cypher | Bolt | Resource-capped to match CognoDB's tier |

*(Update platform names above to match your final selection if it differs.)*

---

## Why These Platforms

- **CognoDB** — required by the assignment.
- **Memgraph Cloud** — Bolt/Cypher-compatible, minimizing query-translation risk and letting us isolate performance differences that come from the database engine (in-memory vs. disk-based) rather than query-language differences.
- **ArangoDB Oasis** — a genuinely different query language (AQL) and multi-model architecture, giving the comparison breadth rather than five near-identical Cypher clones.
- **Self-hosted Neo4j (Docker, resource-capped)** — a direct "managed free tier vs. self-hosted at identical specs" comparison point, which is otherwise impossible to isolate when comparing only managed cloud offerings against each other.

---

## Fairness & Resource Parity

Per the assignment's fairness requirement, every platform runs on equivalent resources. Actual advertised/configured specs:

| Platform | vCPU | RAM | Storage | Notes |
|---|---|---|---|---|
| CognoDB | 0.5 (burstable) | 256 MB | 1 GB | Free tier |
| Memgraph Cloud | *fill in* | *fill in* | *fill in* | Free tier |
| ArangoDB Oasis | *fill in* | *fill in* | *fill in* | Trial credits |
| Neo4j (local, Docker) | 0.5 (capped via `--cpus`) | 256 MB (capped via `--memory`) | Not hard-capped — see caveat below | Self-hosted |

All platforms use the **same client machine, region proximity where selectable, and the same dataset**. See [[Caveats](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#caveats--honest-limitations)](#caveats--honest-limitations) for exceptions and why they exist.

---

## Dataset

**Source:** [[SNAP soc-Pokec social network](https://snap.stanford.edu/data/soc-pokec.html)](https://snap.stanford.edu/data/soc-pokec.html), Stanford Network Analysis Project.

**Size used:** first 120,000 directed relationships from the full dataset, plus their induced node set.

- Nodes: *fill in exact count from `data/nodes.csv`*
- Relationships: 120,000

**Load method:** identical CSV files (`data/nodes.csv`, `data/edges.csv`) loaded into every platform via each platform's official driver, using batched inserts (2,000 records per batch — `UNWIND` for Cypher platforms, `insert_many()` for ArangoDB) rather than row-by-row inserts, to reflect a realistic bulk-load pattern.

---

## Methodology

1. **Load** — identical dataset loaded into every platform via `loader_*.py` scripts. Each loader clears prior data, creates an index on the node ID field, loads nodes then edges, and verifies final counts against what was inserted.
2. **Warm-up** — 10 throwaway query executions per workload before any measurement begins.
3. **Measurement** — 100 iterations per read workload, timed individually, from a randomly sampled set of 200 start nodes (resampled per platform run).
4. **Percentiles** — p50 and p95 computed directly from the recorded per-query latencies (milliseconds), not just averages.
5. **Concurrent workload** — 10 concurrent clients, 30 seconds, 80% read / 20% write mix, each client using its own database connection.
6. **Everything is scripted** — no manual query execution; `loader_*.py` and `benchmark_*.py` run the entire process end-to-end per platform.

---

## Reproducing the Results

**1. Complete setup for all four platforms** — see [[SETUP.md](https://claude.ai/chat/SETUP.md)](./SETUP.md).

**2. Load the dataset into every platform:**
```bash
python3 loader_cognodb.py
python3 loader_memgraph.py
python3 loader_arango.py
python3 loader_neo4j_local.py
```

**3. Run the benchmarks:**
```bash
python3 benchmark_cypher.py   # CognoDB, Memgraph, Neo4j-Local
python3 benchmark_arango.py   # ArangoDB
```

**4. Regenerate this README's results tables:**
```bash
python3 generate_readme_tables.py > results/RESULTS_TABLES.md
```
Paste the output into the [[Results](https://claude.ai/chat/c5f19c11-729d-4995-947c-d2cd856d7728#results)](#results) section below, replacing the existing tables.

All raw results are also saved as JSON in `results/` for anyone who wants to re-analyze the numbers directly rather than trusting the formatted tables.

---

## Results

*Generated by `generate_readme_tables.py`. Regenerate anytime with the same command after re-running the loaders/benchmarks.*

<!-- PASTE THE OUTPUT OF generate_readme_tables.py BELOW THIS LINE -->
<!-- Run: python3 generate_readme_tables.py > results/RESULTS_TABLES.md -->
<!-- then paste that file's contents here, replacing this placeholder block -->

### Data Loading

| Platform | Nodes | Relationships | Node Load Time | Nodes/sec | Rel Load Time | Rels/sec |
|---|---|---|---|---|---|---|
| CognoDB | *pending* | | | | | |
| Memgraph | *pending* | | | | | |
| Neo4j-Local | *pending* | | | | | |
| ArangoDB | *pending* | | | | | |

### Traversal Latency (p50 / p95, ms)

| Platform | 1-hop | 2-hop | 3-hop |
|---|---|---|---|
| CognoDB | *pending* | | |
| Memgraph | *pending* | | |
| Neo4j-Local | *pending* | | |
| ArangoDB | *pending* | | |

### Lookup & Aggregation Latency (p50 / p95, ms)

| Platform | Point Lookup | Indexed Lookup | Aggregation |
|---|---|---|---|
| CognoDB | *pending* | | |
| Memgraph | *pending* | | |
| Neo4j-Local | *pending* | | |
| ArangoDB | *pending* | | |

*For Cypher-family platforms (CognoDB, Memgraph, Neo4j-Local), the point lookup query already uses the `Person.id` index, so no separate indexed-lookup number is reported. ArangoDB's point lookup uses the primary `_key` path, while its indexed lookup exercises a separate persistent index — these are architecturally different read paths, noted here for fairness.*

### Concurrent Read/Write Throughput

| Platform | Clients | Duration | Read/Write Mix | Total Ops | Queries/sec |
|---|---|---|---|---|---|
| CognoDB | *pending* | | | | |
| Memgraph | *pending* | | | | |
| Neo4j-Local | *pending* | | | | |
| ArangoDB | *pending* | | | | |

<!-- END OF AUTO-GENERATED SECTION -->

---

## Analysis

*Fill in after running the full benchmark suite. Suggested structure:*

- **Which platform was fastest for traversals, and a plausible reason why** (e.g. in-memory vs. disk-backed architecture, index strategy, network hop to the free-tier region).
- **How ingest throughput varied**, and whether that correlates with the platform's storage engine or batching support.
- **What the concurrent workload revealed** about free-tier throttling — did any platform's throughput degrade under 10 concurrent clients in a way single-client tests didn't show?
- **Where the self-hosted Neo4j instance placed** relative to the managed platforms at matched specs — this is one of the more interesting data points in this benchmark, since it isolates "managed service overhead" from raw database performance.

Keep this section evidence-based — tie every claim back to a specific number in the Results tables above rather than general impressions.

---

## Caveats & Honest Limitations

- **Free-tier vs. trial-credit asymmetry**: ArangoDB Oasis was tested on trial credits rather than a perpetual free tier like CognoDB, Memgraph, and the self-hosted instance. Credit expiry and any throttling behavior differ from a true "free forever" tier — noted here rather than hidden.
- **TLS handling differs by client library**: Memgraph Cloud uses a self-signed certificate. The `gqlalchemy` client (used for loading) handles this via `encrypted=True`; the raw `neo4j` driver (used for benchmarking) required the explicit `bolt+ssc://` URI scheme instead of `bolt+s://`, which enforces strict CA verification and would otherwise fail. Both approaches result in an encrypted connection — this is a client-library quirk, not a security difference.
- **Docker resource capping is not disk-complete**: the self-hosted Neo4j container caps CPU and RAM via Docker's `--cpus`/`--memory` flags, but does not enforce a hard disk quota at the volume level (true disk quotas require filesystem-level configuration, e.g. XFS project quotas, which was out of scope here). Disk parity is instead maintained by keeping the dataset small enough (~120k relationships) to stay well under every platform's smallest storage tier regardless.
- **Query language translation is not always 1:1**: ArangoDB's AQL traversal and aggregation queries are idiomatically different from Cypher's `*N`-hop syntax and `MATCH`-based aggregation — the *logical* query (same hop depth, same aggregation target) is preserved, but the underlying execution plans are not directly comparable operation-for-operation.
- **ArangoDB's concurrency test uses per-thread connections** rather than a shared connection pool, since `python-arango`'s client is not guaranteed thread-safe — this may introduce marginally higher per-worker connection overhead for ArangoDB's concurrent workload relative to the Bolt-based platforms' session pooling.
- *(Add any additional caveats you observe during your actual run — timeouts, unexpected throttling, retries needed, etc. Per the assignment: "Honest caveats earn credit; hidden ones lose it.")*

---

## Repository Structure

```
.
├── README.md                      # this file
├── SETUP.md                       # full setup instructions for all 4 platforms
├── requirements.txt                # pinned Python dependencies
├── .env.example                    # template for required environment variables
├── data/
│   ├── nodes.csv                   # trimmed SNAP soc-Pokec node list
│   └── edges.csv                   # trimmed SNAP soc-Pokec relationship list
├── loader_cognodb.py
├── loader_memgraph.py
├── loader_arango.py
├── loader_neo4j_local.py
├── benchmark_cypher.py             # CognoDB, Memgraph, Neo4j-Local
├── benchmark_arango.py
├── generate_readme_tables.py       # regenerates the Results section above
├── scripts/
│   ├── test_cognodb.py
│   ├── test_memgraph.py
│   ├── test_arango.py
│   └── test_neo4j_local.py
└── results/
    ├── load_result_cognodb.json
    ├── load_result_memgraph.json
    ├── load_result_arangodb.json
    ├── load_result_neo4j_local.json
    ├── benchmark_results_cypher.json
    ├── benchmark_results_arangodb.json
    └── RESULTS_TABLES.md           # auto-generated, pasted into this README
```

---

## Security Note

No passwords, connection URIs, or CA certificates are committed to this repository. All credentials are read from environment variables via a local `.env` file (see `.env.example` for the required keys), which is excluded via `.gitignore`.
