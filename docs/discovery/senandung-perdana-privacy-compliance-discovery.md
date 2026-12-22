---
document_type: discovery-draft
slug: senandung-perdana-privacy-compliance
status: Draft
repository: privacy-policy-senandungperdana
date: 2026-12-22
---
<!-- markdownlint-disable -->

# 🔭 Project Discovery Draft: Senandung Perdana Privacy Policy & Account Deletion Compliance Overhaul

**Document Type:** Phase 0 Discovery Draft  
**Target Repository:** `diskominfobdgjabar/privacy-policy-senandungperdana`  
**Status:** **Draft**  
**Architect:** Veteran Principal Fullstack Engineer  

---

## 1. Problem Statement & Business Opportunity (Getting Acquainted)

*Pólya Heuristic: Familiarity and Conception (Pólya, 1945, p. 33). Understand the problem as a whole, its primary purpose, and its overarching value.*

- **The Problem:** Google Play Console flagged **Senandung Perdana** (`gov.dp3akotabdg.senandung_perdana`) with status **"Further action required"** under the **User Data — Account Deletion Requirement** policy. Specifically:
  1. The Account Deletion URL currently declared in the Play Console Data Safety form (`https://diskominfo.bandung.go.id/hubungi-kami`) returns **HTTP 404 (Not Found)** (verified via live HTTP probe).
  2. The current repository (`https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/`) only serves a single legacy `index.html` generated on `2023-11-02` (`[VERIFIED: index.html:195]`) with no `account-deletion.html` page (`HTTP 404` on live GitHub Pages) and no account deletion or data retention sections.
- **Business Value & Why Now:** Google Play enforces a hard remediation deadline of **January 3, 2027**. Failure to provide a valid, policy-compliant public account deletion URL and align the Privacy Policy risks rejection of future app updates or enforcement action against the live app listing. Modernizing the site to match Diskominfo Kota Bandung's newer apps (**Halo Bandung** and **Si Epon Kota Bandung**) also elevates institutional credibility and public transparency.
- **Target Persona & Users:**
  - **Citizens / App Users** of Senandung Perdana who need transparent privacy disclosures and a clear path to request permanent account deletion without installing or logging into the app.
  - **Google Play Policy Reviewers** auditing the Data Safety form, Privacy Policy URL, and Account Deletion URL for compliance.
  - **Diskominfo Kota Bandung & DP3A Kota Bandung Administrators** maintaining compliance documentation and processing incoming deletion requests via email.

### 1.1 Premise Critique & Failure Inversion (Anti-"Yes-Man" Audit)

1. **Problem vs. Solution (Dual-Side Operational Dependency):** Updating files in this GitHub Pages repository alone will **not** resolve the Play Console violation. After publishing `account-deletion.html` to GitHub Pages, the developer **must also update the "Delete account URL" field in Google Play Console → App content → Data safety** from `https://diskominfo.bandung.go.id/hubungi-kami` to `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html` and submit the changes for review.
2. **Failure Inversion ("Why Might This Still Fail Google Play Review?"):**
   - **Data Safety Mismatch:** The legacy `index.html` currently declares third-party SDKs including `AdMob`, `Facebook`, and the deprecated `Fabric` (`[VERIFIED: index.html:75-114]`), and lists collected data awkwardly as `Internet, Network Status, Gallery, Network State` (`[VERIFIED: index.html:53]`). If these declarations contradict what is declared in the Google Play Data Safety form or what the APK actually collects (e.g., email, phone number, NIK/profile data, camera/gallery uploads), Google Play reviewers may reject the update on a secondary policy violation.
   - **Broken Assets / Unreachable URL:** If a branded layout (Halo Bandung style) references local assets (`assets/diskominfo_kota.png`, `assets/ic_profile.png`) that are not committed to this repository, broken images will degrade trust during review.
3. **Simpler 20/80 Alternative:** Deploying a clean, zero-dependency static `account-deletion.html` plus updated `index.html` (Si Epon pattern) already achieves 100% Google Play compliance with zero external asset or CDN failure risk. Adding Halo Bandung's visual polish and Diskominfo branding is a modest incremental step if the branding assets are readily available.

---

## 2. The Unknown, Known Data, and Operational Bounds

*Pólya Heuristic: Isolate the principal parts of the problem: What is the unknown? What are the data? What is the condition?*

