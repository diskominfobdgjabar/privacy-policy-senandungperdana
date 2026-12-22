---
title: "Senandung Perdana Privacy Policy & Account Deletion Compliance Site"
version: "1.2.0"
date_created: "2026-12-22"
last_updated: "2026-12-22"
status: "Approved"
discovery_ref: "docs/discovery/senandung-perdana-privacy-compliance-discovery.md"
audit_ref: "docs/audit/senandung-perdana-privacy-compliance-spec-clarification.md"
decisions_ref: "docs/audit/senandung-perdana-privacy-compliance-spec-decisions.md"
glossary_ref: "CONTEXT.md"
tags: ["polya", "spec", "clean-architecture", "google-play-compliance", "static-web"]
---
<!-- markdownlint-disable -->

# Technical Specification: Senandung Perdana Privacy Policy & Account Deletion Compliance Overhaul

## 1. Pólya Phase 1: Understanding the Problem

### 1.1 The Unknown (Goal & Desired State)

We are architecting and specifying a Google Play-compliant static web presence hosted on GitHub Pages (`https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/`) for the mobile application **Senandung Perdana** (`gov.dp3akotabdg.senandung_perdana`), published by **Diskominfo Kota Bandung** in collaboration with **Dinas Pemberdayaan Perempuan dan Perlindungan Anak (DP3A) Kota Bandung** (Bandung City Women's Empowerment and Child Protection Service).

Completion is defined by reaching the following observable target state:

1. **Modernized Privacy Policy (`index.html`):** Replaces the legacy 2023 generator output (`[VERIFIED: index.html:1-217]`) with a semantic, WCAG 2.1 AA-compliant, responsive multi-card page adopting the refined **Halo Bandung** visual architecture (`Option B` from the Discovery Draft) while incorporating metadata hygiene from **Si Epon Kota Bandung**.
2. **Public Account Deletion Resource (`account-deletion.html`):** Introduces a dedicated, publicly accessible HTTP 200 endpoint explaining exact steps to request account deletion, identity verification requirements, processing SLA (14 business days), scope of deleted data, and lawful retention exceptions — directly remediating the Google Play Console **User Data — Account Deletion Requirement** violation prior to **January 3, 2027**.
3. **Shared Presentation Layer (`styles.css`) & Local Branding Assets (`assets/`):** Eliminates the ~110–130 lines of duplicated inline `<style>` observed in both Halo Bandung and Si Epon by consolidating all design tokens, responsive grids, system font stack, and accessibility rules into one shared stylesheet with **100% zero external network requests** (no Bootstrap CDN, no Google Fonts CDN), paired with locally committed Diskominfo Kota Bandung branding assets.
4. **Operational Remediation Runbook (Play Console Handoff):** Provides the exact verified URL (`https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html`) to replace the broken `https://diskominfo.bandung.go.id/hubungi-kami` (`HTTP 404`) entry inside Google Play Console → App content → Data safety.

- **Explicit Non-Goals (Out of Scope):**
  - Building an authenticated backend API, interactive database form, or automated account-deletion execution pipeline (account deletion requests are submitted via email to `android@diskominfo.bandung.go.id` and processed manually after identity verification, identical to Halo Bandung and Si Epon).
  - Introducing a Node.js build pipeline, Static Site Generator (Eleventy/Astro/Next.js), or GitHub Actions bundler (violates Scope Proportionality / YAGNI for a 2-page GitHub Pages site).
  - Modifying the Senandung Perdana mobile application APK source code or DP3A Kota Bandung backend databases.
  - Implementing multi-language toggling (Indonesian/English switcher) — English-only legal copy is explicitly locked for this remediation cycle (Decision #3).

### 1.2 The Data (Inputs, State & Source-Grounded Context)

- **Existing Repository State (`diskominfobdgjabar/privacy-policy-senandungperdana`, branch `main`):**
  - `index.html` (`[VERIFIED: index.html:1-217]`): Single HTML file generated on `2023-11-02` (`[VERIFIED: index.html:195]`).
    - Contact email: `android@diskominfo.bandung.go.id` (`[VERIFIED: index.html:199]`).
    - Publisher link: `https://diskominfo.bandung.go.id/` (`[VERIFIED: index.html:204,210]`).
    - Current declared collected items: `Internet, Network Status, Gallery, Network State .` (`[VERIFIED: index.html:53]`).
    - Current declared third-party services: `Google Play Services`, `AdMob`, `Google Analytics for Firebase`, `Firebase Crashlytics`, `Facebook`, `Fabric` (`[VERIFIED: index.html:67-114]`).
    - Legacy defects verified: missing `lang` attribute (`[VERIFIED: index.html:2]`), missing `<meta name="description">`, non-semantic `<strong>` headings (`[VERIFIED: index.html:26,49,118,128,142,159,167,176,189,196]`), unused `bootstrap.bundle.min.js` (`[VERIFIED: index.html:19-23]`), and 23 empty `<!---->` artifacts (`[VERIFIED: index.html:115,188]`).
- **Verified Live External Endpoints:**
  - Live Privacy Policy URL: `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/` (`HTTP 200`, served directly from `main`).
  - Live Account Deletion URL (target): `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html` (currently `HTTP 404`).
  - Broken Play Console Data Safety URL: `https://diskominfo.bandung.go.id/hubungi-kami` (`HTTP 404` — exact violation reported in Google Play Console screenshot).
  - Live Google Play Store Listing: `https://play.google.com/store/apps/details?id=gov.dp3akotabdg.senandung_perdana` (`HTTP 200`, official listing title: `Senandung Perdana`; verified description: violence prevention, detection, and incident reporting tool for women and children launched by DP3A Kota Bandung).
  - Verified Reference Assets on Halo Bandung: `https://diskominfobdgjabar.github.io/privacy-policy-halobandung/assets/diskominfo_kota.png` (`HTTP 200`).
- **Session / Runtime State:** Stateless static HTML/CSS documents served over HTTPS via GitHub Pages. No cookies, no client-side storage, no JavaScript runtime state required.

### 1.3 The Condition (Requirements, Constraints & Invariants)

*Every requirement and constraint carries a unique sequential ID for 100% traceability into `docs/plan/` and automated verification:*

#### Functional Requirements (`REQ-XXX`)

- **REQ-001 `[Discovery Ref: Section 2 — Unknown & Conditions]` (Dedicated Public Account Deletion Page):**
  The repository MUST publish `account-deletion.html` at the repository root so GitHub Pages serves it at `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html` with `HTTP 200` and zero authentication wall. The page MUST explicitly display:
  1. Official app name (`Senandung Perdana`), official Google Play developer/publisher name (`Diskominfo Kota Bandung`), and collaborating agency attribution (**Dinas Pemberdayaan Perempuan dan Perlindungan Anak (DP3A) Kota Bandung**).
  2. Step-by-step instructions to submit an account deletion request via email (`android@diskominfo.bandung.go.id`) with a pre-filled `mailto:` subject (`Account Deletion Request - Senandung Perdana`).
  3. Required verification details (full name, application name `Senandung Perdana`, account identifier such as username/email/phone number, explicit permanent deletion statement, and verification contact info).
  4. Processing timeline (**14 business days** following identity verification).
  5. Explicit breakdown of **What Will Be Deleted** (account profile, associated personal account data, preferences, and user account history) and **What May Be Retained** (explicitly specifying that active or legally mandated **violence incident reports and case records** managed by DP3A Kota Bandung for legal proceedings or women's and children's protection may be retained or anonymized as required by applicable law, alongside security logs, fraud prevention/dispute resolution records, and aggregated/anonymized data).
  6. Help/support contact section (`Need Help`).

- **REQ-002 `[Discovery Ref: Section 2 & 3.1]` (Modernized & Compliant Privacy Policy Page):**
  `index.html` MUST be refactored to serve as the canonical Privacy Policy for **Senandung Perdana**, containing the Hero Header (Diskominfo emblem, `Diskominfo Kota Bandung` eyebrow, `<h1>` title, lead overview referencing both Diskominfo Kota Bandung as publisher and DP3A Kota Bandung as collaborating domain agency, and 3 primary action links: `Account Deletion Request`, `View on Google Play`, `Contact by Email`), the institutional footer (`DISKOMINFO KOTA BANDUNG`), and all **16 required `<h2>` compliance sections** matching `PrivacyPolicyPageContract.requiredSections`:
  1. `Quick Summary` (aside panel highlighting account deletion availability and the 14-business-day SLA).
  2. `Account Deletion Request` (card with prominent CTA button to `account-deletion.html` and email submission button).
  3. `Information Collection and Use` (enumerating account identifiers, internet/network status, optional device Gallery/Media access where relevant for reporting/service features, technical/diagnostic telemetry, explicit statement that precise location is not collected, and service communication usage — with redundant `Network State` wording removed).
  4. `Third-Party Services` (strictly locked to the 3 live-verified active services: `Google Play Services`, `Google Analytics for Firebase`, and `Firebase Crashlytics`, each with `target="_blank" rel="noopener noreferrer"`; `AdMob`, `Facebook`, and deprecated `Fabric` are strictly excluded).
  5. `Log Data and Cookies` (diagnostic log collection and third-party cookie notice).
  6. `Disclosure of Information` (legal process, safety/fraud/government request, trusted service providers).
  7. `Service Providers` (purpose of engagement and confidentiality obligations).
  8. `Opt-Out Rights` (uninstallation instructions).
  9. `Data Retention` (active usage retention, deletion/de-identification upon request, and explicit statutory retention/anonymization carve-out for active or legally required DP3A violence incident reports, security logs, and legal records).
  10. `Account Deletion Request Procedure` (mirrors required verification fields, 14-business-day SLA, permanent loss of account access, and the DP3A incident report retention/anonymization carve-out).
  11. `Children's Privacy` (under-13 policy and parental contact path).
  12. `Security` (physical/electronic/procedural safeguards and non-absolute security disclaimer).
  13. `Links to Other Sites` (third-party external website disclaimer).
  14. `Changes to This Privacy Policy` (periodic update notice and updated effective date `2026-12-22`).
  15. `Your Consent` (acknowledgment and consent clause).
  16. `Contact Us` (support email `android@diskominfo.bandung.go.id` and publisher/agency attribution).

- **REQ-003 `[Discovery Ref: Section 2 — Conditions]` (Bidirectional Cross-Page Navigation & External Links):**
  - `index.html` MUST provide working relative links to `account-deletion.html` in both the Hero section and the `Account Deletion Request` section.
  - `account-deletion.html` MUST provide a working relative link back to `index.html` (`Review the Privacy Policy`) and an external link to Google Play (`https://play.google.com/store/apps/details?id=gov.dp3akotabdg.senandung_perdana`).
  - All external links MUST include `target="_blank" rel="noopener noreferrer"`.
  - All `mailto:` links MUST use properly percent-encoded query parameters (`?subject=Account%20Deletion%20Request%20-%20Senandung%20Perdana` and `?subject=Privacy%20Inquiry%20-%20Senandung%20Perdana`).

- **REQ-004 `[Discovery Ref: Section 4 — Option B]` (Shared Presentation Stylesheet & Branded Multi-Card Architecture):**
  All layout, typography, color tokens, card surfaces, button states, and responsive grid rules MUST be extracted into a single shared `styles.css` file referenced by both `index.html` and `account-deletion.html` (zero inline `<style>` duplication, zero Bootstrap CDN CSS/JS dependency, zero Google Fonts external requests).

- **REQ-005 `[Discovery Ref: Section 3.2 & 5]` (Local Self-Contained Brand Assets):**
  The repository MUST host `assets/diskominfo_kota.png` locally inside `assets/` for both the Hero emblem and favicon (`<link rel="icon">` / `<link rel="apple-touch-icon">`), rendered with explicit `width`, `height`, and descriptive `alt` attributes — zero hotlinking to external repositories.

- **REQ-006 `[Discovery Ref: Section 3.1]` (HTML5 Semantics, SEO Metadata & Hygiene):**
  Both `index.html` and `account-deletion.html` MUST declare `<!doctype html>`, `<html lang="en">`, `<meta charset="utf-8" />`, `<meta name="viewport" content="width=device-width, initial-scale=1" />`, descriptive `<meta name="description">`, unique `<title>`, favicon links, single `<h1>` per page, hierarchical `<h2>` headings, semantic `<main>`, `<section>`, `<aside>`, `<footer>`, and zero leftover generator comments (`<!---->`).

- **REQ-007 `[Discovery Ref: Section 1.1]` (Play Console Operational Handoff Verification):**
  The implementation MUST leave a clear, verified post-deployment checklist documenting the exact GitHub Pages URL (`https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html`) required to update Google Play Console → App content → Data safety before January 3, 2027.

#### Non-Functional Constraints & Invariants (`CON-XXX`)

- **CON-001 (Zero-Build GitHub Pages Compatibility):** All deliverable files (`index.html`, `account-deletion.html`, `styles.css`, `assets/*`) MUST be served statically from the root of branch `main` with zero compilation step, zero bundler, and zero client-side JavaScript (`0 KB` JS payload).
- **CON-002 (WCAG 2.1 AA Accessibility & Contrast):**
  - Body text (`--ink` `#1f2933`, `--muted` `#52606d`) against `--card` (`#ffffff`) and `--page-bg` (`#f6f7f4`) MUST maintain contrast ratio $\ge 4.5:1$ (verified: `14.7:1` / `13.7:1` for `--ink`, `6.4:1` / `5.97:1` for `--muted`).
  - White button text (`#ffffff`) on `--brand` (`#0f766e`) and `--brand-dark` (`#134e4a`) MUST maintain $\ge 4.5:1$ (verified: `5.52:1` and `9.2:1`).
  - Interactive links and buttons MUST provide visible `:focus-visible` outlines ($\ge 3:1$ contrast), minimum `44px` interactive tap height, and `prefers-reduced-motion: reduce` support.
- **CON-003 (Responsive Viewport Integrity):** Both pages MUST render with zero horizontal overflow (`scrollWidth <= clientWidth`) across mobile (`375px`), tablet (`768px`), and desktop (`1280px` / `1440px`) viewports.
- **CON-004 (Privacy, Security & 100% Zero External Runtime Requests Invariant):** Neither page may load third-party tracking scripts, analytics cookies, external JavaScript bundles, external CSS frameworks, external webfont CDNs (no Google Fonts `<link>`), or external hotlinked images. All rendered assets (`styles.css`, `assets/diskominfo_kota.png`) MUST be served strictly from the same origin via relative paths, ensuring `0` external runtime network calls. External `<a>` links MUST enforce `rel="noopener noreferrer"` to prevent reverse tabnabbing.

### 1.4 Condition Sanity Check & Completeness Audit (Pólya, p. 7, 33)

- **Is the condition sufficient to determine the unknown?** **Yes (100% Sufficient).** Structural, visual, accessibility, hosting, Google Play compliance, DP3A legal retention, dual institutional attribution, SDK list, and zero-external-request invariants are fully resolved and locked via Clarification Iterations 1–2 (`docs/audit/senandung-perdana-privacy-compliance-spec-decisions.md`).
- **Is it insufficient?** **No.** All previously open content items (`[ASSUMPTION-001]`–`[ASSUMPTION-004]` and `[CLARIFICATION-001]`–`[CLARIFICATION-002]`) have been decisively settled by the user and cross-checked against the live Google Play listing (`gov.dp3akotabdg.senandung_perdana`).
- **Is it redundant or contradictory?** **None remaining.** Legacy redundancies (`Network Status` / `Network State`), deprecated SDKs (`Fabric`), unverified ad/social SDKs (`AdMob`, `Facebook`), and generic deletion-vs-DP3A-case-retention contradictions have all been eliminated.
- **Did you use ALL the data?** Yes — Play Console screenshot details, broken `hubungi-kami` URL, live Play Store package ID (`gov.dp3akotabdg.senandung_perdana`), existing `index.html` contact email (`android@diskominfo.bandung.go.id`), and both Halo Bandung and Si Epon reference structures are fully incorporated.
- **Did you use the WHOLE condition?** Yes — every Google Play Account Deletion policy element (app/developer identity, request steps, deleted vs. retained categories, SLA, public HTTP 200 reachability, bidirectional links) is mapped to explicit `REQ-XXX` and `AC-XXX` IDs.

### 1.5 Indirect Proof & Negative Invariant Analysis (Pólya, p. 162–171)

*Assume the negation of each critical invariant (Reductio ad Absurdum) to verify defensive barriers:*

- **Negative Hypothesis 1 (Broken Relative Paths on GitHub Pages Subpath):**
  *Assume* links use root-absolute paths (`/account-deletion.html`, `/styles.css`, `/assets/diskominfo_kota.png`).
  *Contradiction & Safe Prevention:* Because this site is hosted on a GitHub Pages **project subpath** (`https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/`), root-absolute paths resolve to `https://diskominfobdgjabar.github.io/account-deletion.html` and return **HTTP 404**! Therefore, **ALL internal links, stylesheets, icons, and images MUST strictly use relative paths** (`account-deletion.html`, `index.html`, `styles.css`, `assets/diskominfo_kota.png`).
- **Negative Hypothesis 2 (External CDN Outage or Government Firewall Block):**
  *Assume* the site depends on `cdn.jsdelivr.net` (Bootstrap CSS/JS) for layout and styling, and a reviewer or mobile network blocks or times out on jsDelivr.
  *Contradiction & Safe Prevention:* The page collapses into unstyled raw HTML, breaking visual hierarchy and mobile usability. By authoring layout and component styling in self-contained local `styles.css` (zero Bootstrap CDN), layout integrity is mathematically invariant to external CDN availability.
- **Negative Hypothesis 3 (Missing App/Developer Attribution on Account Deletion Page):**
  *Assume* `account-deletion.html` omits the exact Play Store app name (`Senandung Perdana`) or developer name (`Diskominfo Kota Bandung`), or omits the "What Will Be Deleted / What May Be Retained" clauses.
  *Contradiction & Safe Prevention:* Google Play policy reviewers automatically reject the Data Safety form under the User Data — Account Deletion policy. Both pages enforce mandatory presence of `Senandung Perdana`, `Diskominfo Kota Bandung`, `What Will Be Deleted`, `What May Be Retained`, and `14 business days` in automated verification checks.
- **Negative Hypothesis 4 (Stale / Mismatched Third-Party SDK Declarations & Legal Retention Conflict):**
  *Assume* `AdMob`, `Facebook`, or `Fabric` remain listed in `index.html`, OR `account-deletion.html` promises unconditional deletion of active DP3A violence incident reports.
  *Contradiction & Safe Prevention:* Contradicts Google Play Data Safety declarations and conflicts with statutory child/women protection record obligations. Prevented by strictly locking the 3 verified SDKs (`Google Play Services`, `Google Analytics for Firebase`, `Firebase Crashlytics`) and explicitly stating the DP3A legal retention/anonymization carve-out in both pages.

---

## 2. Ubiquitous Language & Domain Glossary (`CONTEXT.md`)

*All canonical domain terminology below is formally registered in root [`CONTEXT.md`](../../CONTEXT.md) per `.agents/standards/CONTEXT-FORMAT.md`:*

- **Senandung Perdana:** The Bandung City Government mobile application for preventing, detecting, and reporting incidents of violence against women and children (`gov.dp3akotabdg.senandung_perdana`).  
  _Avoid_: Senandung App, Aplikasi Perdana
- **Dinas Komunikasi dan Informatika Kota Bandung:** The Bandung City municipal communications and informatics agency (Diskominfo Kota Bandung) acting as the official Google Play publisher and technical maintainer (`android@diskominfo.bandung.go.id`).  
  _Avoid_: Admin, Vendor, Third Party
- **Dinas Pemberdayaan Perempuan dan Perlindungan Anak Kota Bandung:** The Bandung City municipal women's empowerment and child protection agency (DP3A Kota Bandung) that operates the Senandung Perdana public protection program.  
  _Avoid_: Dinas Sosial, Operator Eksternal
- **Public Account Deletion Resource:** The publicly accessible web page (`account-deletion.html`) explaining how users request permanent deletion of their application account and personal data outside the mobile app.  
  _Avoid_: Contact Page, Support Form, Hubungi Kami
- **Data Safety Declaration:** The mandatory Google Play Console compliance disclosure detailing an application's data collection, sharing, security practices, and account deletion endpoint.  
  _Avoid_: Play Store Description, App Metadata
- **Processing Service Level Agreement:** The maximum administrative turnaround window of 14 business days (Processing SLA) to complete a verified account deletion request.  
  _Avoid_: Instant Deletion, Unspecified Timeline
- **Violence Incident Report:** A user-submitted report concerning an incident of violence against women or children handled under DP3A Kota Bandung protection and legal record obligations.  
  _Avoid_: Generic Feedback, User Comment

---

## 3. Assumptions & Open Clarifications (All Resolved)

*All provisional assumptions and open clarifications from v1.0.0 have been formally settled across Clarification Iterations 1–2 (`docs/audit/senandung-perdana-privacy-compliance-spec-decisions.md`). Zero open blockers remain:*

| ID | Status | Locked Decision (Verified by User) |
| :--- | :---: | :--- |
| **`[ASSUMPTION-001]`** | `RESOLVED` | Refined **Halo Bandung** multi-card layout (Hero + Quick Summary + responsive 2-column grid + Diskominfo emblem + Google Play CTA) built with **one pure self-contained `styles.css`** and zero Bootstrap CDN dependency. |
| **`[ASSUMPTION-002]` / `[CLARIFICATION-001]` / `[CLARIFICATION-002]`** | `RESOLVED` | Active third-party services strictly scoped to `Google Play Services`, `Google Analytics for Firebase`, and `Firebase Crashlytics` (`AdMob`, `Facebook`, and deprecated `Fabric` removed). Collected data covers account identifiers, internet/network status, and optional device Gallery/Media access where relevant; no precise location collected. |
| **`[ASSUMPTION-003]`** | `RESOLVED` | Official contact email remains `android@diskominfo.bandung.go.id`; deletion processing SLA locked at **14 business days** following identity verification. |
| **`[ASSUMPTION-004]`** | `RESOLVED` | Legal copy locked to **English**; local `assets/diskominfo_kota.png` serves as both Hero emblem and favicon (zero hotlinking). |
| **Iteration 2 — Decision #4** | `RESOLVED` | Account deletion removes account profile and personal account data, while explicitly stating that active or legally mandated **violence incident reports / case records** managed by DP3A Kota Bandung for legal proceedings or women's and children's protection may be retained or anonymized under applicable law. |
| **Iteration 2 — Decision #5** | `RESOLVED` | Dual institutional attribution: **Diskominfo Kota Bandung** prominently displayed as official Google Play developer/publisher alongside **Dinas Pemberdayaan Perempuan dan Perlindungan Anak (DP3A) Kota Bandung** as collaborating domain agency. |
| **Iteration 2 — Decision #6** | `RESOLVED` | **100% Zero External Runtime Requests** (`CON-004`): zero Google Fonts CDN calls; pure local system font stack (`system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`). |

---

## 4. Setting Up Equations & Expressive Notation (Pólya, p. 134–141)

*Formalizing the static compliance site as strict structural contracts so invalid links, missing policy clauses, or broken relative paths are deterministically detectable.*

- **Type-Driven Domain Invariants:**
  - `RelativeAssetPath` MUST match `^(assets/[a-z0-9_.-]+\.(png|svg|webp|ico)|styles\.css|index\.html|account-deletion\.html)$` — forbids root-absolute `/` paths that break on GitHub Pages subpaths.
  - `ExternalHttpsUrl` MUST start with `https://` and pair with `rel="noopener noreferrer"` and `target="_blank"`.
  - `IsoDateString` (`YYYY-MM-DD`) governs the `Changes to This Privacy Policy` effective date (strictly $\ge$ `2026-12-22`).
  - `MandatoryPolicySectionId` (Closed Union Type) enumerates every required compliance heading so no legal clause can be accidentally dropped.

### 4.1 Data Transfer Objects (DTOs) & Interfaces (Content & Verification Contract)

*Note: Per Scope Proportionality (`CON-001`), these TypeScript interfaces serve as the formal specification contract for our static HTML/CSS pages and automated verification script — no TypeScript runtime is shipped to the browser.*

```typescript
export type RelativePagePath = "index.html" | "account-deletion.html";
export type RelativeAssetPath =
  | "styles.css"
  | "assets/diskominfo_kota.png";

export interface ExternalPolicyLink {
  readonly label:
    | "Google Play Services"
    | "Google Analytics for Firebase"
    | "Firebase Crashlytics";
  readonly href:
    | "https://www.google.com/policies/privacy/"
    | "https://firebase.google.com/support/privacy";
  readonly target: "_blank";
  readonly rel: "noopener noreferrer";
}

export interface SiteIdentityContract {
  readonly appName: "Senandung Perdana";
  readonly packageId: "gov.dp3akotabdg.senandung_perdana";
  readonly developerName: "Diskominfo Kota Bandung";
  readonly developerFullName: "Dinas Komunikasi dan Informatika Kota Bandung";
  readonly collaboratingAgencyShort: "DP3A Kota Bandung";
  readonly collaboratingAgencyFullName: "Dinas Pemberdayaan Perempuan dan Perlindungan Anak (DP3A) Kota Bandung";
  readonly developerUrl: "https://diskominfo.bandung.go.id/";
  readonly playStoreUrl: "https://play.google.com/store/apps/details?id=gov.dp3akotabdg.senandung_perdana";
  readonly contactEmail: "android@diskominfo.bandung.go.id";
  readonly deletionSlaBusinessDays: 14;
  readonly effectiveDate: "2026-12-22";
  readonly hostedBaseUrl: "https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/";
}

export interface PrivacyPolicyPageContract {
  readonly filePath: "index.html";
  readonly lang: "en";
  readonly title: "Privacy Policy for Senandung Perdana";
  readonly metaDescription: string; // non-empty, 110-160 chars
  readonly requiredSections: readonly [
    "Quick Summary",
    "Account Deletion Request",
    "Information Collection and Use",
    "Third-Party Services",
    "Log Data and Cookies",
    "Disclosure of Information",
    "Service Providers",
    "Opt-Out Rights",
    "Data Retention",
    "Account Deletion Request Procedure",
    "Children's Privacy",
    "Security",
    "Links to Other Sites",
    "Changes to This Privacy Policy",
    "Your Consent",
    "Contact Us"
  ];
  readonly thirdPartyServices: readonly ExternalPolicyLink[];
}

export interface AccountDeletionPageContract {
  readonly filePath: "account-deletion.html";
  readonly lang: "en";
  readonly title: "Account Deletion Request for Senandung Perdana";
  readonly metaDescription: string; // non-empty, 100-160 chars
  readonly mailtoHref: "mailto:android@diskominfo.bandung.go.id?subject=Account%20Deletion%20Request%20-%20Senandung%20Perdana";
  readonly privacyPolicyBackLink: "index.html";
  readonly requiredSections: readonly [
    "How to Request Deletion",
    "Processing Time",
    "What Will Be Deleted",
    "What May Be Retained",
    "Need Help"
  ];
}
```

### 4.2 Database Schema / Persistence Models & Migration Strategy

- **Persistence Model:** Flat Git-versioned static assets on branch `main` of `diskominfobdgjabar/privacy-policy-senandungperdana`, automatically published by GitHub Pages:
  ```text
  privacy-policy-senandungperdana/
  ├── index.html                  # Privacy Policy (replaces legacy 2023 file in place)
  ├── account-deletion.html       # New Google Play Account Deletion public resource
  ├── styles.css                  # Shared design tokens, layout grid, and accessibility rules
  └── assets/
      └── diskominfo_kota.png     # Local official Diskominfo Kota Bandung emblem (and favicon)
  ```
- **Backward Compatibility & Rollout (Expand-Migrate-Contract):**
  1. **Expand:** Commit `styles.css`, `assets/diskominfo_kota.png`, new `account-deletion.html`, and updated `index.html` to `main`. Existing Privacy Policy URL (`.../privacy-policy-senandungperdana/`) remains continuously valid (`HTTP 200`, zero URL breaking change).
  2. **Verify Live:** Confirm both `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/` and `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html` return `HTTP 200` on GitHub Pages.
  3. **Migrate (Play Console):** Update the Google Play Console → App content → Data safety → **Delete account URL** field from broken `https://diskominfo.bandung.go.id/hubungi-kami` to `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html` and submit for review.
  4. **Contract:** No legacy routes exist to deprecate; monitor Play Console status until the `"Further action required"` warning clears prior to January 3, 2027.

### 4.3 API Error Contract, Idempotency & 5 UI States Matrix

- **HTTP Delivery & Idempotency Contract:** Pure `GET` / `HEAD` static document delivery (`HTTP 200 OK`, inherently idempotent and cacheable). Zero server-side mutations or API endpoints.
- **Design Token System (`styles.css` — Single Source of Truth):**
  - `--page-bg: #f6f7f4` (canvas), `--card: #ffffff` (elevated surface), `--ink: #1f2933` (headings/primary), `--muted: #52606d` (body copy), `--brand: #0f766e` (primary interactive accent), `--brand-dark: #134e4a` (hover/focus/link accent), `--brand-soft: rgba(15, 118, 110, 0.10)` (eyebrow badge surface), `--line: #d9e2ec` (card hairline), `--focus-ring: #134e4a`.
  - Typography: `system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif` (100% pure local system font stack, zero external Google Fonts requests); base `1rem` (`16px`), body line-height `1.7`, heading line-height `1.2`, max readable prose measure constrained comfortably inside card grid (`max-width: 1140px` container).
  - Spatial Rhythm: Strict `4px`/`8px` increments (`0.5rem`, `0.75rem`, `1rem`, `1.25rem`, `1.5rem`, `1.75rem`, `2rem`, `3rem`).
- **The 5 UI States Matrix (Applicable to Static Web Delivery & Asset Loading):**

| UI State | Trigger / Condition | Required Behavior & Accessibility Invariant |
| :--- | :--- | :--- |
| **Populated** *(Primary)* | Standard HTTPS load on mobile (`375px`), tablet (`768px`), or desktop (`1280px+`) | Full multi-card layout rendered cleanly; single `<h1>`; responsive 2-column grid at `>= 1200px` (and 3-column summary row on `account-deletion.html` at `>= 992px`); distinct `default`, `hover`, `focus-visible`, and `active` styles on all buttons/links; touch targets `>= 44px` height. |
| **Loading** | Slow mobile network while local logo image loads | Zero render-blocking JS and zero external font requests (`0ms` instant typography paint, zero FOIT/FOUT); explicit `width="80" height="80"` on emblem prevents Cumulative Layout Shift (CLS = 0). |
| **Partial** | Strict corporate/government firewall blocking external CDNs | Zero runtime impact: 100% of styling (`styles.css`), typography (system font stack), and imagery (`assets/diskominfo_kota.png`) are served from the same GitHub Pages origin. |
| **Error** | Image asset fails to load, OR user has no default email client configured for `mailto:` button | Meaningful `alt="Diskominfo Kota Bandung emblem"` preserves semantic brand context on broken image; every `mailto:` button is paired with the visible plain-text email address (`android@diskominfo.bandung.go.id`) and exact subject line in prose so users can copy-paste into webmail. |
| **Empty** *(N/A Guard)* | Static compliance pages never have zero-record states | Guarded at build/verification time: automated test asserts zero empty `<section>` elements, zero `TODO`/`Lorem ipsum` placeholders, and all mandatory sections populated. |

### 4.4 Observability, Telemetry & SLIs (RED / USE Metrics)

- **Zero-PII Privacy Invariant:** Because this is a privacy compliance site, **zero** client-side analytics trackers, telemetry beacons, or cookies are permitted.
- **Availability & Compliance SLIs:**
  - **Availability SLI:** `GET` to `/` and `/account-deletion.html` MUST return `HTTP 200` with `Content-Type: text/html` (monitored post-push via automated HTTP check).
  - **Compliance SLI:** Play Console Data Safety alert transitions from `Further action required` to compliant prior to `2027-01-03`.

---

## 5. Clean Architecture Seams & Component Boundaries

> [!NOTE]
> **Architectural Pragmatism Check:** This project is a **Lightweight Static Compliance Web Site (2 HTML pages + 1 stylesheet + 1 static asset)**. Per `clean-code-clean-architecture.instructions.md` Section 6 (*Scope Proportionality*), forcing a 4-layer `domain/usecases/adapters/frameworks` directory hierarchy would be pedantry. Instead, we enforce clean **Separation of Concerns (SRP)** across four proportional static seams:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    STATIC COMPLIANCE SITE SEAMS                         │
├─────────────────────────────────────────────────────────────────────────┤
│  1. Content & Legal Semantics Seam (index.html, account-deletion.html)  │
│     • Pure semantic HTML5 document structure & compliance prose         │
│     • Zero inline <style>, zero inline <script>, zero framework lock-in │
├─────────────────────────────────────────────────────────────────────────┤
│  2. Presentation & Design Token Seam (styles.css)                       │
│     • Single source of truth for CSS custom properties (tokens)         │
│     • Responsive CSS Grid/Flexbox layouts & WCAG 2.1 AA focus states    │
├─────────────────────────────────────────────────────────────────────────┤
│  3. Static Brand Assets Seam (assets/)                                  │
│     • Local self-contained branding media (diskominfo_kota.png)         │
├─────────────────────────────────────────────────────────────────────────┤
│  4. Automated Verification Seam (local check script / Playwright audit) │
│     • Validates HTML landmarks, relative links, mailto encoding,        │
│       zero generator artifacts, and mobile/desktop viewport bounds      │
└─────────────────────────────────────────────────────────────────────────┘
```

- **Content Seam (`index.html`, `account-deletion.html`):** Depends only on relative paths to `styles.css` and `assets/`. Owns legal wording, heading hierarchy, ARIA/alt semantics, and cross-links.
- **Presentation Seam (`styles.css`):** Pure CSS with zero dependency on external CDNs. Consumed identically by both HTML documents so styling changes occur in one place (SRP + DRY).
- **Asset Seam (`assets/diskominfo_kota.png`):** Immutable binary media stored locally in Git so GitHub Pages serves it from the same origin.
- **Verification Seam:** Deterministic script run locally during `/to-code` and `/to-review` (without polluting published static assets) checking all structural, link, contrast, and responsive invariants.

---

## 6. Acceptance Criteria (Given-When-Then)

*Every Acceptance Criterion maps deterministically to `REQ-XXX` and `CON-XXX` for verification in `docs/plan/`:*

- **AC-001 (Account Deletion Page Compliance — `REQ-001`, `CON-001`):**  
  *Given* `account-deletion.html` is placed at the repository root and served via GitHub Pages or local HTTP server,  
  *When* an unauthenticated user or Google Play reviewer requests `account-deletion.html`,  
  *Then* the response returns `HTTP 200` and displays `Senandung Perdana`, `Diskominfo Kota Bandung`, `DP3A Kota Bandung`, all 5 required sections (`How to Request Deletion`, `Processing Time`, `What Will Be Deleted`, `What May Be Retained` including the DP3A violence incident report retention/anonymization carve-out, `Need Help`), the email `android@diskominfo.bandung.go.id`, the `14 business days` SLA, and the pre-filled `mailto:` button.

- **AC-002 (Modernized Privacy Policy Completeness — `REQ-002`, `REQ-006`):**  
  *Given* `index.html` is opened in a browser or parsed by an HTML validator,  
  *When* the DOM is inspected,  
  *Then* it declares `<html lang="en">`, non-empty `<meta name="description">`, exactly one `<h1>` (`Privacy Policy for Senandung Perdana`), all 16 required `<h2>` headings from `PrivacyPolicyPageContract.requiredSections`, an updated effective date (`>= 2026-12-22`), zero `<!---->` comment artifacts, and zero unused `<script>` tags.

- **AC-003 (Bidirectional Navigation & External Link Hygiene — `REQ-003`, `CON-004`):**  
  *Given* both `index.html` and `account-deletion.html` are parsed,  
  *When* all `<a href>` attributes are audited,  
  *Then* `index.html` links to `account-deletion.html` (relative path, no leading `/`) at least twice (Hero and Account Deletion Request card), `account-deletion.html` links back to `index.html` (relative path), both pages link to `https://play.google.com/store/apps/details?id=gov.dp3akotabdg.senandung_perdana`, every external `https://` link carries `target="_blank"` and `rel="noopener noreferrer"`, and every `mailto:` subject is properly percent-encoded.

- **AC-004 (Shared Stylesheet & 100% Zero External Runtime Asset Dependency — `REQ-004`, `CON-001`, `CON-004`):**  
  *Given* `index.html`, `account-deletion.html`, and `styles.css` in the repository root,  
  *When* static references are inspected,  
  *Then* both HTML files link `<link rel="stylesheet" href="styles.css" />`, contain zero `<style>` blocks, zero `<script>` tags, zero external `<link href="https://...">` stylesheet/font tags (no `cdn.jsdelivr.net`, no `fonts.googleapis.com`, no `fonts.gstatic.com`), and zero Bootstrap references.

- **AC-005 (Local Self-Contained Brand Assets — `REQ-005`, `CON-004`):**  
  *Given* `assets/diskominfo_kota.png` is committed to the repository,  
  *When* all `<img>` and `<link rel="icon">` elements in both HTML files are resolved against the workspace root,  
  *Then* every referenced file exists locally with `size > 0`, uses a relative path (`assets/...`), and every `<img>` specifies explicit `width`, `height`, and non-empty `alt` text.

- **AC-006 (Responsive Layout & Accessibility Compliance — `CON-002`, `CON-003`):**  
  *Given* both pages are rendered in a browser across viewports `375x812` (mobile), `768x1024` (tablet), and `1280x800` (desktop),  
  *When* layout metrics and computed styles are inspected,  
  *Then* horizontal overflow is strictly `0px` (`document.documentElement.scrollWidth <= window.innerWidth`), all CTA buttons have minimum height `>= 44px`, `:focus-visible` outlines are defined in `styles.css`, and `prefers-reduced-motion: reduce` is respected.

- **AC-007 (Negative Boundary — Subpath Portability Guard — `REQ-003`, `CON-001`):**  
  *Given* both HTML files are served under a simulated GitHub Pages subpath (`/privacy-policy-senandungperdana/`),  
  *When* all local href/src URLs are resolved against that subpath,  
  *Then* zero local links start with `/` (root-absolute) and every resolved stylesheet, image, and sibling page returns `HTTP 200` (zero `404` resource failures).

- **AC-008 (Third-Party SDK & Data Accuracy Gate — `REQ-002`, Decisions #1 & #4):**  
  *Given* the locked SDK and data list for Senandung Perdana (`Google Play Services`, `Google Analytics for Firebase`, `Firebase Crashlytics`),  
  *When* `index.html` is audited prior to push,  
  *Then* `AdMob`, `Facebook`, and deprecated `Fabric` are strictly absent, duplicate `"Network State"` wording is eliminated, optional Gallery/Media access and non-collection of precise location are clearly stated, and every listed third-party privacy URL returns `HTTP 200` (or valid `3xx -> 200`) with zero broken external links.

- **AC-009 (Play Console Operational Handoff — `REQ-007`):**  
  *Given* implementation is verified locally and ready for deployment to branch `main`,  
  *When* the completion handoff summary is generated,  
  *Then* it provides the exact verified production Account Deletion URL (`https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html`) alongside step-by-step instructions to replace the broken `https://diskominfo.bandung.go.id/hubungi-kami` entry in Google Play Console → App content → Data safety before January 3, 2027.

### 6.1 Value Sourcing & Positive Input Coverage Table

*Every value rendered across `AC-001..AC-009` is traced to its exact named source:*

| Required Output / Displayed Value | AC Ref | Named Source (`Config` / `Verified File [file:line]` / `Locked Decision`) | Boundary / Edge Variation |
| :--- | :---: | :--- | :--- |
| `appName` (`Senandung Perdana`) | `AC-001`, `AC-002` | `Verified Play Store H1: gov.dp3akotabdg.senandung_perdana` & `[VERIFIED: index.html:6,28]` | Exact case-sensitive match to Google Play listing |
| `packageId` (`gov.dp3akotabdg.senandung_perdana`) | `AC-003` | `Verified Google Play Console screenshot & live Play Store HTTP 200` | URL query parameter `id=...` properly formatted |
| `developerName` (`Diskominfo Kota Bandung`) | `AC-001`, `AC-002` | `[VERIFIED: index.html:28,213]` & `CONTEXT.md` | Full formal name `Dinas Komunikasi dan Informatika Kota Bandung` in footer/contact |
| `collaboratingAgency` (`DP3A Kota Bandung`) | `AC-001`, `AC-002` | `Verified Play Store description`, `CONTEXT.md` & `Decisions Log #5` | Full name `Dinas Pemberdayaan Perempuan dan Perlindungan Anak (DP3A) Kota Bandung` |
| `incidentReportRetentionPolicy` | `AC-001`, `AC-002` | `CONTEXT.md` & `Decisions Log #4 (DP3A legal/child-protection carve-out)` | Distinguishes deleted account profile vs. legally retained/anonymized active incident reports |
| `metaDescription` (`index.html` & `account-deletion.html`) | `AC-002`, `AC-001` | `Static Page Contract (100–160 chars, unique per page)` | Non-empty, free of raw HTML entities or truncation |
| `contactEmail` (`android@diskominfo.bandung.go.id`) | `AC-001`, `AC-003` | `[VERIFIED: index.html:199]` & `Decisions Log #3` | Plain text fallback alongside `mailto:` link for users without desktop mail app |
| `deletionSlaBusinessDays` (`14 business days`) | `AC-001`, `AC-002` | `CONTEXT.md` & `Decisions Log #3` | Subject to identity verification & legal retention carve-outs |
| `effectiveDate` (`2026-12-22`) | `AC-002` | `Implementation Release Date (ISO 8601 YYYY-MM-DD)` | Replaces stale `2023-11-02` `[VERIFIED: index.html:195]` |
| `playStoreUrl` | `AC-003` | `Verified HTTP 200: https://play.google.com/store/apps/details?id=gov.dp3akotabdg.senandung_perdana` | Must include `target="_blank" rel="noopener noreferrer"` |
| `accountDeletionRelativePath` (`account-deletion.html`) | `AC-001`, `AC-003`, `AC-007` | `Static Route Config (Relative Path)` | Must NOT start with `/` (breaks GitHub Pages project subpath) |
| `playConsoleRemediationUrl` | `AC-009` | `Derived: hostedBaseUrl + accountDeletionRelativePath` (`https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/account-deletion.html`) | Replaces verified HTTP 404 `https://diskominfo.bandung.go.id/hubungi-kami` |
| `brandEmblemPath` (`assets/diskominfo_kota.png`) | `AC-005`, `AC-007` | `Local Static Asset copied from Diskominfo Halo Bandung repo` & `Decisions Log #3` | Explicit `width`/`height` & `alt` fallback if image unavailable |
| `thirdPartyServices[]` (`3 live-verified HTTP 200 links`) | `AC-002`, `AC-008` | `Decisions Log #1` & Live HTTP 200 verification (`google.com/policies/privacy/`, `firebase.google.com/support/privacy`) | Zero deprecated (`Fabric`) or excluded (`AdMob`/`Facebook`) SDKs |
| `colorTokens` (`#f6f7f4`, `#ffffff`, `#1f2933`, `#52606d`, `#0f766e`, `#134e4a`) | `AC-004`, `AC-006` | `Reference Parity: Halo Bandung CSS tokens (WCAG 2.1 AA verified)` | Contrast $\ge 4.5:1$ text, $\ge 3:1$ focus ring |
| `fontStack` (`system-ui, -apple-system, ...`) | `AC-004`, `AC-006` | `Decisions Log #6 (100% Zero External Requests)` | Zero Google Fonts CDN calls; instant `0ms` offline rendering |

---

## 7. Testing Strategy & Dimensional Bounds

- **Testing Seam:** Static HTML DOM + CSS + HTTP subpath serving boundary (verified via automated PowerShell/Node DOM & link validation script plus real browser viewport check on local HTTP server mounted at `/privacy-policy-senandungperdana/`).
- **Dimension Checks:**
  - **Viewports:** `375px` (iPhone SE mobile), `768px` (tablet), `1280px` (standard laptop), `1440px` (wide desktop).
  - **Touch Targets:** Interactive CTA buttons `min-height >= 44px`.
  - **Payload & Dependency Bounds:** `0 KB` JavaScript; zero external CDN CSS frameworks; local image asset `< 150 KB`.
  - **Metadata Length Bounds:** `<meta name="description">` between `80` and `160` characters on both pages.
- **Extreme Limiting Cases (Specialization):**
  - **100% Offline & Firewall Resilience:** Verify complete rendering with `0` external network calls (zero Google Fonts, zero jsDelivr/Bootstrap requests) using local `styles.css`, local `assets/diskominfo_kota.png`, and system font stack.
  - **Long Narrow Screen (`320px`–`375px`):** Long URLs or email addresses (`android@diskominfo.bandung.go.id`) MUST wrap cleanly (`overflow-wrap: anywhere` / `word-break`) without forcing horizontal scroll.
  - **Broken External Link Check:** Every `https://` URL in both HTML files is probed via HTTP `HEAD`/`GET` to verify non-404 status before commit.

---

## 8. Architectural Decision Records (ADRs)

- **No ADR Required (Triple-Gate Evaluation):** All architectural choices in this specification (static HTML5 + shared `styles.css` without Bootstrap CDN, Halo Bandung multi-card visual parity, local emblem storage in `assets/`) are easily reversible **Two-Way Doors** with low blast radius and standard static web conventions. No formal `docs/adr/NNNN-slug.md` record is warranted.
