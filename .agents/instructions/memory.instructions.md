# Project Memory Log

> Active Location: `.agents/instructions/memory.instructions.md`
> This file is managed by the `/to-memory` skill.
> It persists context across AI chat sessions to prevent knowledge loss.
> Do NOT manually edit this file unless necessary.

---

## 🧠 Knowledge Base

> This section accumulates cross-session knowledge that must survive compaction.
> Updated during Compaction Mode (Workflow 4). Do NOT delete entries here.
> Prior `/to-map` checkpoint compacted on 2026-12-22. Knowledge promoted to this section.

### Architecture & Patterns

- **Clean Architecture Seams:** Decoupled boundaries enforced (Entities ➔ Use Cases ➔ Adapters ➔ Frameworks).
- **Pólya Heuristic Pipeline:** Spec ➔ Clarify ➔ Plan ➔ Pause Rule ➔ Implement ➔ Review / Bug Fix.
- **Vertical Slicing Mandate:** All tasks organized into DB-to-UI tracer bullets; horizontal slicing prohibited.
- **Proportional Static-Site Seams:** For zero-build GitHub Pages compliance sites, separate Content (`*.html`), Shared Presentation (`styles.css`), Local Brand Assets (`assets/`), and Ephemeral Local Verification (`pwsh` + subpath HTTP server) without artificial enterprise `src/` overhead. [Source: Senandung Perdana Cycle, still valid as of 2026-12-22]
- **Zero-External-Request Static Compliance Architecture:** Serve privacy and account-deletion pages using pure semantic HTML5, a single shared `styles.css` (zero Bootstrap CDN, zero Google Fonts CDN, pure local system font stack), and locally hosted images via relative paths so pages render in `0ms`, remain resilient offline/behind firewalls, and never break on GitHub Pages project subpaths (`/repo-name/`). [Source: Senandung Perdana Cycle, still valid as of 2026-12-22]
- **Dual-Attribution & DP3A Statutory Retention Pattern:** For Bandung City Government apps operated with domain agencies (e.g., DP3A Kota Bandung), keep Diskominfo Kota Bandung prominently listed as the official Google Play publisher while crediting the collaborating agency and carving out statutory retention/anonymization for active violence incident reports under `What May Be Retained`. [Source: Senandung Perdana Cycle, still valid as of 2026-12-22]
- **Adversarial Subpath + Multi-Viewport Verification:** Combine a local subpath HTTP server (`/repo-name/`), multi-viewport browser checks (`375px`–`1440px`), in-memory mutation checks, and an independent read-only adversarial subagent audit to catch CLS aspect ratios, ARIA landmark nesting, and legal metadata mismatches. [Source: Senandung Perdana Cycle, still valid as of 2026-12-22]

### Dead-Ends (Do NOT Repeat)

| # | Attempted | Why It Failed | Correct Solution |
|---|-----------|---------------|------------------|
| 1 | Premature Coding | Bypassing Spec/Plan leads to 90% rework | Enforce Polya Phase 1 & The Pause Rule |
| 2 | Horizontal Slicing | Slicing by technical layer breaks incremental demoability | Formulate end-to-end vertical tracer bullets |
| 3 | Blind Shotgun Patching | Patching without First Principles & reproduction test leads to infinite error loops | Apply Bisection search & Incubation Circuit-Breaker (Hard-Stop after 2-3 fails) |
| 4 | Dogmatic Over-engineering | Forcing 4-layer directories onto single-file scripts / CLI tools creates useless overhead | Apply Scope Proportionality & Clean Code micro-principles (SRP, pure functions) |
| 5 | Root-absolute local paths (`/styles.css`, `/account-deletion.html`) on GitHub Pages | Resolves to domain root instead of `/privacy-policy-senandungperdana/` subpath, causing HTTP 404 | Always use relative paths (`styles.css`, `account-deletion.html`, `index.html`, `assets/diskominfo_kota.png`) |
| 6 | Nesting `<footer class="site-footer">` inside `<main>` | Per W3C HTML-AAM 1.0, strips the `contentinfo` ARIA landmark role (degrades to `generic`) | Close `</main>` immediately before `<footer class="site-footer">` and add `aria-labelledby` to `<aside>` |
| 7 | Shortening `"14 business days"` to `"14-day SLA"` in `<meta name="description">` | Creates a legal SLA unit contradiction (calendar days vs. business days) on the Google Play Account Deletion URL | Always preserve exact `"14-business-day SLA"` wording across metadata and body copy |