| Element | Description |
| :--- | :--- |
| **The Unknown** | A Google Play-compliant, publicly hosted static web presence (`index.html` + `account-deletion.html`) for **Senandung Perdana** aligned with Diskominfo Kota Bandung's reference privacy sites, plus the exact operational checklist to remediate the Play Console Data Safety alert. |
| **Known Data** | - Existing repo: `diskominfobdgjabar/privacy-policy-senandungperdana` (branch `main`, GitHub Pages live at `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/`).<br>- Current single file: `index.html` (`[VERIFIED: index.html:1-217]`, effective date `2023-11-02`, contact `android@diskominfo.bandung.go.id`).<br>- Google Play listing: `https://play.google.com/store/apps/details?id=gov.dp3akotabdg.senandung_perdana` (verified HTTP 200, official title: `Senandung Perdana`).<br>- Broken Data Safety URL: `https://diskominfo.bandung.go.id/hubungi-kami` (verified HTTP 404).<br>- Reference sites (all verified HTTP 200): Halo Bandung (`index.html` + `account-deletion.html`) and Si Epon Kota Bandung (`index.html` + `account-deletion.html`). |
| **The Conditions & Invariants** | - **Public Accessibility:** Both `/` (`index.html`) and `/account-deletion.html` must return HTTP 200 on GitHub Pages without authentication walls or build failures.<br>- **Google Play Account Deletion Policy Invariants:** Must reference the exact app/developer name (`Senandung Perdana` / `Diskominfo Kota Bandung`), detail clear steps to request deletion, state what data is deleted vs. retained, and specify retention/processing timeframes (e.g., 14 business days).<br>- **Bidirectional Navigation:** `index.html` must prominently link to `account-deletion.html`, and `account-deletion.html` must link back to `index.html`.<br>- **Zero Build-Chain Friction:** Static HTML/CSS served directly by GitHub Pages from `main`.<br>- **Deadline:** Must be live and resubmitted in Play Console before **January 3, 2027**. |

---

## 3. Codebase Exploration & Architectural Critique

*Pólya Heuristic: Decomposing and Recombining (p. 75) & Analogy (p. 37). Examine existing components, critique architectural debt, and look for analogous solutions.*

### 3.1 Existing Topography Analysis

```text
privacy-policy-senandungperdana/
├── .agents/          # Pólya SDLC skills, rules, and instructions
├── AGENTS.md         # Workspace governance constitution
└── index.html        # Legacy single-file privacy policy (217 lines, generated 2023-11-02)
```

> [!NOTE]
> `docs/ARCHITECTURE.md` does not currently exist in this repository. Because this is a minimal static GitHub Pages site, formal mapping via `/to-map` is optional but available if the repository grows beyond static pages.

- **Relevant Files & Modules:**
  - `index.html` (`[VERIFIED: index.html:1-217]`): Monolithic static HTML page originally created by a third-party App Privacy Policy Generator.
- **Architectural Debt & Compliance Vulnerabilities:**
  - **Missing Account Deletion Endpoint (`[VERIFIED: live HTTP 404]`):** No `account-deletion.html` exists in the repository; `index.html` contains zero mention of account deletion, data retention, disclosure of information, opt-out rights, or user consent.
  - **HTML & Semantic Accessibility Debt:**
    - Missing `lang="en"` attribute on `<html>` (`[VERIFIED: index.html:2]`) and missing `<meta name="description">` (`[VERIFIED: index.html:3-24]`).
    - Uses `<strong>` tags inside `<p>` instead of semantic `<h1>`/`<h2>`/`<section>` landmarks (`[VERIFIED: index.html:26,49,118,128,142,159,167,176,189,196]`).
    - Loads unused Bootstrap 5.3.2 JS bundle (`bootstrap.bundle.min.js`) despite having zero interactive Bootstrap JS components (`[VERIFIED: index.html:19-23]`).
    - Contains 23 leftover empty comment artifacts `<!---->` from the legacy generator (`[VERIFIED: index.html:115,188]`).
  - **Content & Accuracy Smells:**
    - Redundant and awkward permission text: `"Internet, Network Status, Gallery, Network State ."` (`[VERIFIED: index.html:53]`).
    - Lists `AdMob`, `Facebook`, and deprecated `Fabric` (`[VERIFIED: index.html:75-114]`) — likely stale generator defaults that require factual verification against the real Senandung Perdana mobile app.
    - Effective date is outdated: `2023-11-02` (`[VERIFIED: index.html:195]`).

### 3.2 Analogous Solutions & Prior Art

Two live Diskominfo Kota Bandung reference repositories were fetched and analyzed:

