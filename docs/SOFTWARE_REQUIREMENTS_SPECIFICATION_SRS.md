# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
## Albert Linson Personal Intelligence Platform

- **Project Title:** Albert Linson Personal Intelligence Platform
- **Document Type:** Software Requirements Specification (SRS)
- **Standard:** IEEE SRS Template
- **Prepared By:** Albert Linson
- **Register No:** 26225037
- **Course:** Master of Computer Applications (MCA)
- **Portfolio URL:** [https://albert-linson-platform.albertkalampadan.workers.dev](https://albert-linson-platform.albertkalampadan.workers.dev)

---

## 1. Introduction

### 1.1 Purpose

The purpose of this Software Requirements Specification (SRS) document is to define the complete functional and non-functional requirements of the Albert Linson Personal Intelligence Platform (albert-linson-platform).

The system is engineered as an edge-native hybrid web platform and career intelligence operating system that unifies a privacy-hardened public professional portfolio, an evidence-grounded AI Digital Twin assistant, a private ATSForge AI Career Studio, an authenticated Faculty Review Content Management System (CMS), an internal FreeStack developer directory, and an autonomous inbound professional email identity monitor (hello@albert.does.software).

This updated specification incorporates all production enhancements, faculty review architecture updates, role-based access controls over career assets, anti-fabrication metric guardrails, visual project architecture blueprints, and automated Cloudflare CI/CD deployment workflows. It serves as an authoritative engineering and academic reference for developers, testers, faculty evaluators, and system maintainers throughout the software lifecycle.

### 1.2 Scope

Albert Linson Personal Intelligence Platform is a cloud-deployed full-stack web application running on Cloudflare Workers (Next.js 14 with OpenNext) backed by Cloudflare D1 SQLite storage, complemented by a local-first Python FastAPI ATS microservice and an autonomous Python email lifecycle daemon (AlbertEmailSetup).

The platform separates public recruiter-facing showcases from confidential career workspaces so visitors can evaluate verified professional experience, education, 16:9 project architecture blueprints, and academic research while protecting full resume exports, 4-tier skill matrices, job-matching workflows, and administrative configurations behind strict owner authentication.

The major objectives of the application are:

- Present a readable, WCAG 2.2 AA accessible public portfolio highlighting verified career history across 5 roles with ~50-word executive summaries and explicit separation of Tools & Platforms from Skills Applied.
- Enforce strict owner-only access controls across /resume, /skills, /matcher, /studio, /admin, and /freestack using PBKDF2-SHA256 / timing-safe authentication, HttpOnly session cookies, HTTP 401 API guards, and search engine shielding (robots.txt and noindex metadata).
- Maintain strict Anti-Fabrication & Factuality Guardrails across all KPI metrics, academic CGPAs (NEEDS_OWNER_INPUT until verified), and academic research (strictly limited to 2 verified research papers enforced by HTTP 422 checks).
- Integrate 16:9 SVG visual architecture blueprints and expandable technical drawers across all 8 verified software engineering projects with owner CMS image upload staging.
- Provide an ATSForge Career Studio with a 20-rule deterministic ATS scoring engine (0–100), explainable Job Description Matcher, zero-hallucination FactualityGuard, and vector PDF, native DOCX, plaintext, and JSON exporters.
- Operate an AI Digital Twin chatbot utilizing an OpenRouter multi-model free-tier cascade with a deterministic zero-hallucination knowledge base fallback.
- Monitor the claimed professional email identity (hello@albert.does.software on albert.does.software) across 7 lifecycle states, authoritative MX verification, SRS delivery tests, and a 45-day lease renewal schedule via Cloudflare Cron triggers.
- Maintain a private FreeStack Intelligence catalog indexing 1,369 curated free developer tools across 57 categories inside the Admin Control Center.
- Automate quality verification (Pytest suite, JSON schema parity, TypeScript compiler check, OpenNext production build) and zero-cost Cloudflare Workers deployment via GitHub Actions.

**Future Scope:**

- Direct outbound DKIM/SPF-verified email dispatching via custom apex domain integration while preserving inbound forwarding separation.
- Cloudflare R2 S3-compatible object storage activation for encrypted private resume versioning and production screenshot hosting.
- End-to-end automated Playwright/browser regression suite execution inside GitHub Actions CI pipelines.
- Direct OAuth calendar synchronization for automated interview scheduling and recruiter RSVP management.
- Reusable open-source portfolio and Faculty Review CMS template distribution for university cohorts.

### 1.3 Definitions, Acronyms & Abbreviations

| Term | Description |
| :--- | :--- |
| **SRS** | Software Requirements Specification (IEEE 830); in email infrastructure, Sender Rewriting Scheme (SRS) for SPF-compliant forwarding. |
| **AI** | Artificial Intelligence — used for OpenRouter LLM routing, FactualityGuard checks, and Digital Twin assistance. |
| **ATS** | Applicant Tracking System — automated software used by recruiters to parse, score, and filter candidate resumes. |
| **CMS** | Content Management System — private admin workspace governing DRAFT to PUBLISHED profile states. |
| **D1** | Cloudflare D1 — serverless edge relational SQLite database bound to the production Cloudflare Worker. |
| **JD** | Job Description — target role specification parsed by the multi-pillar JD Matcher engine. |
| **KPI** | Key Performance Indicator — quantitative outcome tracked under strict verified-evidence and baseline formulas. |
| **UI / UX** | User Interface / User Experience — Swiss Editorial, Warm Ivory, Modern Corporate, and Paper visual themes. |
| **API** | Application Programming Interface — Next.js edge route handlers and Python FastAPI REST endpoints. |
| **PBKDF2** | Password-Based Key Derivation Function 2 with SHA-256 used alongside timing-safe verification for owner authentication. |
| **MX** | Mail Exchanger — authoritative DNS record routing inbound email for albert.does.software to mail.does.software (Priority 10). |
| **Owner** | Authenticated platform owner (Albert Linson) holding full administrative, CMS, resume export, and matcher clearance. |
| **Visitor / Recruiter** | Unauthenticated public user inspecting portfolio pages, research papers, project blueprints, and the AI Digital Twin. |

### 1.4 References

1. IEEE Recommended Practice for Software Requirements Specifications (IEEE Std 830-1998).
2. Software Engineering: A Practitioner's Approach — Roger S. Pressman.
3. Next.js 14 App Router, React 18, and TypeScript Official Documentation.
4. Cloudflare Workers, OpenNext (@opennextjs/cloudflare), and Cloudflare D1 SQLite Documentation.
5. FastAPI, Pydantic v2, SQLAlchemy, ReportLab, and python-docx Official Documentation.
6. OpenRouter Unified Free-Tier LLM API Specification.
7. does.software Subdomain Forwarding & RFC 5321 / Sender Rewriting Scheme (SRS) Documentation.
8. W3C Web Content Accessibility Guidelines (WCAG 2.2 AA).

### 1.5 Overview

- **Section 1 – Introduction: **Describes the purpose, scope, platform objectives, future roadmap, definitions, and technical references.
- **Section 2 – Overall Description: **Explains the edge-native product perspective, system/user/hardware/software/communications interfaces, memory constraints, operations, site adaptation, and functional modules.
- **Section 3 – Specific Requirements: **Details external interfaces, functional requirements (FR-01 to FR-10), metric calculation formulas, UML sequence diagrams, requirement classes, performance targets, constraints, and quality attributes.
- **Section 4 – Supporting Information: **Provides the complete document Table of Contents and Index along with Appendixes covering the implemented tech stack, sample inputs, sample outputs, and conclusion.

---

## 2. Overall Description

### 2.1 Product Perspective

The Albert Linson Personal Intelligence Platform is a standalone, cloud-native web platform backed by serverless Cloudflare edge compute and complemented by local Python analytical engines. Users and recruiters interact with the public portfolio over HTTPS through any modern web browser, while the owner authenticates into protected workspaces.

The system consists of the following seven major architectural components:

1. **Frontend Presentation Layer (Next.js 14 & React 18): **Provides WCAG 2.2 AA responsive pages, interactive accordions, 16:9 SVG project architecture blueprints, an interactive 3D hero stage, and owner authentication gates.
2. **Edge API & Security Gateway (Next.js Route Handlers on Cloudflare Workers): **Enforces verifyAdminRequest session checks, sanitizes public /api/profile responses, executes TypeScript ATS and JD matching analysis, and manages HTTP 401/422 policy enforcement.
3. **Cloudflare D1 Relational Database (albert-linson-db): **Stores job requisitions, applications, outreach drafts, resume versions, CMS profile records, revision audit trails, privacy-safe analytics, email identity states, delivery tests, and 45-day renewal schedules.
4. **ATSForge AI Python Backend (FastAPI & SQLAlchemy): **Executes local-first 20-rule deterministic ATS scoring, zero-hallucination FactualityGuard checks, vector PDF generation (ReportLab), native zero-table DOCX generation (python-docx), and SQLite persistence.
5. **AI Digital Twin & OpenRouter Gateway: **Combines deterministic verified-profile Q&A matching with server-side OpenRouter free-tier model cascading (openrouter/free, google/gemini-2.0-flash-exp:free).
6. **Email Identity & Renewal Subsystem (Cloudflare Cron + AlbertEmailSetup): **Monitors hello@albert.does.software across 7 verification stages, MX Priority 10 DNS routing, SRS delivery validation, and daily 09:00 UTC Cron lease checks.
7. **Admin Governance & Faculty Review CMS (/admin & /admin/email-identity): **Provides multi-tab controls for 50-word experience summaries, tools/skills editing, verified KPI and CGPA entry, project visual uploads, FreeStack (1,369 services), and email health audits.

#### 2.1.1 System Interfaces

- Public Portfolio & Academic Showcase Interface (/, /about, /experience, /education, /projects, /research, /leadership).
- Owner Authentication & Master Passcode Verification Interface (OwnerAuthGate component and /api/auth).
- Protected Career Intelligence & Export Interface (/resume, /skills, /matcher, /studio, /api/ats/*).
- Private Faculty Review CMS & Email Monitoring Console (/admin, /admin/email-identity, /api/profile/cms, /api/admin/email-identity).
- Local Python Email Lifecycle Monitoring Web Interface (AlbertEmailSetup HTTP dashboard bound strictly to 127.0.0.1:3050).

#### 2.1.2 User Interfaces

1. **Home & Interactive Digital Twin Stage (/):**
   - Displays the owner's handwritten signature brand logo, verified headline, academic overview, and interactive 3D hero stage.
   - Embeds a globally accessible AI Digital Twin chatbot widget and direct recruiter contact actions (hello@albert.does.software and WhatsApp).
2. **Experience, Education & Projects Interfaces (/experience, /education, /projects):**
   - Renders compact experience cards featuring ~50-word executive summaries, clearly separated Tools & Platforms vs. Skills Applied badges, and accessible Read More accordions.
   - Displays verified education credentials for MCA (Currently Pursuing, 2024–2026), BCA (2022–2025), and Class XII CBSE (2022) with grading scale clarity.
   - Presents 8 software systems via 16:9 SVG architecture blueprints alongside strictly 2 verified academic research manuscripts (/research).
3. **Protected Career & ATS Modules (/resume, /skills, /matcher, /studio):**
   - Presents the OwnerAuthGate login barrier to anonymous visitors alongside direct recruiter CV inquiry alternatives.
   - Unlocks the live A4 resume builder, 4-tier evidence-backed skill matrix, interactive JD gap analyzer, and printable/plaintext exports upon owner authentication.
4. **Admin & Faculty Review CMS Console (/admin, /admin/email-identity):**
   - Provides structured CMS editors with explicit approval states (DRAFT, NEEDS_OWNER_INPUT, UNDER_REVIEW, VERIFIED, APPROVED, PUBLISHED).
   - Displays live email identity health, 7-stage lifecycle completion, DNS MX Priority 10 status, SRS delivery history, and the 45-day lease renewal countdown.

#### 2.1.3 Hardware Interfaces

| Component | Requirement |
| :--- | :--- |
| **Processor** | Dual-core x64 processor or higher (verified on low-resource Intel Core i3 and Cloudflare edge isolates). |
| **RAM** | Minimum 4 GB host memory for local development (verified on ~3.6 GB RAM Windows host); 128 MB edge Worker limit. |
| **Storage** | Minimum 500 MB free local storage for repository, Python virtualenv, SQLite DB, and static builds. |
| **Display** | Responsive across mobile (360px+), tablet (768px+), laptop (1366 x 768), and desktop viewports. |
| **Network** | Active broadband connection for Cloudflare Workers edge routing, D1 queries, and OpenRouter gateway calls. |
| **Device** | Desktop, laptop, tablet, or smartphone with a modern standards-compliant browser. |

#### 2.1.4 Software Interfaces

| Software | Purpose |
| :--- | :--- |
| **Windows 10/11 / Ubuntu Linux** | Local development host (PowerShell 5.1/7) and GitHub Actions CI/CD runner OS (ubuntu-latest). |
| **HTML5, CSS3, Tailwind CSS v3.4** | Responsive WCAG 2.2 AA frontend styling and design token themes. |
| **Next.js 14.2 & React 18.3 (TypeScript)** | Full-stack App Router UI components, SSR/edge route handlers, and type checking. |
| **OpenNext & Wrangler CLI** | Compiles Next.js applications for deployment on Cloudflare Workers with nodejs_compat. |
| **Cloudflare D1 & SQLite 3** | Serverless relational database (albert-linson-db) and local ATSForge storage (atsforge.db). |
| **Python 3.12+ / FastAPI & Uvicorn** | Local-first ATS scoring microservice, exporter engine, and pytest automation. |
| **ReportLab & python-docx** | Selectable vector PDF generation and zero-table native DOCX document exports. |
| **OpenRouter AI Gateway** | Multi-model LLM orchestration prioritizing free-tier endpoints (openrouter/free, Gemini 2.0 Flash Free). |
| **Git & GitHub Actions** | Version control, automated test gates, schema integrity checks, and Cloudflare continuous deployment. |

#### 2.1.5 Communications Interfaces

- All public and administrative client-server traffic in production executes over HTTPS (TLS) via Cloudflare's Anycast edge network.
- RESTful JSON APIs mediate communication between React UI components, Next.js edge route handlers, and the FastAPI microservice.
- Authenticated sessions rely exclusively on HttpOnly, Secure (in production), SameSite=Strict session cookies (albert_admin_session_v4).
- Inbound professional emails to hello@albert.does.software route via SMTP MX (mail.does.software, Priority 10) with Sender Rewriting Scheme (SRS) to a confidential Gmail destination read solely from environment variables.
- Outbound email communication adheres to mailto: URI generation and owner-approved Gmail draft staging to prevent unauthorized external sends.

#### 2.1.6 Memory Constraints

- The Cloudflare Worker bundle and edge isolates must execute within serverless memory bounds by delegating heavy document exports (ReportLab/python-docx) to the Python backend or native browser vector print.
- Local development and automated test execution are engineered to run comfortably on constrained ~3.6 GB RAM hardware without running heavy local LLM weights or Docker containers.
- Project visual thumbnails utilize lightweight inline 16:9 SVG architecture blueprints to eliminate unnecessary network payloads and prevent Cumulative Layout Shift (CLS).
- D1 SQLite queries utilize indexed lookups (status, score, timestamp, section) and paginated limits (e.g., LIMIT 10/20 on telemetry logs) to cap memory consumption.

#### 2.1.7 Operations

1. Owner authentication, PBKDF2-SHA256 / timing-safe verification, session cookie issuance, and secure logout.
2. Public portfolio rendering with ~50-word role summaries, tools vs. skills distinction, and accessible Read More expansions.
3. Academic credential presentation verifying degree status (MCA pursuing, BCA graduated, Class XII) and grading scales.
4. Strict privacy gating of /resume, /skills, /matcher, /studio, /admin, and /freestack from anonymous users and crawlers.
5. 20-rule deterministic ATS resume scoring with one-click automated fixes and zero-hallucination FactualityGuard sanitization.
6. Multi-pillar Job Description matching against Albert Linson's verified evidence taxonomy.
7. ATS-compliant resume exporting in selectable vector PDF, native DOCX, plaintext, and JSON Resume formats.
8. Real-time AI Digital Twin conversational guidance with zero-hallucination prompt boundaries and contact links.
9. Faculty Review CMS content editing, anti-fabrication KPI/CGPA entry, 2-paper invariant checking, and D1 revision logging.
10. Email identity monitoring across 7 verification stages, MX resolution checks, redacted SRS delivery tests, and 45-day renewal Cron alerts.

#### 2.1.8 Site Adaptation Requirements

- Accessible across Chromium, Firefox, Safari, and Edge desktop/mobile browsers with semantic landmarks and keyboard navigation.
- Graceful dual-environment persistence: operates against Cloudflare D1 bindings in edge production and falls back cleanly to in-memory stores during local serverless development.
- Environment configuration parity through .env.local (local) and encrypted Cloudflare Worker Secrets (ADMIN_SECRET_KEY, OPENROUTER_API_KEY, PERSONAL_FORWARD_EMAIL).
- Automated scheduled execution via Cloudflare Cron Triggers (0 9 * * *) without relying on an always-on local daemon in production.
- Support for configurable workflow statuses (DRAFT, NEEDS_OWNER_INPUT, UNDER_REVIEW, VERIFIED, APPROVED, PUBLISHED) to prevent unverified drafts from appearing publicly.

### 2.2 Product Functions

| Module | Description |
| :--- | :--- |
| **Owner Authentication & RBAC** | Validates owner master password via PBKDF2-SHA256 / constant-time XOR digest; issues albert_admin_session_v4 cookies. |
| **Privacy & Crawler Isolation** | Enforces OwnerAuthGate UI barriers, API HTTP 401 rejection, robots.txt disallows, and noindex/nofollow headers. |
| **Public Portfolio & Readability** | Renders experience ~50-word summaries, tools vs. skills badges, Read More accordions, education, and 2 research papers. |
| **Anti-Fabrication KPI & CGPA Guard** | Requires verified baselines and official transcripts; marks unverified numbers as NEEDS_OWNER_INPUT and suppresses public display. |
| **20-Rule ATS Scoring Engine** | Evaluates contact details, section headers, single-column layout, action verbs, metrics, and glyph safety on a 0–100 scale. |
| **Job Description Matcher** | Scores requisition fit across Engineering, Recruitment, Education, and Leadership pillars while flagging missing keywords. |
| **Multi-Format Vector Exporter** | Produces ATS-parseable vector PDF, zero-table DOCX, plaintext TXT, and JSON Resume exports. |
| **Project Blueprints & CMS** | Displays 16:9 SVG architecture diagrams via ProjectThumbnail and supports CMS asset uploads and revision history. |
| **AI Digital Twin Gateway** | Routes recruiter Q&A through OpenRouter free-tier models with a deterministic fallback grounded in masterProfile. |
| **Email Identity & Renewal Monitor** | Tracks hello@albert.does.software health, MX Priority 10 DNS, SRS delivery verification, and 45-day renewal alerts. |
| **FreeStack Admin Directory** | Provides owner-only search, filtering, and side-by-side comparison across 1,369 free developer services. |

---

## 3. Specific Requirements

### 3.1 External Interface Requirements

#### 3.1.1 User Interfaces

| Interface | Requirements |
| :--- | :--- |
| **Homepage & AI Twin** | Presents executive overview, verified metrics, signature branding, and interactive Digital Twin chatbot. |
| **Experience Page** | Displays compact role cards with ~50-word summaries, Tools vs. Skills separation, and expandable Read More role audits. |
| **Education Page** | Structured cards showing MCA (In Progress), BCA (Graduated), Class XII (Completed), coursework, and grading scales. |
| **Projects & Research** | Displays 8 software projects with 16:9 SVG blueprints, technical deep-dive accordions, and 2 research papers with IEEE/BibTeX citations. |
| **Owner Auth Gate** | Intercepts unauthenticated access to /resume, /skills, and /matcher with passcode entry and recruiter CV request buttons. |
| **Resume, Skills & Matcher** | Unlocked owner workspace exposing A4 printable resume, 4-tier skill evidence matrix, and multi-pillar JD gap analyzer. |
| **Admin & CMS Hub** | Tabbed owner console for CMS editing (Experience, KPIs, Education, Projects), Career Pipeline, Outreach Approval, and FreeStack. |
| **Email Identity Console** | Protected dashboard at /admin/email-identity showing 7 lifecycle stages, MX records, masked Gmail destination, and renewal countdown. |

#### 3.1.2 Hardware Interfaces

- No specialized external hardware is mandatory for end users, recruiters, or the system owner.
- Standard desktop, laptop, tablet, and smartphone displays with keyboard/mouse or touch input are supported.
- Local development and Python testing operate within low-resource CPU/RAM environments (~3.6 GB RAM host profile).

#### 3.1.3 Software Interfaces

- Next.js 14 App Router and React 18 frontend interfaces compiled via OpenNext for Cloudflare Workers.
- Cloudflare D1 SQLite relational database accessed via prepared parameterized queries with in-memory fallback.
- FastAPI Python backend microservice and SQLAlchemy ORM for local ATS scoring, PDF/DOCX export, and pipeline persistence.
- OpenRouter external REST API for free-tier LLM synthesis and query routing.
- does.software / DNS over HTTPS verification and Google Gmail API OAuth draft staging integration.

#### 3.1.4 Communication Interfaces

- HTTPS/TLS encrypted web communication for all browser, Cloudflare Worker, and external API traffic.
- REST JSON request/response payloads across /api/auth, /api/profile, /api/profile/cms, /api/ats/*, /api/chat, /api/freestack, /api/admin/email-identity, and /api/cron/email-renewal.
- Prepared SQL parameter binding against Cloudflare D1 to prevent SQL injection.
- SMTP MX and SRS forwarding protocols managed authoritatively by mail.does.software.

### 3.2 Specific Requirements

#### 3.2.1 Functional Requirements

**FR-01: Owner Authentication & Fail-Closed Session Management**

- The system shall authenticate the owner via POST /api/auth using PBKDF2-SHA256 verification or constant-time XOR digest comparison against ADMIN_SECRET_KEY.
- The system shall return HTTP 403 if ADMIN_SECRET_KEY is unconfigured, HTTP 400 for empty input, and HTTP 401 for mismatched credentials.
- Upon valid verification, the system shall derive a SHA-256 salted token (v4) and set an HttpOnly, SameSite=Strict cookie with a 12-hour lifetime.
- The system shall expose DELETE /api/auth or logout controls to clear the active session cookie.

**FR-02: Private Route Protection & Search Engine Shielding**

- Unauthenticated requests to /resume, /skills, and /matcher shall render OwnerAuthGate and withhold private resume, skill matrix, and matcher interfaces.
- Protected API endpoints (/api/ats/match, /api/ats/score, /api/profile/cms, /api/freestack, /api/admin/email-identity) shall invoke verifyAdminRequest(req) server-side and return HTTP 401 Unauthorized to anonymous callers.
- GET /api/profile shall return a sanitized public payload to anonymous requests and the full masterProfile (with Cache-Control: private, no-store) strictly to authenticated sessions.
- The system shall exclude private routes in sitemap.xml, disallow /resume, /skills, /matcher, /admin, /studio, and /api/ in robots.txt, and emit noindex/nofollow metadata on protected layouts.

**FR-03: Public Portfolio Readability & Progressive Disclosure**

- Each work experience entry shall present a concise ~50-word executive summary alongside role metadata, 3–5 bullet highlights, and an accessible Read More accordion (aria-expanded, aria-controls).
- Each employer record shall distinguish concrete software tools (tools_and_platforms) from professional competencies (skills_applied).
- Research publications shall remain strictly bounded to 2 verified papers (AEGIS-Test and Breast Cancer Ultrasound); CMS API mutations attempting to violate this count shall be rejected with HTTP 422.

**FR-04: Anti-Fabrication KPI & Academic CGPA Governance**

- Quantitative performance KPIs shall record baseline value, final value, measurement period, calculation formula, evidence source, and owner approval flag.
- Academic education records for MCA (Currently Pursuing, 2024–2026), BCA (Graduated 2025), and Class XII (CBSE, 2022) shall explicitly display verified degree status and institutional grading scales.
- Any KPI or CGPA lacking verified supporting evidence shall carry status NEEDS_OWNER_INPUT and is_published=false, suppressing unverified numbers from public views.

> Formulas:
> Percentage Change = ((Final Value - Baseline Value) / Baseline Value) x 100
> Submittal-to-Interview Conversion (%) = (Client Interviews Scheduled / Total Qualified Submissions) x 100
> Operational System Uptime (%) = ((Total Operational Hours - Outage Hours) / Total Operational Hours) x 100

**FR-05: 20-Rule Deterministic ATS Scoring & Factuality Guard**

- The ATS engine shall evaluate resumes deterministically across Contact (15 pts max), Formatting/Headers, Action Verbs, Quantified Metrics, Glyph Safety, and Keyword Stuffing.
- Each rule violation shall return severity (critical, warning, good), human-readable explanation, remediation guidance, and one-click fix flags where supported.
- FactualityGuard shall extract numerical/percentage/currency tokens from proposed rewrites and automatically convert unverified additions into explicit owner placeholders.

> Formula:
> ATS Compatibility Score = max(0, min(100, 100 - Sum(Rule Penalty Deltas)))

**FR-06: Multi-Pillar Job Description Matching**

- The JD Matcher (/api/ats/match and lib/jobMatcher.ts) shall classify job requirements into Engineering, Recruitment, Education, Leadership, and Tools pillars.
- The engine shall differentiate required vs. preferred skills, compute weighted pillar and overall match percentages, identify matching portfolio projects, and flag keyword stuffing risks.

**FR-07: Multi-Format Resume Exporting**

- The Python exporter service shall generate selectable vector PDFs via ReportLab with single-column reading order.
- The exporter shall produce native editable DOCX documents without complex nested tables for optimal ATS parser compatibility, alongside clean plaintext TXT and JSON Resume exports.

**FR-08: Project 16:9 Visual Blueprints & Faculty Review CMS**

- Project cards across /projects shall display a responsive 16:9 visual preview via ProjectThumbnail, rendering uploaded genuine screenshots when present or tailored SVG architecture blueprints otherwise.
- Expanding a project card shall reveal architecture, individual contribution, technologies, verified highlights, and repository/status links.
- The Admin CMS (/admin?tab=cms) shall support editing Experience, KPIs, Education, and Project visuals under tracked lifecycle states (DRAFT, NEEDS_OWNER_INPUT, UNDER_REVIEW, VERIFIED, APPROVED, PUBLISHED) with D1 revision logs.

**FR-09: AI Digital Twin & OpenRouter Cascade Gateway**

- POST /api/chat shall sanitize recruiter queries, enforce prompt-injection boundaries, and retrieve grounded portfolio knowledge from masterProfile.
- The AI gateway shall route inference across free-tier OpenRouter models (openrouter/free -> google/gemini-2.0-flash-exp:free) and fall back seamlessly to the deterministic matcher when offline or unauthenticated.
- All AI contact guidance shall provide hello@albert.does.software, phone/WhatsApp (+91 9910705796), LinkedIn, and GitHub without exposing private Gmail credentials.

**FR-10: Professional Email Identity & 45-Day Renewal Lifecycle**

- The platform shall track albert.does.software across 7 sequential verification stages from SUBDOMAIN_CLAIMED through FULLY_OPERATIONAL.
- The monitoring API (/api/admin/email-identity) and Cron job (/api/cron/email-renewal scheduled daily at 09:00 UTC) shall verify MX routing (mail.does.software Priority 10), track 45-day lease expiry, trigger non-duplicating 7-day and 1-day renewal warnings, and monitor the 3-day grace period.
- Outbound communications via EmailServiceAdapter shall remain strictly isolated from inbound forwarding by permitting only mailto: links and owner-approved Gmail draft staging.

#### 3.2.2 Sequence Diagrams

##### 1. Owner Authentication and Protected Career Module Sequence Diagram

```mermaid
sequenceDiagram
    actor Owner
    participant UI as Application UI
    participant API as Next.js Edge API
    participant Auth as Crypto & Session Store
    Owner->>UI: Access Protected Route (/resume, /matcher)
    UI-->>Owner: Render OwnerAuthGate Prompt
    Owner->>UI: Enter Owner Master Password
    UI->>API: POST /api/auth (passcode)
    API->>Auth: Verify PBKDF2-SHA256 Digest
    Auth-->>API: Password Validated
    API->>API: Derive Session Token (v4)
    API-->>UI: Set HttpOnly; Secure Cookie
    Owner->>UI: Submit JD Match Request
    UI->>API: POST /api/ats/match (with Cookie)
    API->>Auth: Validate verifyAdminRequest(req)
    Auth-->>API: Session Verified (200 OK)
    API-->>UI: Return Evidence-Grounded Match Report
    UI-->>Owner: Display Unlocked Career Workspace
```

##### 2. AI Digital Twin Query and Profile Synchronization Sequence Diagram

```mermaid
sequenceDiagram
    actor Visitor
    participant UI as Application UI
    participant API as Next.js Edge API
    participant AI as AI Gateway
    participant DB as Profile & D1 DB
    Visitor->>UI: Enter Digital Twin Query
    UI->>API: POST /api/chat (Query)
    API->>DB: Load Sanitized Public Profile Data
    DB-->>API: Return Verified Context & Email Identity
    API->>AI: Send Query & Context
    AI->>AI: Run Deterministic / OpenRouter
    AI->>AI: Apply Anti-Hallucination Guard
    AI-->>API: Return Grounded Response
    API->>DB: Record Privacy-Safe Route Analytics
    DB-->>API: Confirmation
    API-->>UI: Deliver JSON Chat Response
    UI-->>Visitor: Show Reply & Contact Links
```

##### 3. Email Identity Health Check & 45-Day Lease Renewal Sequence Diagram

```mermaid
sequenceDiagram
    actor Cron as Owner / Cron
    participant Console as Admin Console
    participant API as Email Monitor API
    participant DB as Cloudflare D1 DB
    Cron->>Console: Open Email Identity Console (or Cron)
    Console->>API: GET /api/admin/email-identity
    API->>DB: Query email_provider_status & lease expiry
    DB-->>API: Return MX Status & Lease Records
    API->>API: Check 45d Lease & 7d / 1d Alerts
    API-->>Console: Return Masked Destination & 7-Stage Status
    Console-->>Cron: Display Health Dashboard & Alert
    Cron->>Console: Trigger Delivery Verification Test
    Console->>API: POST /api/admin/email-identity
    API->>DB: Save Redacted Delivery & Audit Event
    DB-->>API: Confirmation
    API-->>Console: Display Updated Verification History
```

#### 3.2.3 Classes for Classification of Specific Requirements

1. **Authentication & Security Guard Class**
   Responsibilities:
   - Master passcode verification via PBKDF2-SHA256 and timing-safe digest comparison.
   - SHA-256 session token generation (albert_admin_session_v4) and fail-closed HTTP 401/403 gating.
   - Sensitive email masking and secret isolation (server-side environment variables only).

2. **Profile & Faculty Review CMS Class**
   Responsibilities:
   - Centralized verified profile synchronization (packages/shared/profile_data.json and apps/web/src/data/profile_data.json).
   - Public/private projection filtering in /api/profile.
   - CMS revision auditing (profile_records and profile_revisions) and 2-paper research guardrail enforcement.

3. **ATSForge Scoring, Matching & Export Class**
   Responsibilities:
   - 20-rule deterministic ATS compatibility analysis and one-click fix remediation.
   - Multi-pillar Job Description matching against verified skill evidence.
   - FactualityGuard hallucination sanitization and vector PDF / DOCX / TXT / JSON export.

4. **AI Digital Twin & FreeStack Intelligence Class**
   Responsibilities:
   - OpenRouter free-tier model cascade with offline deterministic knowledge-base fallback.
   - Prompt boundary protection and recruiter contact routing.
   - Private FreeStack indexing, keyword search, and side-by-side comparison across 1,369 services.

5. **Email Identity & Renewal Monitoring Class**
   Responsibilities:
   - 7-stage inbound forwarding health verification (hello@albert.does.software via mail.does.software).
   - Redacted SRS delivery test execution and D1 audit trail logging.
   - Idempotent 45-day lease countdown, 7-day/1-day reminder flags, and 3-day grace period tracking.

### 3.3 Performance Requirements

1. Public portfolio routes served via Cloudflare Anycast edge CDN shall target initial page load response times under 1.5 seconds under normal network conditions.
2. Deterministic TypeScript ATS scoring (/api/ats/score) and JD matching (/api/ats/match) shall complete evaluation in under 500 milliseconds without blocking on external LLMs.
3. Public profile API responses (GET /api/profile) for anonymous visitors shall leverage edge caching (s-maxage=300, stale-while-revalidate=600), whereas authenticated owner responses strictly enforce private no-store directives.
4. AI Digital Twin deterministic queries shall return immediately, while external OpenRouter cascaded completions shall resolve within 10 seconds subject to upstream provider latency.
5. Indexed Cloudflare D1 queries (job_pipeline, applications, profile_records, email_delivery_tests, recruiter_analytics) shall enforce bounded result limits to maintain low latency.
6. Automated Python regression tests (Pytest suite covering 36 platform tests) shall complete within 10 seconds on standard local hardware.
7. 16:9 SVG architecture blueprints shall render cleanly without external image blocking or layout shifts.
8. FreeStack client-side search across all 1,369 developer services shall filter interactively with sub-100ms UI responsiveness.

### 3.4 Design Constraints

- The production web tier must maintain full runtime compatibility with Cloudflare Workers (nodejs_compat) and OpenNext bundling constraints.
- Infrastructure hosting, relational D1 persistence, email subdomain forwarding, and AI inference must remain within $0/month free-tier quotas.
- Strict Anti-Fabrication Policy: no fabricated KPIs, revenue percentages, unverified CGPAs, or additional unverified research papers may be published.
- Inbound-only Email Architecture: because albert.does.software delegates apex DNS to does.software, outbound communication must default to mailto: routing and owner-approved Gmail drafts rather than unverified direct SMTP.
- ATS Document Geometry: exported PDF and DOCX resumes must maintain clean single-column layouts free of parsing-hostile decorative tables.
- Local-First Secret Discipline: credentials and tokens (ADMIN_SECRET_KEY, OPENROUTER_API_KEY, PERSONAL_FORWARD_EMAIL) shall never be committed to source control or prefixed with NEXT_PUBLIC_.

### 3.5 Software System Attributes

#### 3.5.1 Reliability

- Deterministic calculations across ATSEngine and JobMatcher shall yield reproducible results for identical inputs.
- Cloudflare D1 database clients (lib/d1.ts) shall provide automatic schema bootstrapping and graceful in-memory fallback if D1 bindings are absent locally.
- OpenRouter AI failures or rate limits shall automatically fall back across free models and down to deterministic offline synthesis without application crashes.
- Idempotent Cron monitoring (/api/cron/email-renewal) shall prevent duplicate 7-day or 1-day renewal alerts across repeated executions.
- CMS mutations shall validate input schemas and enforce the 2-research-paper invariant gracefully via structured HTTP 400/422 responses.

#### 3.5.2 Availability

- The production platform shall remain globally accessible via Cloudflare's 275+ Anycast edge points of presence whenever Cloudflare Workers services are operational.
- Dual execution pathways (edge Next.js TypeScript engines + local Python FastAPI backend) ensure offline career tooling remains usable during internet outages.
- GitHub Actions CI/CD retries Wrangler deployment up to 4 times with incremental backoff to recover automatically from transient Cloudflare API errors.
- GitHub branch history and SQL migration scripts provide repeatable disaster recovery and state restoration.

#### 3.5.3 Security

- All private workspaces and APIs shall verify owner identity server-side via verifyAdminRequest(req) checking HttpOnly, Secure, SameSite=Strict cookies.
- Owner passcode verification shall execute PBKDF2-SHA256 derivation or constant-time SHA-256 XOR comparison.
- Personal forwarding email destinations (PERSONAL_FORWARD_EMAIL) shall always be masked in API telemetry and admin logs, never exposed in public HTML or JSON responses.
- Cron endpoints shall support optional Bearer CRON_SECRET authorization headers in production.
- AI Digital Twin system instructions and sanitization rules shall reject prompt injection attempts requesting internal secrets, routes, or unverified claims.
- Recruiter analytics shall omit raw personal IP addresses, storing only aggregate route paths, interaction types, and device categories.

---

## 4. Supporting Information

### 4.1 Table of Contents and Index

| Section | Title |
| :--- | :--- |
| **1** | Introduction |
| **1.1** | Purpose |
| **1.2** | Scope |
| **1.3** | Definitions, Acronyms & Abbreviations |
| **1.4** | References |
| **1.5** | Overview |
| **2** | Overall Description |
| **2.1** | Product Perspective |
| **2.1.1** | System Interfaces |
| **2.1.2** | User Interfaces |
| **2.1.3** | Hardware Interfaces |
| **2.1.4** | Software Interfaces |
| **2.1.5** | Communications Interfaces |
| **2.1.6** | Memory Constraints |
| **2.1.7** | Operations |
| **2.1.8** | Site Adaptation Requirements |
| **2.2** | Product Functions |
| **3** | Specific Requirements |
| **3.1** | External Interface Requirements |
| **3.1.1** | User Interfaces |
| **3.1.2** | Hardware Interfaces |
| **3.1.3** | Software Interfaces |
| **3.1.4** | Communication Interfaces |
| **3.2** | Specific Requirements |
| **3.2.1** | Functional Requirements (FR-01 – FR-10) |
| **3.2.2** | Sequence Diagrams |
| **3.2.3** | Classes for Classification of Specific Requirements |
| **3.3** | Performance Requirements |
| **3.4** | Design Constraints |
| **3.5** | Software System Attributes (Reliability, Availability, Security) |
| **4** | Supporting Information |
| **4.1** | Table of Contents and Index |
| **4.2** | Appendixes (Technology Stack, Sample Inputs, Outputs, Conclusion) |

### 4.2 Appendixes

#### Appendix A: Implemented Technology Stack

| Component | Implemented Technology |
| :--- | :--- |
| **Frontend** | Next.js 14.2.15, React 18.3.1, TypeScript 5.6.3, Tailwind CSS 3.4, Lucide Icons |
| **Edge Runtime & Hosting** | Cloudflare Workers (OpenNext @opennextjs/cloudflare, Wrangler, Cron Triggers) |
| **Backend Microservice** | Python 3.12+, FastAPI, Uvicorn, Pydantic v2, SQLAlchemy, Alembic |
| **Database** | Cloudflare D1 Relational SQLite (Production) & Local SQLite (atsforge.db) |
| **Document Exporters** | ReportLab (Vector PDF), python-docx (Native DOCX), pypdf |
| **AI / LLM Gateway** | OpenRouter Free Cascade (openrouter/free, Gemini 2.0 Flash Free) + Heuristic Engine |
| **Email Identity Daemon** | AlbertEmailSetup Python Monitor (127.0.0.1:3050), does.software, SRS, DNS MX |
| **Automated Testing** | Pytest (36 platform integration/unit tests + 16 email tests), TypeScript tsc --noEmit |
| **CI/CD & Dev Tooling** | GitHub Actions, Visual Studio Code, PowerShell, Node.js 22 |

*Note: Dual Next.js (TypeScript) and FastAPI (Python) engines operate in parity while remaining strictly within zero-cost free-tier developer quotas.*

#### Appendix B: Sample User Input

| Input Field | Description |
| :--- | :--- |
| **Owner Master Passcode** | Secret credential submitted to OwnerAuthGate (/api/auth) to unlock private workspaces. |
| **Job Description (JD) Text** | Raw target job requisition pasted into the JD Matcher for multi-pillar skill extraction. |
| **Raw Resume Content** | Resume text or JSON submitted to ATSEngine (/api/ats/score) or DOCX/PDF exporters. |
| **CMS Role Summary (~50 Words)** | Concise executive role summary entered in /admin?tab=cms for verified work entries. |
| **Tools & Skills Arrays** | Segregated lists mapping concrete software platforms vs. competencies per organization. |
| **Verified KPI Baseline & Final** | Audited before/after values with calculation formula and evidence source for KPI publishing. |
| **Academic CGPA & Scale** | Verified mark sheet score and grading scale entered under Education CMS (NEEDS_OWNER_INPUT until provided). |
| **Project Screenshot Image** | Verified project screenshot or cover visual staged/linked in Project Visuals CMS. |
| **Recruiter Chat Query** | Natural-language question submitted to the AI Digital Twin (/api/chat). |
| **Email Health / Delivery Trigger** | Admin command (refresh_status, verify_dns, run_delivery_test) for hello@albert.does.software. |

#### Appendix C: Sample System Output

- Privacy-hardened public portfolio pages (/, /about, /experience, /education, /projects, /research, /leadership).
- Access-controlled owner challenges (OwnerAuthGate UI and HTTP 401 JSON responses) for anonymous requests to protected assets.
- Detailed ATS Compatibility Report containing 0–100 score, category breakdown, severity findings, and one-click fixes.
- Multi-pillar JD Match Report summarizing overall percentage fit, required/preferred hits, gaps, and matching projects.
- ATS-parseable resume exports in selectable vector PDF, zero-table DOCX, clean plaintext TXT, and JSON Resume formats.
- High-contrast 16:9 SVG architecture blueprints and expandable technical deep dives across 8 software systems.
- Grounded AI Digital Twin responses providing verified credentials and direct contact channels (hello@albert.does.software).
- Email Identity Health Telemetry showing 7 verification stages, masked Gmail forwarding, MX Priority 10 status, and 45-day renewal countdown.

#### Appendix D: Conclusion

The Albert Linson Personal Intelligence Platform unifies personal brand presentation, evidence-based career management, privacy-conscious security controls, AI-assisted recruitment intelligence, and autonomous professional email monitoring inside a cohesive edge-native architecture.

By combining Cloudflare Workers and D1 persistence with deterministic ATS scoring engines, strict Anti-Fabrication guardrails, owner-gated career workflows, and CI/CD quality verification, the platform delivers transparent value to recruiters while safeguarding sensitive academic and career records until verified by the owner.

Its modular full-stack design—spanning Next.js App Router, FastAPI microservices, and automated monitoring crons—provides a maintainable, zero-cost foundation capable of supporting future enhancements including custom apex outbound email transport, Cloudflare R2 document storage, and automated browser regression testing.

**End of Software Requirements Specification Document.**
