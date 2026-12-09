# The Final Third — Project Wiki

Welcome to the canonical documentation for **The Final Third** (*Thuluth · ثلث*), built for **BuildGood — Ramadan Global Buildathon (7–13 Dec 2026)** in the **Social Good** track.

This directory (`wiki/`) is the single source of truth in Git and is automatically mirrored to the private GitHub Wiki on `main` pushes via [scripts/sync-wiki.mjs](https://github.com/jdtoon/drive-the-community/blob/main/scripts/sync-wiki.mjs) and `.github/workflows/sync-wiki.yml` (`F5`).

## Documentation Map

### Product & Design
- [Product.md](./Product) — Vision, 24/7 daytime + 3 AM core loop, 9 screens, and BuildGood judging alignment.
- [Design-Direction.md](./Design-Direction) — Current *Celestial Astrolabe* baseline, open design polish goals (`D1`/`D2`), 3D globe requirements, and accessibility contract.
- [Integrations.md](./Integrations) — Explicit matrix of optional read-only external APIs (Quran Foundation, LaunchGood) and excluded perks (zero Quran ID / zero accounts).

### Architecture & ADRs
- [Architecture.md](./Architecture) — Two-PWA topology, typed `WorkerEntrypoint` RPC boundaries, regional Durable Objects, and Workers AI pipeline.
- [Data-Sharding-and-Privacy.md](./Data-Sharding-and-Privacy) — Horizontal D1 sharding model (`emea`/`apac`/`americas`), SHA-256 private receipts, 48h retention, and zero-plaintext safety rejections.
- [ADRs/001-cloudflare-platform.md](./ADRs-001-cloudflare-platform) — Account `34fb`, Workers, D1, R2, DO SQLite, Workers AI, and Access rationale.
- [ADRs/002-horizontal-d1-sharding.md](./ADRs-002-horizontal-d1-sharding) — Shard key design, single-shard consistency, and 4th-shard expansion strategy.
- [ADRs/003-ai-adab-guardian-and-privacy.md](./ADRs-003-ai-adab-guardian-and-privacy) — Two-layer moderation pipeline, crisis interception, and immutable audit design.

### Delivery, Standards & Runbooks
- [Roadmap.md](./Roadmap) — All 32 categorised GitHub issues (`F1`–`V4`), dependency graph, and 6-day sprint schedule.
- [Development/Engineering-Standards.md](./Development-Engineering-Standards) — Functional TypeScript rules, static gates, and code review checklist.
- [Development/Issue-Handoff-Protocol.md](./Development-Issue-Handoff-Protocol) — Multi-session claim, resume, and interrupted-ticket handoff rules.
- [Development/Versioning-and-Releases.md](./Development-Versioning-and-Releases) — SemVer policy, `CHANGELOG.md`, release tags, and pinned-SHA promotion.
- [Runbooks/Cloudflare-Deploy-and-Rollback.md](./Runbooks-Cloudflare-Deploy-and-Rollback) — Staging deploy, production promotion, rollback procedure, and D1 Time Travel recovery.
- [Runbooks/Submission-Freeze.md](./Runbooks-Submission-Freeze) — BuildGood freeze procedure, judge access verification, and 4-minute demo video checklist.
- [Evidence-Index.md](./Evidence-Index) — Redacted Playwright MCP and Cloudflare verification proof index per issue.
