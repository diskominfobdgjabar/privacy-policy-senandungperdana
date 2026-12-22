---
goal: "Implement Google Play-Compliant Privacy Policy & Account Deletion Site for Senandung Perdana"
version: "1.0.0"
date_created: "2026-12-22"
last_updated: "2026-12-22"
status: "Completed"
spec_ref: "docs/spec/senandung-perdana-privacy-compliance-spec.md"
glossary_ref: "CONTEXT.md"
audit_ref: "docs/audit/senandung-perdana-privacy-compliance-spec-clarification.md"
decisions_ref: "docs/audit/senandung-perdana-privacy-compliance-spec-decisions.md"
tags: ["polya", "plan", "tracer-bullets", "vertical-slicing", "clean-architecture", "google-play-compliance"]
---
<!-- markdownlint-disable -->

# Implementation Plan: Senandung Perdana Privacy Policy & Account Deletion Compliance Overhaul

> [!IMPORTANT]
> **THE PAUSE RULE & VERTICAL SLICING MANDATE:**  
> All tasks in this plan are organized into **Vertical Feature Slices (Tracer Bullets)** delivering independently verifiable, user-visible compliance pages from static assets through semantic HTML and CSS presentation. Horizontal layer-by-layer slicing is strictly prohibited.  
> After each phase is verified, execution MUST halt for explicit user approval before proceeding to the next phase (unless running `/to-code auto`). Functional production code MUST NOT be written until this plan is explicitly approved.

---

## 1. Overview & High-Level Mental Model

This plan executes the approved Technical Specification (`docs/spec/senandung-perdana-privacy-compliance-spec.md` v1.2.0, Certified Readiness Score **100/100**) to remediate Google Play Console's **User Data — Account Deletion Requirement** alert (`gov.dp3akotabdg.senandung_perdana`, deadline **January 3, 2027**) and modernize the Senandung Perdana privacy web presence.

Working backwards from the Play Console violation (`HTTP 404` on the currently declared Account Deletion URL), **Phase 1 (Land)** immediately delivers the complete, publicly accessible `account-deletion.html` vertical slice with shared `styles.css` (100% zero external requests) and local `assets/diskominfo_kota.png`. **Phase 2 (Core Experience)** modernizes `index.html` with all 16 compliance sections, DP3A legal retention carve-outs, locked 3-SDK list, and bidirectional navigation. **Phase 3 (Expand & Verify)** runs cross-viewport accessibility, simulated GitHub Pages subpath portability checks, and produces the Play Console Data Safety remediation handoff.

### Topological Architecture & Static Delivery Flow

```text
GitHub Pages (branch: main, subpath: /privacy-policy-senandungperdana/)
       │
       ├──▶ [account-deletion.html] (Phase 1 Land: Public Account Deletion Resource)
       │          │      ▲
       │          │      │  (Bidirectional Relative Links — Zero Leading "/")
       │          ▼      │
       ├──▶ [index.html]            (Phase 2 Core: 16-Section Privacy Policy)
       │          │
       │          ├──────────────▶ [styles.css] (Shared Tokens, Grid, WCAG 2.1 AA, System Fonts)
       │          └──────────────▶ [assets/diskominfo_kota.png] (Local Official Emblem & Favicon)
       │
       └──▶ [Local Verification Harness (Ephemeral, Outside Git Deliverables)]
                  └──▶ Asserts AC-001..AC-009 (DOM, Subpath HTTP 200, 0 External Requests, Viewports)
```

---

## 2. 📏 Task Sizing Matrix

Every task is sized XS to M so each vertical slice can be implemented and verified atomically in a single focused cycle.

| Size | Files Impacted | Scope | Example in This Repository |
| :--- | :------------: | :---- | :------------------------- |
| **XS** | 1 | Single operational checklist or micro-update | Play Console Data Safety handoff checklist (`TASK-008`) |
| **S** | 1–2 | Focused vertical page slice or CSS refinement | Modernized `index.html` + extended `styles.css` grid (`TASK-004`) |
| **M** | 3–5 | Foundational End-to-End Tracer Bullet | `account-deletion.html` + shared `styles.css` + `assets/diskominfo_kota.png` (`TASK-001`) |
| **L** | 5–8 | Multi-component subsystem flow | Not required for this repository's scale |
| **XL** | 8+ | **Strictly Prohibited (Too Large)** | Zero XL tasks permitted |

---

## 3. Phased Implementation Sequence (Vertical Tracer Bullets)

