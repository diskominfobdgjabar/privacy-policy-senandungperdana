# Project Memory Log

> Active Location: `.agents/instructions/memory.instructions.md`
> This file is managed by the `/to-memory` skill.
> It persists context across AI chat sessions to prevent knowledge loss.
> Do NOT manually edit this file unless necessary.

---

## 🧠 Knowledge Base

> This section accumulates cross-session knowledge that must survive compaction.
> Updated during Compaction Mode (Workflow 4). Do NOT delete entries here.

### Architecture & Patterns

- **Clean Architecture Seams:** Decoupled boundaries enforced (Entities ➔ Use Cases ➔ Adapters ➔ Frameworks).
- **Pólya Heuristic Pipeline:** Spec ➔ Clarify ➔ Plan ➔ Pause Rule ➔ Implement ➔ Review / Bug Fix.
- **Vertical Slicing Mandate:** All tasks organized into DB-to-UI tracer bullets; horizontal slicing prohibited.

### Dead-Ends (Do NOT Repeat)

| # | Attempted | Why It Failed | Correct Solution |
|---|-----------|---------------|------------------|
| 1 | Premature Coding | Bypassing Spec/Plan leads to 90% rework | Enforce Polya Phase 1 & The Pause Rule |
| 2 | Horizontal Slicing | Slicing by technical layer breaks incremental demoability | Formulate end-to-end vertical tracer bullets |
| 3 | Blind Shotgun Patching | Patching without First Principles & reproduction test leads to infinite error loops | Apply Bisection search & Incubation Circuit-Breaker (Hard-Stop after 2-3 fails) |
| 4 | Dogmatic Over-engineering | Forcing 4-layer directories onto single-file scripts / CLI tools creates useless overhead | Apply Scope Proportionality & Clean Code micro-principles (SRP, pure functions) |

### Key Metrics & Baselines

- **Target Test Coverage:** 100% test pass with zero linter suppressions (Floor-Guard).
- **Readiness Score Gate:** Minimum 80/100 to proceed between SDLC phases.

---

## 📝 Session Checkpoint: 2026-12-22

- **Active Memory Path:** `.agents/instructions/memory.instructions.md`
- **Current SDLC Phase:** Utility: Architecture Topography Mapping (`/to-map`) — Post-Phase 0 Discovery
- **Active Artifacts:**
  - `docs/ARCHITECTURE.md` — Status: ✅ Finalized (Living Architecture Map v1)
  - `docs/discovery/senandung-perdana-privacy-compliance-discovery.md` — Status: ✅ Draft (Pre-existing Phase 0 Discovery Draft)
  - `docs/spec/` — Status: ⏳ Pending
  - `docs/plan/` — Status: ⏳ Pending
- **Achieved Milestones:**
  - Completed full repository Reality Scan, Directory Traversal, and proportional Clean Architecture Seam Classification for `privacy-policy-senandungperdana`.
  - Created `docs/ARCHITECTURE.md` (Sections 1–9) documenting Pólya system topology, proportional static-site seams, 4 architectural invariants (`INV-001`–`INV-004`), 3-tier verification commands (`check:fast`, `check:task`, `check:full`), baseline quality ratchets, exception `EX-001`, and compliance hotspots.
  - Surgically added a reference link to `docs/ARCHITECTURE.md` in the header of `AGENTS.md` for immediate discoverability.
- **Dead-Ends (Do NOT Repeat):**
  - None encountered this session. (Reaffirmed KB Dead-End #4: maintain proportional static-site seams rather than forcing artificial enterprise `src/` layers onto a static GitHub Pages repository.)
- **Updated Files:**
  - `docs/ARCHITECTURE.md` — Created canonical living architecture map and mechanical quality constraints.
  - `AGENTS.md` — Surgically inserted `Architecture Map` reference link under `Project Description` (lines 4–6).
- **Decisions Made:**
  - Mapped Clean Architecture proportionally for this zero-build static site: Legal Content Contract ➔ Public Compliance Journeys ➔ Presentation Structure (`*.html`, planned `styles.css` & `assets/`) ➔ GitHub Pages & SRI-pinned CDN drivers.
  - Defined zero-dependency local 3-tier verification commands using available host tools (`git`, `python`, `npx`, `pwsh`) because the repo has no `package.json`, CI workflow, or `gitleaks`.
  - Recorded time-bounded legacy exception `EX-001` (expires `2027-01-03`) covering pre-existing `index.html` generator smells (`<!---->`, missing `lang`/`meta description`) until overhaul.
- **Next Action / Pending:**
  - Resolve open assumptions (`[ASSUMPTION-001]`–`[ASSUMPTION-004]`) in `docs/discovery/senandung-perdana-privacy-compliance-discovery.md` (layout choice, actual collected data & third-party SDKs, contact email/14-day SLA, brand assets).
  - Invoke `/to-spec @docs/discovery/senandung-perdana-privacy-compliance-discovery.md` (or `/to-grill-me`) to formalize the technical specification for updating `index.html` and adding `account-deletion.html` before the **2027-01-03** Google Play Console deadline.

<!-- checkpoint-tail: Completed /to-map architecture mapping into docs/ARCHITECTURE.md and linked it in AGENTS.md; next step is confirming Phase 0 assumptions and invoking /to-spec for the index.html overhaul and account-deletion.html compliance page before 2027-01-03. -->

---
