# VMG Loan Processor ADE — Prototype

Five-phase interactive prototype of an Autonomous Digital Employee for Vision Mortgage Group's loan processing operation. Built to demonstrate operational fidelity to the real 17-step workflow used by VMG processors.

**Live demo:** https://vmgcompanies.github.io/vmg-loan-processor-prototype/

## Phases

- **Phase 1** — Pipeline Command Center, working master automation toggles, 17-step loan drill-down
- **Phase 2** — Realistic per-step timing (SLA, ADE avg, human equivalent), multi-loan stories, income calc / DTI / asset / third-party detail panels
- **Phase 3** — 50+ document intake with filtering, threaded borrower communications (incl. Spanish-language), demo scenario triggers
- **Phase 4** — Executive reports (productivity by LO, exception breakdown, funding forecast), PTD/PTC conditions tracker, immutable audit trail
- **Phase 5** — Presenter Mode (12-beat guided walkthrough) + comprehensive mobile responsiveness

Phase 5 is the recommended starting point — it includes all earlier features.

## Stack

Single-file React per phase. Tailwind / Recharts / lucide-style inline SVG icons via CDN. No build step. No external API calls. Self-contained for sharing.

---

Vision Mortgage Group, a division of Alameda Mortgage Corporation (NMLS #271603) · Powered by Neuralogic
