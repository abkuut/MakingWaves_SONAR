# 🌊 Sonar — Open Analytics for the XRP Ledger

> **Make waves. We'll detect them.**
>
> Sonar is an open, XRPL-native analytics platform — dApp rankings, ecosystem metrics, and custom dashboards — built for the [Make Waves on XRPL](https://hackathons.xrpl-commons.org/hackathons/make-waves-041f8ce6) buildathon (21 June – 21 September 2026).

**Status:** 🧭 Concept / pre-build. This repository currently contains the idea and plan only. Code lands here as we ship toward mainnet.

---

## The Problem

The XRP Ledger processes hundreds of thousands of transactions a day — payments, DEX trades, AMM swaps, NFT mints, RLUSD flows — and a growing wave of new dApps is launching on top of it. Yet there is **no XRPL-native equivalent of DappRadar or Dune Analytics**:

- **Users** can't easily discover which XRPL dApps are alive, growing, or trustworthy.
- **Builders** can't measure or showcase their own traction without writing bespoke indexing code.
- **The ecosystem** (investors, media, XRPL Commons itself) lacks a shared, transparent source of truth for on-chain activity.

Existing multi-chain platforms treat XRPL as an afterthought: coverage is shallow, XRPL-specific primitives (native DEX order books, AMMs, trust lines, MPTs, hooks/escrows) are invisible, and custom querying is nonexistent.

This gap is formally recognised by the community. Sonar targets:

| Registry ID | Opportunity | Type | Tier |
|---|---|---|---|
| **OPP-019** | *XRPL-Native dApp Analytics — DappRadar + Dune combined: rankings + custom dashboards* | `APP` | `HIGH` |
| **OPP-053** | *XRPL Transaction Indexer — TheGraph-equivalent backend powering analytics and dApps* | `TOOL` | `MEDIUM` |

(from [XRPL-Commons/community-ideas → make-waves](https://github.com/XRPL-Commons/community-ideas/blob/main/make-waves/index.md))

Both are tagged as ecosystem-wide multipliers: analytics doesn't compete with other XRPL projects — **it makes all of them more visible.**

## The Idea

Sonar is two layers, shipped in order:

### 1. Sonar Rankings (the DappRadar layer)
A public, live leaderboard of XRPL dApps and protocols. For each project:

- **Daily / weekly active wallets** — unique accounts interacting with the project's addresses
- **Transaction counts** by type (Payment, OfferCreate, AMM ops, NFT ops, MPT ops…)
- **Volume** in XRP and RLUSD terms
- **Growth trends** — 7-day and 30-day deltas, sparklines, momentum flags
- **Health signals** — retention of active wallets, concentration (is activity 5 whales or 5,000 users?)

No login required. Anyone can see, at a glance, what's actually happening on XRPL.

### 2. Sonar Dashboards (the Dune layer)
Composable custom dashboards over indexed XRPL data:

- A curated library of **prebuilt metric blocks** (charts, counters, tables) that anyone can assemble into a dashboard for any account set, token, or dApp — no SQL required at first
- **Shareable public dashboard URLs**, so builders can embed live traction metrics in their own READMEs, pitch decks, and grant applications
- A query layer for power users in a later phase

### The on-chain component
Sonar isn't just an observer — it participates:

- **On-chain dashboard anchoring:** publishing a dashboard writes a lightweight XRPL transaction (memo-anchored hash), making every published dashboard a verifiable, timestamped on-chain artifact.
- **Micro-payments for premium API access:** programmatic access to Sonar's indexed data is metered via small XRP/RLUSD payments — a working demonstration of XRPL as machine-payment rails.

This gives Sonar itself honest, measurable on-chain activity — the currency of Make Waves.

## Why This Wins (the strategic case)

1. **Built-in distribution during the competition.** Make Waves judges every project on user growth and on-chain activity — and today there is no good public tool showing it. Every competing team, every judge, and everyone following the program is a natural Sonar user *from week one*. The product's first job is to measure the very competition it's entered in.
2. **`HIGH`-tier, ecosystem-wide impact.** Analytics is infrastructure the whole ecosystem compounds on. It's explicitly one of the highest-leverage gaps on the community's own list.
3. **Shippable and safe.** Sonar reads public ledger data. No custody, no user funds, no token, no attack surface that can hurt anyone — which means a small team can genuinely reach *mainnet-grade, publicly usable* within the program window, rather than demoware.
4. **It outlives the buildathon.** Rankings + public dashboards are a durable public good and a natural fit for continued development in the Aquarium incubation program.

## How It's Built (planned architecture)

```
XRPL Mainnet (public WebSocket / Clio API)
        │
        ▼
┌─────────────────────┐
│  Ingestion workers   │  stream + backfill ledgers, classify tx by type,
│  (Python)            │  attribute activity to known dApp address sets
└─────────┬───────────┘
          ▼
┌─────────────────────┐
│  Store + aggregates  │  PostgreSQL/Timescale: raw events → hourly/daily
│                      │  rollups (active wallets, tx counts, volumes)
└─────────┬───────────┘
          ▼
┌─────────────────────┐        ┌──────────────────────────┐
│  API (FastAPI)       │──────▶│  Web app (Next.js)        │
│  + metered access    │        │  rankings · dashboards    │
│  via XRP payments    │        │  shareable public URLs    │
└─────────────────────┘        └──────────────────────────┘
```

- **dApp registry:** an open, PR-able YAML mapping of project → XRPL addresses/issuers, so attribution is transparent and community-correctable (in the spirit of DefiLlama's adapters).
- **XRPL-native from day one:** first-class treatment of native DEX offers, AMM pools, trust lines, RLUSD, and MPTs — the things multi-chain trackers ignore.

## Roadmap (to 21 September 2026)

| Weeks | Milestone |
|---|---|
| 1–2 | Ingestion pipeline live against mainnet; registry seeded with top XRPL dApps; internal metrics validated against public explorers |
| 3–4 | **Public launch of Sonar Rankings** — live site, top-N leaderboard, daily refresh |
| 5–6 | Growth metrics, sparklines, project profile pages; open the registry to community PRs |
| 7–8 | **Sonar Dashboards v1** — block-based custom dashboards, shareable URLs, on-chain anchoring |
| 9 | Metered API access via XRP micro-payments; polish, docs, final submission |

Weekly public changelogs throughout — matching the program's weekly leaderboard cadence.

## Success Metrics

- Weekly active visitors to Sonar Rankings
- Number of dApps indexed and community registry PRs merged
- Published (on-chain-anchored) dashboards
- On-chain transactions generated by anchoring + metered API payments
- External embeds of Sonar dashboards in other Make Waves projects' READMEs

## Team

**Utkarsh Bhamidimarri** — MEng Aerospace Engineering, University of Bath; placement-year Flight Mechanics & Aerodynamics Engineer at Leonardo Helicopters. Day job: turning very large volumes of raw simulation and flight-test data into decision-grade insight (MATLAB, Python, CFD, HPC pipelines). Previously co-founded CL.AI, a terminal skills game, at BathHack '26.

Sonar applies the same discipline — rigorous data pipelines, honest metrics, clear visualisation — to the XRP Ledger.

## Contributing

Once the registry is live, adding a dApp will be a single YAML PR. Watch this repo — everything Sonar indexes and how it attributes activity will be open.

## License

MIT (to be applied with first code commit).

---

*Built for [Make Waves on XRPL](https://www.xrpl-commons.org/) · June–September 2026 · An [XRPL Commons](https://www.xrpl-commons.org/) buildathon*
