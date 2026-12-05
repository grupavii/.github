# Grupa VII

**Principal-led software architecture and engineering advisory for fintech, banking, payments, and high-throughput regulated systems.**

Founded in 2015 by [Szymon Kaczorowski](https://grupavii.eu/about/) (Principal Software Architect, 15+ years across JP Morgan, HSBC, Sabre, UBS, Samsung, European e-invoicing, and fintech scale-ups). Based in Poland (CET/CEST) with strong EU, DACH, UK, and US East Coast overlap.

We help CTOs, VPs of Engineering, and PE/VC investors remove scaling ceilings, cut AWS/GCP spend by 30–80% without re-platforming, execute zero-downtime payment and ledger migrations, and run conflict-free, code-level technical due diligence (including EU DORA, PCI-DSS, and AI-generated code risk).

**[Website](https://grupavii.eu/)** · **[The Trail (Blog)](https://grupavii.eu/blog/)** · **[Book a 30-Min Intro Call](https://calendar.proton.me/bookings#NTd-Rdc6aHZfYj3rYXrmoTZawsZ8zbg8aCCrN5WaBB0=)** · **[contact@grupavii.eu](mailto:contact@grupavii.eu)**

---

## Fixed-Scope Starting Engagements

Every engagement starts with code-level evidence and transfers full ownership back to your team.

| Engagement | Timeline & Investment | Best For | Key Deliverables |
| --- | --- | --- | --- |
| **[01. 2-Week Architecture Review](https://grupavii.eu/architecture-review/)** *(The Pointer Assessment)* | 2 weeks · From €7,000 | CTOs and VPs of Engineering hitting scaling ceilings, deploy friction, or pre-migration risk | Code-level audit (deploys, DR, ownership, tech debt), 3–5 candid engineer interviews, prioritized 90-day remediation roadmap |
| **[02. Technical Due Diligence](https://grupavii.eu/technical-due-diligence/)** | 1–3 weeks · €8,000 – €15,000 | PE/VC funds, M&A teams, and Series A–C founders preparing for a round or acquisition | Independent audit of code, infra, PCI-DSS/DORA/GDPR compliance, bus factor, and board-ready report separating deal-breakers from costed post-close fixes |
| **[03. Cloud & Performance Cost-Hunt](https://grupavii.eu/cloud-cost-optimization/)** | 2–3 weeks · From €8,000 | CTOs and CFOs whose AWS/GCP bill or p99 latency is growing faster than revenue | Line-item cloud bill and architecture teardown, hot-path and query profiling, migration runbooks and cost alerts so savings hold |

**Not ready for a full engagement?** Send one architecture ceiling or AWS/GCP billing bottleneck to [contact@grupavii.eu](mailto:contact@grupavii.eu) for a **Free 48h Async Bottleneck Take**: 3 candid observations within 48 hours, no call required.

---

## Documented Track Record

- **Multi-Region Payment Gateway (Fintech Scale-Up):** Event-driven Kafka monitoring and reconciliation across **3 AWS regions** handling **1M+ daily transactions** at **99.99% uptime** and **<100ms P99 latency** *(Java, Kotlin, AWS, Kafka, Kubernetes)*.
- **Hospitality Payments Platform (4-Year Engagement):** Supported **10x scale growth**, cut cloud infrastructure costs by **40%**, and increased deploy frequency **3x** while modernizing legacy Groovy to Kotlin *(Kotlin, AWS, GCP, PostgreSQL, MongoDB)*.
- **Cloud Spend Reductions (Cost-Hunt):** **50–85% documented AWS/GCP cost reductions** across payment and cloud platforms without risky re-platforming, backed by operational runbooks.
- **Enterprise AI Delivery (Top-10 Global Retail Bank):** Shipped an internal LLM productivity platform to **50,000+ bank employees in 12 weeks** on AWS with full Terraform IaC, meeting a board-mandated deadline *(Kotlin, Spring Boot, AWS, Terraform)*.
- **Global Airline Reservations Platform (Sabre):** Mainframe migration foundations at **1M transactions/min** with PCI-compliant service frameworks and golden paths adopted across **20+ teams** *(Java, Spring Boot, GCP)*.
- **Legacy Healthcare Billing Modernization:** Rewrote undocumented SSIS batch processing from **1 hour to 45 seconds (80x faster)** with **40% fewer production bugs** and **0 downtime**, handed off to two junior engineers.
- **Off-Heap JVM Engineering (Telecom):** Solved a **33-billion-cell** spatial grid workload on a single machine using memory-mapped files outside the JVM heap.

---

## How We Work

1. **The Pointer Assessment (2–3 weeks):** Code-level diagnostic across repositories, CI/CD, database schemas, cloud bills, and engineer interviews.
2. **The Chase (3–12 months):** Embedded principal-level execution alongside your engineers on migrations, architecture refactors, and golden paths.
3. **The Unleashing (4–6 weeks):** Structured ownership transfer verified by your own team solving real production problems independently.

---

## Open-Source Tools, Guides & Companion Repositories

- **[`grupavii/boot-truth`](https://github.com/grupavii/boot-truth)** *(Kotlin / Java · [Maven Central](https://central.sonatype.com/search?q=g:eu.grupavii.boottruth))*: Spring Boot 4 auto-configuration & infrastructure contract verification toolkit — catches silently ignored `application.yml` properties, verifies live bean/runtime state against declared config, and diffs `/actuator/conditions` snapshots across Boot 3 → 4 upgrades (JUnit 5 assertions, opt-in startup guard, standalone CLI, Gradle & Maven plugins).
- **[`grupavii/fintech-architecture-review-guide`](https://github.com/grupavii/fintech-architecture-review-guide)**: Pre-audit signals, 5-minute intake sheet, and redacted 1-page sample readout for Fintech Architecture Reviews, Technical Due Diligence (PCI-DSS / EU DORA / AI-code risk), AWS/GCP Cost-Hunts, and Payment Migrations.
- **[`grupavii/deep-tracks-mapping-memory`](https://github.com/grupavii/deep-tracks-mapping-memory)** *(Java)*: Region-based off-heap memory mapping companion code for [Deep Tracks: Mapping India Outside the Heap](https://grupavii.eu/blog/deep-tracks-mapping-india-outside-the-heap/).
- **[`grupavii/trail-that-went-cold`](https://github.com/grupavii/trail-that-went-cold)** *(Kotlin)*: Reproducer and programmatic fix for [The Trail That Went Cold: Debugging Silent Spring Boot RSocket Fragmentation Failures](https://grupavii.eu/blog/the-trail-that-went-cold/).

---

## The Trail: Engineering Field Notes

Practical write-ups from real production engagements at [grupavii.eu/blog](https://grupavii.eu/blog/):

### Diagnostics, Cloud Spend & Due Diligence
- [Cost Hunting: Finding 50–85% Cloud Savings Without Re-Platforming](https://grupavii.eu/blog/cost-hunting-cutting-cloud-spend-without-replatforming/)
- [Reading the Ground: What a 2-Week Architecture Review Actually Catches](https://grupavii.eu/blog/reading-the-ground-architecture-review/)
- [Picking Up the Scent: Fintech Technical Due Diligence Red Flags](https://grupavii.eu/blog/picking-up-the-scent/)

### Migrations, Payments & Scaling
- [Where the Tracks Divide: Zero-Downtime Payment & Ledger Migration](https://grupavii.eu/blog/where-the-tracks-divide/)
- [Lost in a Forest You Built: Scaling a Fintech Monolith Without a Rewrite](https://grupavii.eu/blog/lost-in-a-forest-you-built/)
- [The Stampede: Why Scaling Past 15 Engineers Slows Delivery in Banking](https://grupavii.eu/blog/the-stampede/)
- [Old Growth, New Trails: Mainframe Migration Foundations at 1M Transactions/Min](https://grupavii.eu/blog/old-growth-new-trails/)
- [The Overgrown Trail: Modernizing Legacy SSIS Batch Jobs (1 Hour to 45 Seconds)](https://grupavii.eu/blog/the-overgrown-trail/)

### Engineering Practice & Deep Tracks
- [Teaching the Trail: How to Review AI-Assisted Pull Requests Safely](https://grupavii.eu/blog/teaching-the-trail/)
- [Deep Tracks: Mapping India Outside the Heap](https://grupavii.eu/blog/deep-tracks-mapping-india-outside-the-heap/)
- [The Trail That Went Cold: Debugging Silent Spring Boot RSocket Fragmentation Failures](https://grupavii.eu/blog/the-trail-that-went-cold/)

---

## Core Domains & Stack

`Java` · `Kotlin` · `JVM Internals & Off-Heap` · `Spring Boot / WebFlux / RSocket` · `Kafka` · `PostgreSQL` · `AWS` · `GCP` · `Kubernetes` · `Terraform` · `Payment Ledgers` · `Zero-Downtime Migrations` · `PCI-DSS & EU DORA` · `Enterprise LLM Platforms`

## Links & Contact

- **Website:** [https://grupavii.eu](https://grupavii.eu/) ([For Scale-up CTOs](https://grupavii.eu/scaleup/) · [About](https://grupavii.eu/about/))
- **Intro Call:** [Book 30 minutes (Proton Meet)](https://calendar.proton.me/bookings#NTd-Rdc6aHZfYj3rYXrmoTZawsZ8zbg8aCCrN5WaBB0=)
- **Email:** [contact@grupavii.eu](mailto:contact@grupavii.eu)
- **LinkedIn:** [Grupa VII](https://linkedin.com/company/grupa-vii) · [Szymon Kaczorowski](https://linkedin.com/in/szymonkaczorowski)
- **Feeds & Machine-Readable Context:** [llms.txt](https://grupavii.eu/llms.txt) · [RSS](https://grupavii.eu/rss.xml)