> **EXECUTION DIRECTIVE FOR AI AGENTS (`/to-code` & `/to-code auto`):**  
> - **Interactive Mode (`/to-code`):** Execute ticket by ticket. Run the scoped `check:task` PowerShell/DOM verification command after each slice, then pause for user confirmation at each `APPROVAL` gate.  
> - **Autonomous Mode (`/to-code auto`):** Advance automatically through verified green tickets (`check:task` passing) until all phases complete or one of the **4 Circuit Breakers** triggers (*Ambiguous Spec*, *3x Verification Failure*, *Ratchet Regression*, or *Untracked Dependency/Architecture Change*).  
> - **Verification Note:** Because this static GitHub Pages repository has no `package.json` or `docs/ARCHITECTURE.md` yet, `check:task` and `check:full` bind to deterministic local PowerShell + local HTTP subpath checks (executed ephemerally without committing temporary scripts into the repo).

### Implementation Phase 1: Land — Public Account Deletion Compliance Tracer Bullet

*Goal: Deliver the highest-priority user-visible compliance artifact (`account-deletion.html`) end-to-end with shared zero-CDN presentation (`styles.css`) and local Diskominfo branding (`assets/diskominfo_kota.png`), directly resolving the root Google Play 404 violation.*

| Task | Description | Ref ID | AC Ref | Dep | Files | Completed | Date |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **TASK-001** | **Public Account Deletion Tracer Bullet:** Commit local `assets/diskominfo_kota.png`, author shared zero-external-request `styles.css` (WCAG 2.1 AA tokens, system font stack, Hero/card/button/focus rules), and create semantic `account-deletion.html` displaying `Senandung Perdana`, dual attribution (`Diskominfo Kota Bandung` + `DP3A Kota Bandung`), all 5 required sections (incl. DP3A violence incident report retention/anonymization carve-out & 14 business days SLA), pre-filled `mailto:` + plain-text fallback, relative `index.html` link, and Play Store link. | `REQ-001`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `CON-001`, `CON-002`, `CON-004` | `AC-001`, `AC-003`, `AC-004`, `AC-005` | `-` | 3 (M) | [x] | 2026-12-22 |
| **TASK-002** | **VERIFY (`check:task`):** Run scoped static DOM, asset & relative-path verification on `account-deletion.html`, `styles.css`, and `assets/diskominfo_kota.png` (asserts `<html lang="en">`, 100–160 char `<meta name="description">`, single `<h1>`, all 5 `<h2>` headings, DP3A retention carve-out, `14 business days`, encoded `mailto:`, zero `<style>`/`<script>`/external `<link>`, local image `size > 0` with `width`/`height`/`alt`, zero root-absolute `/` local paths). | `REQ-001`, `CON-004` | `AC-001`, `AC-004`, `AC-005` | `TASK-001` | `-` | [x] | 2026-12-22 |
| **TASK-003** | **APPROVAL:** 🛑 Stop and wait for explicit user confirmation to proceed to Phase 2 (unless running `/to-code auto`). | `-` | `-` | `TASK-002` | `-` | [x] | 2026-12-22 |

### Implementation Phase 2: Core Experience — Modernized Privacy Policy & Bidirectional Compliance Slice

*Goal: Replace the legacy 2023 generator `index.html` with the modernized 16-section Privacy Policy matching Diskominfo Kota Bandung's flagship multi-card visual identity, completing bidirectional navigation and SDK/data accuracy compliance.*

| Task | Description | Ref ID | AC Ref | Dep | Files | Completed | Date |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **TASK-004** | **Modernized Privacy Policy Slice:** Extend `styles.css` with 2-column XL card grid & `Quick Summary` aside layout rules, and replace legacy `index.html` with semantic multi-card Privacy Policy containing Hero (3 CTAs incl. `account-deletion.html` & Play Store), institutional footer, dual attribution (`Diskominfo Kota Bandung` + `DP3A Kota Bandung`), all 16 required `<h2>` sections, locked 3-SDK list (`Google Play Services`, `Google Analytics for Firebase`, `Firebase Crashlytics`; excluding `AdMob`, `Facebook`, `Fabric`), deduplicated data collection copy (account identifiers, network status, optional Gallery/Media access, no precise location), DP3A violence incident report retention carve-out, effective date `2026-12-22`, and zero `<!---->` artifacts. | `REQ-002`, `REQ-003`, `REQ-004`, `REQ-006`, `CON-001`, `CON-002`, `CON-004` | `AC-002`, `AC-003`, `AC-004`, `AC-008` | `TASK-001` | 2 (S) | [x] | 2026-12-22 |
| **TASK-005** | **VERIFY (`check:task`):** Run scoped DOM, link & SDK hygiene check on `index.html` (asserts `<html lang="en">`, 100–160 char `<meta name="description">`, single `<h1>`, all 16 exact `<h2>` headings, 2+ relative links to `account-deletion.html`, exact 3 live-verified HTTP 200 third-party links with `target="_blank" rel="noopener noreferrer"`, strict absence of `AdMob`/`Facebook`/`Fabric`/`Network State`/`<!---->`, zero `<style>`/`<script>`/external `<link>`). | `REQ-002`, `REQ-006`, `CON-004` | `AC-002`, `AC-003`, `AC-008` | `TASK-004` | `-` | [x] | 2026-12-22 |
| **TASK-006** | **APPROVAL:** 🛑 Stop and wait for explicit user confirmation to proceed to Phase 3 (unless running `/to-code auto`). | `-` | `-` | `TASK-005` | `-` | [x] | 2026-12-22 |