### Key Metrics & Baselines

- **Target Test Coverage:** 100% test pass with zero linter suppressions (Floor-Guard).
- **Readiness Score Gate:** Minimum 80/100 to proceed between SDLC phases.
- **Senandung Perdana Compliance Baseline (2026-12-22):** `0 KB` JS, `0` external runtime requests, `styles.css` ~5.3 KB, `assets/diskominfo_kota.png` `131,854 B` (`1021×846` rendered `80×66`, `CLS = 0`), `9/9` Acceptance Criteria (`AC-001`–`AC-009`) `MET`, `0px` horizontal overflow across `375px`–`1440px`, WCAG 2.1 AA contrast verified (`>= 5.47:1` text, `>= 7.81:1` focus ring).

---

## 📝 Session Checkpoint: 2026-12-22

- **Active Memory Path:** `.agents/instructions/memory.instructions.md`
- **Current SDLC Phase:** Phase 4: Review Completed (`Verdict: GO`) — Implementation Plan Completed (`TASK-001`–`TASK-010`)
- **Active Artifacts:**
  - `docs/ARCHITECTURE.md` — Status: ✅ Finalized (Living Architecture Map v1; note: update later via `/to-map` if needed to reflect completed `styles.css` & `account-deletion.html` and retirement of `EX-001`)
  - `CONTEXT.md` — Status: ✅ Finalized (7 canonical domain terms registered with strict `_Avoid_:` syntax)
  - `docs/discovery/senandung-perdana-privacy-compliance-discovery.md` — Status: ✅ Finalized
  - `docs/spec/senandung-perdana-privacy-compliance-spec.md` — Status: ✅ Approved (`v1.2.0`, Certified Readiness Score: 100/100)
  - `docs/audit/senandung-perdana-privacy-compliance-spec-clarification.md` — Status: ✅ Finalized (Iterations 1–3, Certified 100/100)
  - `docs/audit/senandung-perdana-privacy-compliance-spec-decisions.md` — Status: ✅ Finalized (6 locked decisions)
  - `docs/plan/senandung-perdana-privacy-compliance-plan.md` — Status: ✅ Completed (`TASK-001`–`TASK-010` all `[x]`)
  - `docs/reviews/senandung-perdana-privacy-compliance-review.md` — Status: ✅ Approved (`Iteration 2`, `Verdict: GO`, `0` `[Important]`, `0` `[Nit]`, `0` `[Pre-existing]`)
- **Achieved Milestones:**
  - Diagnosed Google Play Console **User Data — Account Deletion Requirement** alert (`gov.dp3akotabdg.senandung_perdana`, deadline **2027-01-03**): declared URL `https://diskominfo.bandung.go.id/hubungi-kami` returns HTTP 404 and repo lacked `account-deletion.html`.
  - Completed full Pólya SDLC cycle: Discovery (`/to-explore`) $\to$ Specification (`/to-spec`) $\to$ 3-Iteration Clarification & Socratic Sparring (`/to-clarify` + `/to-grill-me`, 100/100 Readiness) $\to$ Vertical Slicing Plan (`/to-plan`) $\to$ Autonomous Implementation (`/to-code auto`) $\to$ Adversarial Code Review & Remediation (`/to-review` Iterations 1–2, **`Verdict: GO`**).
  - Delivered all 4 zero-dependency production static site files (`index.html`, `account-deletion.html`, `styles.css`, `assets/diskominfo_kota.png`) verified across 4 viewports (`375px`–`1440px`), simulated `/privacy-policy-senandungperdana/` subpath, 3/3 mutation checks, and 4 live external HTTP 200 links.
