---
goal: Repository Architecture and Clean Architecture Seams Documentation
date_created: 2026-12-22
last_updated: 2026-12-22
status: 'Active'
tags: ["architecture", "clean-architecture", "polya-topography", "system-map", "static-site"]
---
<!-- markdownlint-disable -->

# Repository Architecture Documentation

![Status: Active](https://img.shields.io/badge/status-active-brightgreen)

This document serves as the canonical architectural map of the `privacy-policy-senandungperdana` repository. It outlines the system topology, proportional Clean Architecture seams, directory responsibilities, mechanical quality gates, and known architectural hotspots to assist developers and AI agents in navigating and maintaining the repository safely.

---

## 1. Executive Overview & Domain Context

*(Derived from `AGENTS.md`, `index.html`, and `docs/discovery/senandung-perdana-privacy-compliance-discovery.md`)*

- **System Purpose:** Public static privacy compliance website for the **Senandung Perdana** mobile application (`gov.dp3akotabdg.senandung_perdana`), developed and published by **Diskominfo Kota Bandung** for **DP3A Kota Bandung**. It provides citizens and Google Play Policy reviewers with transparent disclosures regarding personal data collection, third-party services, and account data handling.
- **Domain Ubiquitous Language:** No formal `CONTEXT.md` exists yet. Core canonical domain entities documented in the Phase 0 Discovery Draft include **Senandung Perdana** (`gov.dp3akotabdg.senandung_perdana`), **Diskominfo Kota Bandung** (developer/publisher), **DP3A Kota Bandung** (domain agency), **Privacy Policy Resource** (`index.html`), and **Public Account Deletion Resource** (`account-deletion.html`, currently missing).
- **Target Environments:** Static Web Hosting served directly via **GitHub Pages** from branch `main` (`https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/`), consumed by desktop/mobile web browsers, mobile in-app WebViews, and Google Play Console compliance auditors.

---

## 2. High-Level Tech Stack & Tooling

| Dimension | Technologies / Tools | Configuration Files |
| :--- | :--- | :--- |
| **Primary Language(s)** | HTML5, Inline CSS | `index.html` |
| **Core Frameworks** | Bootstrap `5.3.2` CSS and JS Bundle loaded via `cdn.jsdelivr.net` (with SRI hashes) | `index.html` (lines 13–23) |
| **Persistence / Storage** | None (pure stateless static HTML; zero database or backend runtime) | N/A |
| **Build & Packaging** | Zero-build direct static hosting via GitHub Pages (`main` branch) | None (no `package.json` or `.github/workflows/`) |
| **Testing Harnesses** | None configured yet (local host provides `pwsh`, `python` 3.12, `node`/`npm`/`npx`, `git`) | N/A |
| **Linter & Formatters** | None configured in repository yet (`markdownlint` rules documented in `.agents/instructions/markdown.instructions.md`) | `.agents/instructions/markdown.instructions.md` |

---

## 3. Pólya's Topological Map ("Draw a Figure")

*Pólya Heuristic (How to Solve It, p. 99): "Draw a figure... to find a lucid representation for your nongeometrical problem is an important step."*

### 3.1 C4 / High-Level System Container Topology

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                         Public Clients / Consumers                      │
│   [ Citizens / App Users ]  [ Google Play Reviewers ]  [ Mobile WebView]│
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ HTTPS GET /
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    GitHub Pages (Static Ingress / CDN)                  │
│      https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana│
│                        (Published directly from `main`)                 │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                 ┌───────────────────┴───────────────────┐
                 ▼                                       ▼
┌─────────────────────────────────┐     ┌─────────────────────────────────┐
│  Active Static Document         │     │  Missing Compliance Endpoint    │
│  [ index.html ]                 │     │  [ account-deletion.html ]      │
│  - Legal copy (effective 2023)  │     │  - Live Status: HTTP 404        │
│  - Inline <style>               │     │  - Required by Play Console     │
└────────┬───────────────┬────────┘     └─────────────────────────────────┘
         │               │
         ▼               ▼
┌──────────────────┐  ┌───────────────────────────────────────────────────┐
│ External CDN     │  │ Outbound Third-Party Policy & Agency Links        │
│ jsDelivr         │  │ - Google Play Services, AdMob, Firebase Analytics,│
│ Bootstrap 5.3.2  │  │   Crashlytics, Facebook, Fabric (deprecated)      │
│ (CSS + unused JS)│  │ - diskominfo.bandung.go.id                        │
└──────────────────┘  └───────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│               Repository Governance & Engineering Tooling               │
│  AGENTS.md  │  .agents/ (rules, instructions, standards, skills)        │
│  docs/discovery/senandung-perdana-privacy-compliance-discovery.md       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Clean Architecture Seams & Component Boundaries

*Dependency Rule: Source code dependencies MUST point inwards toward high-level business policies.*

> [!NOTE]
> **Scope Proportionality (*Pedantry vs. Mastery*):** Per `.agents/instructions/clean-code-clean-architecture.instructions.md` (Section 6), this repository is a lightweight static compliance microsite with zero server-side runtime, zero database, and zero business-compute logic. Rather than imposing an artificial enterprise `src/domain/` directory tree, Clean Architecture boundaries are mapped proportionally across **Content Contract**, **User Journeys**, **Presentation Adapters**, and **Static Delivery Drivers**.

```text
Entities (Legal & Domain Content Contract)
   └── App identity, publisher ownership, data collection disclosures, retention & deletion SLAs
Use Cases (Public Compliance User Journeys)
   └── 1. Read Privacy Policy (/)   2. Request Account Deletion (/account-deletion.html - planned)
Interface Adapters (Semantic Document Structure & Styling)
   └── Static HTML templates (index.html), shared CSS presentation seam (planned styles.css)
Frameworks & Drivers (Static Hosting, External CDNs & Outbound Links)
   └── GitHub Pages (`main`), jsDelivr Bootstrap 5.3.2 CDN, outbound third-party privacy URLs
```

### 4.1 Layer Breakdown

- **Entities / Legal Content Contract (Currently embedded in `index.html`):**
  - Contains: Canonical application metadata (*Senandung Perdana*, *Diskominfo Kota Bandung*), contact channel (`android@diskominfo.bandung.go.id`), personal information scope, third-party SDK disclosures, effective date (`2023-11-02`), and policy clauses.
  - Invariant: Legal statements and third-party SDK lists MUST accurately mirror the live Android APK (`gov.dp3akotabdg.senandung_perdana`) and Google Play Console Data Safety declarations.
- **Use Cases / Public Compliance Journeys (Root HTML routes):**
  - Contains: Currently only a single read-only journey (`/` ➔ `index.html`). The mandatory **Account Deletion Request** journey (`/account-deletion.html`) is not yet implemented.
  - Invariant: Every compliance journey must be publicly reachable over HTTPS (`HTTP 200`) with zero authentication walls.
- **Interface Adapters / Presentation Structure (`index.html`, planned `styles.css` & `assets/`):**
  - Contains: HTML markup, inline `<style>` rules (`index.html:7-12`), and Bootstrap layout class (`<body class="container">`).
  - Invariant: Presentation concerns (CSS/assets) should be decoupled from document markup when a second page (`account-deletion.html`) is introduced so styling is never duplicated across HTML files.
- **Frameworks & Drivers (GitHub Pages & External CDNs):**
  - Contains: GitHub Pages static file server bound to `main` on `github` remote (`diskominfobdgjabar/privacy-policy-senandungperdana`), external Bootstrap `5.3.2` CSS/JS CDN (`cdn.jsdelivr.net`), and outbound `<a target="_blank" rel="noopener noreferrer">` policy links.
  - Invariant: External script/stylesheet CDN resources MUST carry Subresource Integrity (`integrity`) and `crossorigin="anonymous"` attributes, and unused runtime scripts must be avoided.

---

## 5. Data Flow Lifecycle & Core Invariants

### 5.1 Standard Request/Execution Flow

```text
1. Visitor / Google Play Reviewer
   └── Navigates to https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/
2. GitHub Pages Ingress (Frameworks & Drivers)
   └── Serves static `index.html` directly from root of `main` branch (HTTP 200)
3. Browser Rendering Engine (Interface Adapter)
   └── Parses HTML DOM, applies inline `<style>`, fetches Bootstrap 5.3.2 CSS & JS from jsDelivr CDN
4. User Interaction (Outbound / Email Channel)
   └── Reads policy clauses, optionally clicks third-party privacy links (`rel="noopener noreferrer"`)
       or initiates email inquiry to `android@diskominfo.bandung.go.id`
```

### 5.2 Architectural Invariants

- **INV-001 (Public Accessibility & Zero Auth Wall):** All published compliance pages (`index.html` and future `account-deletion.html`) MUST be served statically as `HTTP 200` on GitHub Pages without login requirements, JavaScript-only rendering dependencies, or build-step failures.
- **INV-002 (Google Play Data Safety Parity):** Declared collected data categories, third-party service providers, contact email, and account deletion URL MUST remain strictly synchronized with the Google Play Console Data Safety form for `gov.dp3akotabdg.senandung_perdana`.
- **INV-003 (External Link & CDN Security Hygiene):** Every outbound `target="_blank"` link MUST include `rel="noopener noreferrer"`, and any external CDN resource MUST declare valid Subresource Integrity (`integrity`) and `crossorigin="anonymous"` attributes.
- **INV-004 (Bidirectional Navigation Symmetry — Target State):** Once `account-deletion.html` is added, `index.html` MUST link prominently to `account-deletion.html`, and `account-deletion.html` MUST link back to `index.html` with symmetric navigation and consistent branding.

---

## 6. Directory Tree Map & Responsibilities

### 6.1 Repository Topography

```text
privacy-policy-senandungperdana/
├── .agents/                                   # AI agent rules, instructions, standards, and skills
│   ├── instructions/                          # clean-code-clean-architecture, markdown, memory logs
│   ├── rules/                                 # PolyaOrchestrator.md base persona constitution
│   ├── skills/                                # Pólya SDLC skills (to-*) and impeccable frontend skill
│   └── standards/                             # ADR-FORMAT.md and CONTEXT-FORMAT.md templates
├── docs/                                      # Architecture maps and SDLC documentation artifacts
│   ├── discovery/                             # Phase 0 Discovery Drafts
│   │   └── senandung-perdana-privacy-compliance-discovery.md
│   └── ARCHITECTURE.md                        # This living architecture document
├── AGENTS.md                                  # Workspace governance rules and Pólya methodology
└── index.html                                 # Production static Privacy Policy page (217 lines)
```

### 6.2 Directory Responsibilities Matrix

| Directory / Module | Primary Purpose | Clean Architecture Layer | Allowed Dependencies | Rules & Constraints |
| :--- | :--- | :--- | :--- | :--- |
| `/` (`index.html`) | Public Privacy Policy document served at site root | Interface Adapter + Embedded Domain Copy | External CDN (optional, SRI-pinned), future local `styles.css` & `assets/` | Must render cleanly without JS; valid semantic HTML5 |
| `docs/` | Living architecture map, discovery drafts, specs, plans, ADRs | Engineering Documentation | None (Markdown artifacts) | Must follow `.agents/instructions/markdown.instructions.md` (English only) |
| `.agents/` | Pólya SDLC skills, orchestrator rules, instructions, memory | Engineering Governance | None | Read-only during normal feature coding; memory updated via `/to-memory` |
| `AGENTS.md` | Repository constitution and agent communication rules | Engineering Governance | References `.agents/` and `docs/` | Precedes all other agent instructions |

---

## 7. Key Configuration Files & Entry Points

- **Primary Production Entry Point:** `index.html` — Root document served by GitHub Pages at `https://diskominfobdgjabar.github.io/privacy-policy-senandungperdana/` (currently 217 lines, 8,715 bytes, effective date `2023-11-02`).
- **Git & Remote Publishing Config:** `.git/config` — Remote `github` points to `https://github.com/diskominfobdgjabar/privacy-policy-senandungperdana.git` (branch `main`, single initial commit `4fd2452 Pembuatan privacy policy`).
- **Discovery & Compliance Baseline:** `docs/discovery/senandung-perdana-privacy-compliance-discovery.md` — Documents verified HTTP 404 on the Play Console deletion URL (`https://diskominfo.bandung.go.id/hubungi-kami`), reference site comparisons (*Halo Bandung* & *Si Epon*), and remediation deadline (`2027-01-03`).
- **Workspace Governance & SDLC Config:** `AGENTS.md` and `.agents/rules/PolyaOrchestrator.md` — Define communication policy, Pólya heuristic pipeline, and quality gates.
- **CI / Build Pipeline:** None configured (`.github/workflows/` and `package.json` do not exist; GitHub Pages publishes raw repository files directly).

---

## 8. Mechanical Quality Constraints, Verification Commands & Ratchets

*Inspired by Constraint-Driven Development: Quality bars are enforced mechanically via speed-tiered commands, non-regressing ratchets, and Floor-Guard anti-tampering rules.*

### 8.1 The Immutable Quality Floor (Zero Setup, Always Enforced)

- **Zero Suppressions:** No `@ts-ignore`, `@ts-nocheck`, `@ts-expect-error`, `eslint-disable`, `html-validate-disable`, `# noqa`, or `gitleaks:allow` inserted to silence validation failures.
- **Zero Test Weakening:** No skipped validation checks, deleted assertions, or bypassed link/asset checks.
- **Zero Unimplemented Stubs:** No placeholder copy (`TODO`, `TBD`, `Lorem ipsum`) or empty leftover generator comments (`<!---->`) in completed production HTML pages.
- **Zero Secrets in VCS:** No API keys, tokens, credentials, or private URLs committed to the repository.
- **Zero Bar-Lowering:** Agents MUST NEVER lower numeric thresholds, payload ceilings, or verification checks in this file or future tool configurations.

### 8.2 Speed-Tiered Verification Commands (`check:fast`, `check:task`, `check:full`)

> [!IMPORTANT]
> This repository currently has **no `package.json`, no configured linter/test scripts, and no `gitleaks` binary installed on the local Windows host** (available local tools: `git`, `pwsh`, `python` 3.12, `node`, `npm`, `npx`). The commands below are zero-dependency, immediately executable mechanical checks tailored to this static HTML repository.

| Tier | Target Latency | When Executed | Exact CLI Command(s) |
| :--- | :--- | :--- | :--- |
| **`check:fast`** | `< 5s` | Every file edit (Micro level) | `git diff --check && python -c "import glob, re, sys; files=glob.glob('*.html'); errs=[]; [errs.append(f'{f}: secret-like pattern') for f in files if re.search(r'(AKIA[0-9A-Z]{16}|ghp_[A-Za-z0-9]{36}|-----BEGIN .*PRIVATE KEY-----)', open(f,encoding='utf-8').read())]; [errs.append(f'{f}: empty comment artifact') for f in files if '<!---->' in open(f,encoding='utf-8').read()]; print('\n'.join(errs) or 'check:fast PASS'); sys.exit(1 if errs else 0)"` |
| **`check:task`** | `< 30s` | End of each Vertical Tracer Bullet | `npx --yes html-validate *.html` (or offline fallback: Python `html.parser` check verifying balanced tags, `lang`, `<title>`, `<meta name="description">`, `<h1>`, and that all local `href`/`src` targets exist on disk) |
| **`check:full`** | `< 2m` | Macro Phase Checkpoint / `/to-review` / Pre-Push | Run `check:fast` + `check:task` + local static server smoke test (`python -m http.server 8765` + HTTP 200 verification on `/index.html` and `/account-deletion.html` + file size budget check) |

### 8.3 Non-Regressing Quality Ratchets (Measure & Hold)

*Measured baseline as of `2026-12-22`. Metrics may only improve (ratchet toward stricter compliance), never regress:*

| Metric / Dimension | Current Ratchet Floor / Ceiling | Required Direction | Checked By |
| :--- | :--- | :--- | :--- |
| **Static HTML Payload Size (uncompressed)** | `8.7 KB` baseline (`index.html`); Ceiling `<= 50 KB` per page | Must not grow (`<= Ceiling`) | `Get-Item *.html \| Select-Object Name, Length` |
| **Broken Local Asset / Internal Links** | `0` (verified on current `index.html`) | Must stay `0` (`<= 0`) | `check:task` local `href`/`src` existence check |
| **Unused JS Bundle Imports** | `1` legacy (`bootstrap.bundle.min.js` in `index.html:19-23`); Target `0` after overhaul | Must strictly decrease (`<= 1`, target `0`) | Manual / `check:task` audit |
| **Empty Generator Comments (`<!---->`)** | `23` legacy in `index.html:115,188`; Target `0` after overhaul | Must strictly decrease (`<= 23`, target `0`) | `check:fast` |
| **Hardcoded Secrets / Credentials in VCS** | `0` | Must stay `0` (`<= 0`) | `check:fast` (and `gitleaks detect --redact --no-banner` once installed) |

### 8.4 Approved Rule Exceptions (Time-Bounded)

*Legacy smells currently tolerated only until the planned compliance overhaul (`/to-spec` ➔ `/to-code`) replaces `index.html`:*

| ID | Rule / Check Bypassed | File Path & Line | Technical Rationale | Approved By | Expires On |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `EX-001` | Empty HTML comments (`<!---->`) & missing `lang`/`<meta name="description">` | `index.html:2,115,188` | Pre-existing legacy generator output prior to planned compliance overhaul | Pending Overhaul Baseline | `2027-01-03` |

---

## 9. Architectural Health & Known Seams

- **Primary Seams (Ready for Extension):**
  - **Root Static Page Seam (`/*.html`):** Adding `account-deletion.html` alongside `index.html` publishes immediately on GitHub Pages at `/account-deletion.html` with zero build configuration.
  - **Shared Presentation Seam (Planned `styles.css` & `assets/`):** Extracting CSS into a single shared stylesheet and storing brand assets (e.g., Diskominfo Kota Bandung emblem) under `assets/` will eliminate CSS duplication across pages.
- **Technical Debt / Hotspots:**
  - **Missing Account Deletion Endpoint (`HTTP 404`):** Blocks resolution of the Google Play Console *User Data — Account Deletion Requirement* alert (hard deadline: **2027-01-03**).
  - **Unused Runtime JavaScript:** `index.html:19-23` loads `bootstrap.bundle.min.js` from jsDelivr despite having zero JavaScript-powered UI components.
  - **Semantic & Accessibility Debt:** Missing `lang` attribute on `<html>` (`index.html:2`), missing `<meta name="description">`, `<p><strong>` used instead of `<h1>`/`<h2>`/`<section>` landmarks (`index.html:26-196`), and 23 empty `<!---->` comments (`index.html:115,188`).
  - **Stale & Unverified Legal Copy:** Lists deprecated `Fabric`, `AdMob`, and `Facebook` (`index.html:75-114`), awkward permission wording (`"Internet, Network Status, Gallery, Network State ."` at `index.html:53`), and outdated effective date `2023-11-02` (`index.html:195`).
  - **No `README.md` or Automated CI Validation:** Repository lacks onboarding documentation and automated pre-deploy HTML/link validation workflows.
- **Recent Architecture Decisions:**
  - No ADRs recorded in `docs/adr/` yet (static HTML/CSS layout decisions are reversible Two-Way Doors per `docs/discovery/senandung-perdana-privacy-compliance-discovery.md`).