| Attribute | Halo Bandung (`privacy-policy-halobandung`) | Si Epon (`privacy-policy-siepon`) |
| :--- | :--- | :--- |
| **File Topology** | `index.html`, `account-deletion.html`, `assets/diskominfo_kota.png`, `assets/ic_profile.png` | `index.html`, `account-deletion.html` (zero binary assets) |
| **Styling Architecture** | Bootstrap 5.3.8 CDN (CSS only) + Google Fonts (`Google Sans`) + inline `<style>` | 100% pure self-contained inline CSS, system font stack, zero external CDN calls |
| **Layout Structure** | Hero banner with Diskominfo emblem + `Quick Summary` aside panel + 2-column XL card grid + Google Play Store CTA + footer | Single-column centered `<article>` (`max-width: 920px` / `860px`) with clean border-divided sections and pill CTA buttons |
| **Color Identity** | Warm stone (`#f6f7f4`) + Deep Teal (`#0f766e` / `#134e4a`) | Cool slate (`#eff4f8`) + Civic Blue (`#0b5cab`) on index / Teal (`#0a6b64`) on deletion page |
| **Compliance Sections** | 14 structured sections (incl. Quick Summary, Account Deletion Request CTA, Data Retention, Account Deletion Procedure with 14 business days SLA, Disclosure, Opt-Out, Consent) | 15 structured sections (near-identical legal prose to Halo Bandung, linear article flow) |
| **Technical Smells Observed** | Inline CSS duplicated (~110 lines) across both HTML files; missing `<meta name="description">`; still lists deprecated `Fabric` in third-party links | Inline CSS duplicated (~130 lines) across both HTML files; accent color shifts unexpectedly between blue (`index.html`) and teal (`account-deletion.html`); still lists deprecated `Fabric` |

---

## 4. Candidate Architectures & Trade-Off Matrix

*Pólya Heuristic: The Inventor's Paradox (p. 121) — Evaluate whether a more general architectural abstraction provides a cleaner, more maintainable solution than narrow ad-hoc modifications.*

| Dimension | Option A: Minimal Zero-Dependency Parity (Si Epon Style) | Option B: Branded Multi-Card Parity with Shared Stylesheet (Halo Bandung Style, Refined) | Option C: Multi-App Static Site Generator |
| :--- | :--- | :--- | :--- |
| **Summary** | Single-column centered `<article>` layout for `index.html` and `account-deletion.html` with pure CSS (extracted to `styles.css`), zero external CDN or image dependencies. | Responsive multi-card layout with Hero, Quick Summary panel, Diskominfo Kota Bandung branding/favicon, Play Store CTA (`gov.dp3akotabdg.senandung_perdana`), `<meta name="description">`, and a shared `styles.css` (zero CSS duplication). | Introduce Node/Eleventy/Astro templating to generate policies across all Diskominfo apps from JSON configs. |
| **Clean Architecture Seams** | Clean separation of structure (`*.html`) and presentation (`styles.css`); proportional to static site scale. | Clean separation of structure (`*.html`), shared presentation (`styles.css`), and static brand assets (`assets/`). | Over-engineered build pipeline for a 2-page static repository. |
| **Complexity & Risk** | **Very Low.** Zero external asset or CDN dependency; fastest time to compliance. | **Low.** Requires sourcing/committing Diskominfo emblem & optional app icon into `assets/`; Bootstrap CDN optional (can be pure CSS Grid/Flex or Bootstrap 5.3 CSS). | **High.** Violates YAGNI and Scope Proportionality; introduces Node build & GitHub Actions deployment maintenance. |
| **Reversibility (Two-Way Door?)** | Easy (Two-Way Door). | Easy (Two-Way Door). | Moderate (One-Way Door for repo workflow). |
| **Recommendation** | Strong Pragmatic Alternative | **[RECOMMENDED]** | Deferred / Not Recommended |

---

## 5. Technical Feasibility Spikes & Open Risks

*Pólya Heuristic: Auxiliary Problem (p. 50). Can we introduce an easier, temporary stepping stone or prototype to resolve high-risk unknowns?*

- **Technical Check 1 (Verified): Live GitHub Pages & Broken Play Console URL**
  - **Spike / Feasibility Check:** Executed HTTP GET probes against the live endpoints and Play Store listing.
  - **Findings:**
    - `https://diskominfo.bandung.go.id/hubungi-kami` ➔ **HTTP 404 Not Found** (confirms exact cause of Play Console alert).
    - `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/` ➔ **HTTP 200 OK** (confirms GitHub Pages auto-publishing from `main` is active).
    - `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html` ➔ **HTTP 404 Not Found** (confirms file is missing).
    - `https://play.google.com/store/apps/details?id=gov.dp3akotabdg.senandung_perdana` ➔ **HTTP 200 OK**, official title: `Senandung Perdana`.
- **Technical Check 2 (Verified): Reference Brand Assets Availability**
  - **Spike / Feasibility Check:** Executed HTTP HEAD probes on Halo Bandung's assets.
  - **Findings:** `assets/diskominfo_kota.png` and `assets/ic_profile.png` both return **HTTP 200 OK** on Halo Bandung's repo (`diskominfobdgjabar.github.io/privacy-policy-halobandung/`).

