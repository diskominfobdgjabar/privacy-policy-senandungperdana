---
document_type: grilling-alignment-log
slug: senandung-perdana-privacy-compliance
phase: spec
target_document: "docs/spec/senandung-perdana-privacy-compliance-spec.md"
date: "2026-12-22"
---
<!-- markdownlint-disable -->

# 🥊 Pólya Grilling Alignment Log

**Session Focus:** Phase 1 Technical Specification — Senandung Perdana Privacy Policy & Account Deletion Compliance Overhaul  
**Target Spec:** `docs/spec/senandung-perdana-privacy-compliance-spec.md`  
**Companion Clarification Report:** `docs/audit/senandung-perdana-privacy-compliance-spec-clarification.md`  

---

## Key Decisions Settled

1. **Active Third-Party SDKs & Collected Personal Data (`[ASSUMPTION-002]`):** Chosen **Option A (Clean Diskominfo Standard)**.
   - *Rationale:* Aligns Senandung Perdana's Privacy Policy with Bandung City Government app architecture (`Google Play Services`, `Google Analytics for Firebase`, `Firebase Crashlytics`), removes deprecated `Fabric` and unverified `AdMob`/`Facebook` SDKs, deduplicates `Network Status`/`Network State`, and covers account identifiers, network info, and optional Gallery/Media access (without precise location).
   - *Trade-Off Accepted:* If Senandung Perdana later integrates a mapping SDK (e.g., Mapbox/Google Maps) or precise GPS, `index.html` must be updated in sync with the Play Console Data Safety form.

2. **Visual Design Pattern & CSS Architecture (`[ASSUMPTION-001]`):** Chosen **Option A (Refined Halo Bandung Multi-Card + Pure Self-Contained `styles.css`)**.
   - *Rationale:* Preserves Diskominfo Kota Bandung's modern flagship multi-card visual identity (Hero + Quick Summary + responsive 2-column grid + Play Store button) while removing external Bootstrap CDN failure risk and eliminating ~110 lines of duplicated inline `<style>` across both HTML pages.
   - *Trade-Off Accepted:* Custom CSS grid/button utilities (~160–200 lines in `styles.css`) are maintained locally instead of pulling Bootstrap utility classes from jsDelivr.

3. **Operational Contact, Deletion SLA, Language & Local Assets (`[ASSUMPTION-003]` & `[ASSUMPTION-004]`):** Chosen **Option A (Standard Diskominfo Parity)**.
   - *Rationale:* Keeps `android@diskominfo.bandung.go.id` as the official contact inbox, sets the processing SLA to **14 business days**, retains **English** legal copy for smooth Google Play compliance review, and hosts `assets/diskominfo_kota.png` locally (used for both Hero emblem and favicon, zero external hotlinking).
   - *Trade-Off Accepted:* English-only copy matches Halo Bandung and Si Epon; Indonesian translation is explicitly out of scope for this remediation cycle.

---

## Assumptions Updated

- `[ASSUMPTION-001]`: **Validated & Locked** — Refined Halo Bandung multi-card layout with shared pure `styles.css` (zero Bootstrap CDN).
- `[ASSUMPTION-002]`: **Validated & Locked** — Third-party services strictly scoped to `Google Play Services`, `Google Analytics for Firebase`, and `Firebase Crashlytics`; remove `AdMob`, `Facebook`, and `Fabric`; collected data covers account info, network status, and optional Gallery/Media access (no precise location).
- `[ASSUMPTION-003]`: **Validated & Locked** — Contact email `android@diskominfo.bandung.go.id`, processing SLA `14 business days`.
- `[ASSUMPTION-004]`: **Validated & Locked** — English language; local `assets/diskominfo_kota.png` for Hero emblem and favicon.

---

## Actionable Document Diffs

- **Target File:** `docs/spec/senandung-perdana-privacy-compliance-spec.md`
  - **Section 3 (`Assumptions & Open Clarifications`):** All 4 `[ASSUMPTION-001..004]` tags and `[CLARIFICATION-001..002]` items are now resolved per the locked decisions above (can be consumed directly by `/to-plan` alongside this Decisions Log).
  - **Section 4.1 (`PrivacyPolicyPageContract.thirdPartyServices`):** Lock exact 3-item external link array (`Google Play Services`, `Google Analytics for Firebase`, `Firebase Crashlytics`).
  - **Section 4.2 (`Persistence Model`):** Lock exact 4-file static footprint (`index.html`, `account-deletion.html`, `styles.css`, `assets/diskominfo_kota.png`).
- **ADR in `docs/adr/` required?** **No** — all decisions are reversible Two-Way Doors on a 2-page static compliance site.

---

## Iteration 2 — Additional Deep-Dive Decisions Settled

4. **Violence Incident Reports Retention Policy (`REQ-001`, `REQ-002`):** Chosen **Option A (Explicit Legal & Child-Protection Carve-Out)**.
   - *Rationale:* Verified from live Google Play listing (`gov.dp3akotabdg.senandung_perdana`) that Senandung Perdana enables Bandung residents to report incidents of violence against women and children. Explicitly distinguishing between deleted account profile data vs. legally retained/anonymized active incident reports protects DP3A Kota Bandung legally and directly satisfies Google Play's mandatory "What Will Be Deleted / What May Be Retained" disclosure rule.
   - *Trade-Off Accepted:* Slightly more nuanced retention copy compared to generic Halo Bandung text, tailored accurately to Senandung Perdana's public-safety mission.

5. **Dual Institutional Attribution (`REQ-001`, `REQ-002`, `SiteIdentityContract`):** Chosen **Option A (Diskominfo Kota Bandung + DP3A Kota Bandung)**.
   - *Rationale:* Displays **Diskominfo Kota Bandung** prominently as the official Google Play publisher/developer (strictly satisfying Google Play verification checks) while transparently naming **Dinas Pemberdayaan Perempuan dan Perlindungan Anak (DP3A) Kota Bandung** (Bandung City Women's Empowerment and Child Protection Service) as the collaborating domain agency.
   - *Trade-Off Accepted:* None — increases legal and public clarity with zero technical overhead.

6. **Typography & Strict Zero External Requests (`CON-004`):** Chosen **Option A (100% Zero External Requests — Pure System Font Stack)**.
   - *Rationale:* Eliminates Google Fonts `<link>` requests alongside Bootstrap CDN, ensuring zero third-party network calls (zero external IP logging on a privacy policy page), `0ms` typography paint, and 100% offline/firewall resilience using `system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`.
   - *Trade-Off Accepted:* Typography adapts natively to each visitor's OS sans-serif family rather than downloading a proprietary webfont.

### Iteration 2 Actionable Document Diffs

- **Target File:** `docs/spec/senandung-perdana-privacy-compliance-spec.md`
  - **Section 1.3 (`REQ-001`, `REQ-002`):** Include dual attribution (`Diskominfo Kota Bandung` as publisher + `DP3A Kota Bandung` as domain agency) and explicit incident-report retention/anonymization carve-out in `Data Retention`, `Account Deletion Request Procedure`, and `What May Be Retained`.
  - **Section 1.3 (`CON-004`) & Section 4.3 (`styles.css` Typography):** Lock strictly to **zero external runtime requests** (no Google Fonts `<link>`, pure system font stack).
  - **Section 6 (`AC-004`):** Assert zero external `<link href="https://...">` stylesheet/font tags in `<head>` (only local `styles.css` and local `assets/diskominfo_kota.png`).