### Implementation Phase 3: Expand — Responsive Accessibility, Subpath Portability & Play Console Handoff

*Goal: Prove responsive layout integrity across mobile/tablet/desktop viewports, validate simulated GitHub Pages subpath HTTP 200 delivery with zero external network requests, and deliver the verified Google Play Console remediation checklist.*

| Task | Description | Ref ID | AC Ref | Dep | Files | Completed | Date |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **TASK-007** | **Responsive, Subpath & Negative Boundary Hardening Slice:** Mount workspace locally under simulated subpath `/privacy-policy-senandungperdana/` and audit both pages across `375x812`, `768x1024`, `1280x800`, and `1440x900` viewports (zero horizontal overflow, CTA height `>= 44px`, `:focus-visible` outline, `prefers-reduced-motion: reduce`, narrow-screen email wrapping, `0` external runtime network calls, `0` HTTP 404 local resources). Apply any surgical fixes in `styles.css` if defects surface. | `REQ-003`, `CON-002`, `CON-003`, `CON-004` | `AC-006`, `AC-007` | `TASK-004` | 1 (S) | [x] | 2026-12-22 |
| **TASK-008** | **Google Play Console Operational Handoff Deliverable:** Compile the verified post-push checklist specifying the exact target URL (`https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html`) to replace broken `https://diskominfo.bandung.go.id/hubungi-kami` in Google Play Console → App content → Data safety before January 3, 2027, plus proposed Conventional Commit message (no auto-commit). | `REQ-007` | `AC-009` | `TASK-007` | 0 (XS) | [x] | 2026-12-22 |
| **TASK-009** | **VERIFY (`check:full`):** Execute full consolidated audit verifying `AC-001` through `AC-009` across all 4 production deliverables (`index.html`, `account-deletion.html`, `styles.css`, `assets/diskominfo_kota.png`), live HTTP 200 checks on all external `<a>` destinations, and `git status` hygiene (zero stray temporary files). | `REQ-001`–`REQ-007`, `CON-001`–`CON-004` | `AC-001`–`AC-009` | `TASK-008` | `-` | [x] | 2026-12-22 |
| **TASK-010** | **APPROVAL:** 🛑 Final Pause Gate — Present full verification evidence and await explicit user confirmation to proceed to `/to-review` and user-approved git commit/push. | `-` | `-` | `TASK-009` | `-` | [x] | 2026-12-22 |

---

## 4. Contingency Plan B (Have Two Strings to Your Bow)

*Pólya Heuristic: Prepare concrete fallbacks before implementation begins.*

- **Risk / Failure Point 1 (Reference Emblem Asset Download Unavailable):**
  - **Primary Strategy (Plan A):** Fetch the verified official Diskominfo Kota Bandung emblem (`https://diskominfobdgjabar.github.io/privacy-policy-halobandung/assets/diskominfo_kota.png`, previously verified HTTP 200) and commit it locally at `assets/diskominfo_kota.png`.
  - **Contingency Strategy (Plan B):** If the download fails or yields an invalid/corrupted binary, author a clean, self-contained vector emblem (`assets/diskominfo_kota.svg`) using Diskominfo's official teal palette as a lossless local fallback until the user drops the official PNG into `assets/`.
  - **Trigger Condition:** HTTP fetch fails or downloaded file fails PNG magic-byte (`89 50 4E 47`) / size (`> 0` and `< 150 KB`) check during `TASK-001`.

- **Risk / Failure Point 2 (GitHub Pages Propagation Delay or Play Console Re-Crawl Cache):**
  - **Primary Strategy (Plan A):** After user pushes to `main`, verify live `HTTP 200` on `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html`, then submit the updated URL in Google Play Console → App content → Data safety.
  - **Contingency Strategy (Plan B):** If GitHub Pages still returns `404` after 5 minutes, inspect repository Settings → Pages deployment logs (`main` / root) and confirm no accidental `.nojekyll` or workflow conflict exists; never submit the URL in Play Console until live `HTTP 200` is confirmed externally.
  - **Trigger Condition:** Live HTTP probe against GitHub Pages returns `404` more than 5 minutes post-push.

---

## 5. Symmetry, Invariants & Problem Variation (Pólya, p. 199–214)