### 5.1 Open Assumptions Requiring Confirmation Before Implementation

> [!WARNING] [ASSUMPTION-001]: Target Visual Pattern — Assuming Option B (Halo Bandung multi-card branded layout refined with shared `styles.css` and `<meta name="description">`) is preferred over Option A (Si Epon minimalist single-column layout). Must be confirmed by the user.

> [!WARNING] [ASSUMPTION-002]: Actual Data Collected & Third-Party SDKs — Current `index.html` lists `Internet, Network Status, Gallery, Network State` and third-party SDKs `Google Play Services`, `AdMob`, `Google Analytics for Firebase`, `Firebase Crashlytics`, `Facebook`, `Fabric` (`[VERIFIED: index.html:53,67-114]`). Before finalizing copy in `/to-spec`, the user must confirm which SDKs and data fields Senandung Perdana actually uses (e.g., whether `AdMob`, `Facebook`, and `Fabric` should be removed, and whether email/phone/gallery/location are collected) so the Privacy Policy strictly matches the Google Play Data Safety declaration.

> [!WARNING] [ASSUMPTION-003]: Contact Email & Processing SLA — Assuming `android@diskominfo.bandung.go.id` remains the official privacy & account deletion contact address and the **14 business days** deletion processing SLA (consistent with Halo Bandung and Si Epon) applies to Senandung Perdana (including coordination with DP3A Kota Bandung if DP3A manages the backend database).

> [!WARNING] [ASSUMPTION-004]: Branding Assets & Language — Assuming the primary legal copy stays in **English** (matching Halo Bandung, Si Epon, and existing `index.html` for smooth Google Play review) and that if Option B is chosen, the Diskominfo Kota Bandung emblem (`diskominfo_kota.png`) can be reused while a Senandung Perdana icon/favicon is either provided by the user or falls back to the Diskominfo emblem.

---

## 6. Strategic Recommendation & Handoff to Specification

- **Selected Architectural Path:** **Option B (Branded Multi-Card Parity with Shared Stylesheet)** — matches the flagship Diskominfo Kota Bandung visual language seen on Halo Bandung, eliminates duplicated inline CSS by extracting a clean shared `styles.css`, adds `<meta name="description">` and full semantic HTML/accessibility improvements from Si Epon, links directly to the live Senandung Perdana Google Play listing, and delivers a Google Play-compliant `account-deletion.html`.
- **High-Impact Decisions (ADR Candidate):** None required under Triple-Gate rules (static HTML/CSS layout choices are easily reversible Two-Way Doors).
- **Domain Vocabulary Candidates (`CONTEXT.md`):** Not required yet (small compliance site); key canonical entities are **Senandung Perdana** (`gov.dp3akotabdg.senandung_perdana`), **Diskominfo Kota Bandung** (developer/publisher), **DP3A Kota Bandung** (domain agency), and **Public Account Deletion Resource** (`account-deletion.html`).

### 6.1 Downstream Readiness Checklist (for `/to-prd` or `/to-spec`)

- [x] **The Unknown:** Target compliance deliverables (`index.html`, `account-deletion.html`, shared styling, and Play Console Data Safety URL update) are defined.
- [x] **The Data:** Existing repo state, live GitHub Pages URLs, broken Play Console URL (`404`), Play Store listing (`gov.dp3akotabdg.senandung_perdana`), and both reference sites are verified.
- [x] **The Condition:** Google Play User Data — Account Deletion invariants, bidirectional linking, public HTTP 200 availability, and the January 3, 2027 deadline are documented.
- [x] **Clean Architecture Seams:** Proportional static web separation (`*.html` semantic content, `styles.css` presentation, `assets/` static branding) is outlined without over-engineering.
- [ ] **Risks & Spikes:** Open content assumptions (`[ASSUMPTION-001]` through `[ASSUMPTION-004]`) remain to be confirmed by the user before locking the Technical Specification.

### 6.2 Forking Handoff Actions (`/to-prd` or `/to-spec`)

Choose the downstream path matching your workflow:

- **Path A (Optional Product Requirements — User Stories & SMART AC):**
  ```text
  /to-prd @docs/discovery/senandung-perdana-privacy-compliance-discovery.md Formulate Product Requirements Document (PRD) detailing user stories and acceptance criteria based on this Discovery Draft.
  ```

- **Path B (Direct Technical Specification — Fast-Track Blueprint, Recommended for this Scope):**
  ```text
  /to-spec @docs/discovery/senandung-perdana-privacy-compliance-discovery.md Formulate formal technical specification, content contract, and static site architecture based on this approved Discovery Draft.
  ```
