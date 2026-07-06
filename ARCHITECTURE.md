# System Architecture & Data Topology

The diagram below details the data flow, execution sequence, and module boundaries of the processing pipeline.

```text
             ┌─────────────────────────┐
             │  Chronos Config Parser  │
             └────────────┬────────────┘
                          │
                          ▼
             ┌─────────────────────────┐
             │ Reconciler Timeline Gate│ ──► (Gaps Detected) ──► [Backfill Router]
             └────────────┬────────────┘                                 │
                          │                                              ▼
                          │◄───────────────── (Heals Historic Data) ────┘
                          │
                   (Timeline Clean)
                          │
                          ▼
                    [Core Router]
                          │
       ┌──────────────────┼──────────────────┐
       ▼                  ▼                  ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ Mega Millions│   │  Powerball   │   │  FL Lottery  │  (Polymorphic Scrapers)
│ (Web API)    │   │ (Playwright) │   │ (Azure API)  │
└──────┬───────┘   └──────┬───────┘   └──────┬───────┘
       │                  │                  │
       └──────────────────┼──────────────────┘
                          │ (Raw Payloads)
                          ▼
               ┌─────────────────────┐
               │     Tax Engine      │  (Net Cash Valuation Processing)
               └──────────┬──────────┘
                          │
                          ▼
               ┌─────────────────────┐
               │   Committer Layer   │  (Transactional SQLite Ingestion)
               └──────────┬──────────┘
                          │
                          ▼
               ┌─────────────────────┐
               │     Risk Engine     │  (Asymmetric Matrix Evaluation)
               └──────────┬──────────┘
                          │
                          ▼
               ┌─────────────────────┐
               │    Tele_Sender      │  (Async Remote Alerting Engine)
               └─────────────────────┘