- **Dead-Ends (Do NOT Repeat):**
  - See KB Dead-Ends #5 (root-absolute paths on GitHub Pages), #6 (`<footer>` nested inside `<main>`), and #7 (`14-day SLA` vs `14-business-day SLA` meta contradiction).
  - **Attempted:** Initial emblem sizing `width="162" height="50"` based on misread IHDR dimensions.
  - **Reason:** Actual `assets/diskominfo_kota.png` dimensions are `1021×846` (aspect `1.207:1`), causing oversized rendering (`162×134px`) and potential CLS.
  - **Resolution:** Verified exact pixel dimensions via `System.Drawing` and locked `width="80" height="66"` (`width: 80px; height: auto;`).
- **Updated Files:**
  - `index.html` — Modernized 16-section Privacy Policy (dual attribution Diskominfo + DP3A, 3 verified SDKs, DP3A violence incident report retention carve-out, effective date `2026-12-22`, bidirectional links to `account-deletion.html`).
  - `account-deletion.html` — New public Account Deletion page (5 required Google Play sections, `14-business-day SLA`, DP3A violence incident report carve-out, encoded `mailto:` + copy-paste fallback, Play Store & Privacy Policy links).
  - `styles.css` — Single shared zero-CDN, zero-Google-Fonts stylesheet (WCAG 2.1 AA tokens, system font stack, responsive 1/2/3-col grid, `>= 44px` tap targets, `:focus-visible`, `prefers-reduced-motion`).
  - `assets/diskominfo_kota.png` — Local official Diskominfo/Bandung City emblem (`131,854 B`, `1021×846`).
  - `CONTEXT.md` & `docs/{discovery,spec,audit,plan,reviews}/` — Complete Pólya SDLC artifact chain (`Plan: Completed`, `Review: GO`).
- **Decisions Made:**
  - Locked active third-party SDKs to `Google Play Services`, `Google Analytics for Firebase`, and `Firebase Crashlytics` (removed `AdMob`, `Facebook`, `Fabric`, and duplicate `Network State`).
  - Locked refined Halo Bandung multi-card aesthetic with **100% zero external runtime requests** (no Bootstrap CDN, no Google Fonts CDN, pure system font stack).
  - Locked dual attribution (`Diskominfo Kota Bandung` publisher + `DP3A Kota Bandung` collaborating agency), English copy, `android@diskominfo.bandung.go.id`, `14 business days` SLA, and statutory DP3A violence incident report retention/anonymization carve-out.
- **Next Action / Pending:**
  - User to selectively stage, commit, and push production files (`git add index.html account-deletion.html styles.css assets/diskominfo_kota.png`) to `github main`.
  - Verify live GitHub Pages HTTP 200 on both `/` and `/account-deletion.html`.
  - Update **Google Play Console → App content → Data safety → Delete account URL** from broken `https://diskominfo.bandung.go.id/hubungi-kami` to `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html` and submit before **2027-01-03**.
  - Optional: Refresh `docs/ARCHITECTURE.md` via `/to-map` to retire `EX-001` and reflect the new `styles.css` / `account-deletion.html` / `assets/` topology, or run `/to-docs` if maintainer guides are needed.

<!-- checkpoint-tail: Completed full Pólya SDLC overhaul of Senandung Perdana Privacy Policy and new Account Deletion page (Plan Completed, Review Iteration 2 Verdict GO, 9/9 ACs MET); next action is selective git commit/push to github main, live HTTP 200 verification, and updating Google Play Console Data Safety Delete Account URL before 2027-01-03. -->

---
