# Lottery Data & Analytics Engine

This repository documents the architecture for an asynchronous, event-driven data pipeline designed to ingest, validate, and reconcile multi-source public data streams. The project serves as a production testbed for implementing idempotent data processing, timeline gap healing, decoupled orchestration, and enterprise-grade integrity controls.

## 🛠️ System Architecture

The engine is built using a decoupled, service-oriented layout to enforce clean separation of concerns:

* **Extraction Heuristics:** Dual-strategy data ingestion pipeline prioritizing direct REST and Azure API payload consumption over brittle HTML DOM parsing (Playwright fallback) to maximize scrape integrity, minimize bandwidth overhead, and secure reliable data sourcing.
* **Chronos (Scheduler):** The central orchestration heartbeat managing precise execution intervals and downstream trigger windows based on drawing schedules.
* **Reconciler & Timeline Gate:** An automated transactional layer that validates inbound payloads against historical datasets, detects missing sequence intervals, routes historic backfills, and enforces idempotent SQLite commits.
* **Tele-Sender (Alert Pipeline):** An isolated messaging agent that handles async delivery of valuation events and structural system notifications via Telegram.

## 🤖 Engineering Workflow & AI Force Multiplication

This project was engineered using an AI-accelerated development workflow—treating Large Language Models as a high-speed junior developer while retaining strict human ownership over system design, data integrity, and production stability.

* **Architectural Sovereignty:** System topology, relational schema boundaries, timeline gap-healing logic, transaction routing rules, and decoupled module interfaces were self-directed and designed from first principles.
* **AI-Assisted Execution:** LLMs were leveraged as a tactical pair programmer to accelerate boilerplate scaffolding, parser generation, and test fixtures—compressing delivery timelines from weeks to days.
* **Production Auditing & Hardening:** Every generated module underwent manual line-by-line code review, defensive exception routing, environment isolation, and end-to-end integration testing prior to production deployment.

**Why this approach?** Modern data engineering rewards architectural clarity, fault tolerance, and rapid iteration. Using AI as a force multiplier for routine implementation frees engineering bandwidth to focus on schema resilience, edge-case handling, and data quality.

## 💻 Tech Stack
* **Language:** Python 3.12 (REST APIs, Playwright, Pandas)
* **Data Layer:** SQL / SQLite (Transactional & Idempotent Ingestion)
* **Notification Layer:** Telegram Bot API
* **Process Control:** Git Version Control

## 🚀 Future Roadmap
* Transitioning targeted high-concurrency ingestion and execution microservices to Go (Golang) for sub-5ms low-latency performance.
* Expanding analytical modeling across real-time streaming event buses (Redpanda/Kafka) and cloud lakehouse storage (PySpark/Delta Lake) to evaluate asymmetric value opportunities across dynamic data streams.