- **Symmetric Operations & Round-Trip Navigation ($f^{-1}(f(x)) = x$):**
  - `index.html` (`href="account-deletion.html"`) $\leftrightarrow$ `account-deletion.html` (`href="index.html"`): Users and automated crawlers can round-trip seamlessly between both documents under both root (`/`) and GitHub Pages project subpath (`/privacy-policy-senandungperdana/`).
  - Legal Disclosure Symmetry: `What Will Be Deleted` (account profile, personal account data, preferences, user account history) $\leftrightarrow$ `What May Be Retained` (active/legally mandated DP3A violence incident reports, security logs, fraud/legal records, anonymized data) — mutually clear with zero contradiction between `index.html` and `account-deletion.html`.
- **Variation of the Problem (Boundary & Edge Exploration):**
  - *Viewport Variation:* `320px` (ultra-narrow phone), `375px` (standard mobile), `768px` (tablet), `1280px` (laptop), `1440px` (wide desktop) — `0px` horizontal overflow and wrapped long email strings.
  - *Network / Environment Variation:* Offline / external-CDN-blocked environment (`0` external requests), missing default mail client (visible plain-text email + subject line in prose), and broken image `alt` resilience.
- **SOLID & Clean Code Checks at Blueprint Stage:**
  - *Single Responsibility (SRP):* `index.html` owns Privacy Policy semantics; `account-deletion.html` owns Account Deletion instructions; `styles.css` owns all visual tokens & layout rules (zero inline `<style>` in HTML).
  - *DRY / Don't Repeat Yourself:* Shared tokens, typography, card elevation, and button hover/focus rules live strictly once in `styles.css`.
  - *Scope Proportionality:* Zero speculative JS, zero Node build pipeline, zero premature abstraction.

---

## 6. Risks & Extracted Assumptions

*Upstream Spec (`v1.2.0 Approved`) contains **zero** unresolved `[ASSUMPTION]` tags (all 4 original assumptions and 2 clarifications were formally locked across Clarification Iterations 1–3; Certified Readiness Score: 100/100). Residual operational risks tracked below:*

- **[RISK-001] Dual-Side Remediation Oversight:** Pushing the new static files to GitHub Pages without manually updating Google Play Console → App content → Data safety will leave the `"Further action required"` alert unresolved past January 3, 2027.  
  *Mitigation:* Explicit `TASK-008` (`AC-009`) operational checklist + live post-push HTTP 200 verification reminder.
- **[RISK-002] Future APK SDK Drift:** If Senandung Perdana later adds a mapping SDK, camera/GPS permission, or ad network, `index.html` Section `Third-Party Services` and `Information Collection and Use` must be updated in lockstep with the Play Console Data Safety form.  
  *Mitigation:* Documented in Decisions Log #1; modular section structure in `index.html` makes single-list updates trivial.
- **[RISK-003] Git Subpath Relative Path Regression:** Any accidental leading slash (`/styles.css`, `/account-deletion.html`, `/assets/diskominfo_kota.png`) breaks on GitHub Pages subpath hosting.  
  *Mitigation:* Automated negative boundary assertion in `TASK-002`, `TASK-005`, `TASK-007`, and `TASK-009` (`AC-007`).

---

## 7. Rollback & Recovery Strategy

If any regression occurs after pushing to `main`:

1. **Git Revert (Zero-History-Loss Rollback):**
   ```bash
   git revert HEAD
   git push github main
   ```
   *(Restores previous `index.html` on GitHub Pages within ~1–2 minutes while keeping history intact).*
2. **Play Console Safety Guard:** Only update Google Play Console → App content → Data safety **after** verifying live `HTTP 200` on `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html`, ensuring the live Play Store listing is never pointed at an unverified URL.

---

## 8. 🚩 Pre-Flight Self-Correction Checklist (Anti-Patterns)

- [x] **No Horizontal Slicing:** Phase 1 lands `account-deletion.html` end-to-end; Phase 2 lands `index.html` end-to-end; Phase 3 hardens cross-viewport/subpath boundaries & handoff.
- [x] **No Bloated Tasks (XL):** Maximum task size is **M (3 files)** (`TASK-001`); remaining tasks are **S (1–2 files)** or **XS (0–1 file)**.
- [x] **Strict Traceability:** Every actionable task (`TASK-001`, `TASK-004`, `TASK-007`, `TASK-008`) maps explicitly to `REQ-001..007`, `CON-001..004`, and `AC-001..009` with zero orphaned tasks.
- [x] **Deterministic Dependencies:** `Dep` flows strictly bottom-up (`TASK-001` $\to$ `TASK-002` $\to$ `TASK-004` $\to$ `TASK-005` $\to$ `TASK-007` $\to$ `TASK-008` $\to$ `TASK-009`).
- [x] **Mandatory Verification & Approval:** Every phase concludes with explicit `VERIFY` (`check:task` / `check:full`) and `APPROVAL` pause gates.
