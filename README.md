<p align="center">
  <a href="https://ahmedol0.github.io">
    <picture>
      <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/profile-banner-mobile-dark.png">
      <source media="(max-width: 600px)" srcset="assets/profile-banner-mobile.png">
      <source media="(prefers-color-scheme: dark)" srcset="assets/profile-banner-dark.png">
      <img src="assets/profile-banner.png" alt="Ahmed Ouarrali, Java 21 / Spring Boot full-stack engineer. Open for a PFE internship, February-June 2027." width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://ahmedol0.github.io"><strong>Portfolio</strong></a> ·
  <a href="https://ahmedol0.github.io/assets/CV_Ahmed_Ouarrali_EN.pdf">CV (EN)</a> ·
  <a href="https://ahmedol0.github.io/work/procureflow/">ProcureFlow</a> ·
  <a href="https://www.linkedin.com/in/ahmed-ouarrali">LinkedIn</a> ·
  <a href="mailto:ahmedouarrali12@gmail.com">Email</a>
</p>

---

Java 21 / Spring Boot engineer. I build backends and the Angular or React interfaces that use them, with typed contracts, tests that gate the build, and deployments that can be rolled back.

Final-year software engineering student at **ENSIASD, Ibn Zohr University** (graduating 2027). Looking for a **final-year engineering internship (PFE), February-June 2027**, in backend or full-stack, in Morocco or Europe, on-site or remote. Test automation is part of how I ship, not a separate track.

## Selected work

### ProcureFlow

**Solo full-stack · 52 days · 340+ commits · [v0.1.0](https://github.com/AhmedOL0/ProcureFlow/releases/tag/v0.1.0) tagged 29 November 2026 · unsigned RC**

Multi-tenant B2B procurement platform: suppliers, requests, approvals, budgets, orders and invoices, with an AI copilot that cites workspace data.

- **What I owned:** tenant isolation, stepped approval workflow with bounded delegation, atomic budget reservation, JWT refresh-token rotation.
- **Engineering evidence at v0.1.0:** cross-tenant access returns 404, never 403; 236 integration + 87 unit/ArchUnit tests; JaCoCo line and branch floors enforced in CI; Angular types generated from the API contract.
- **Current main:** post-tag hardening and Java 25 LTS / Spring Boot 4.1 modernization; the suite now reports 247 integration + 90 unit/ArchUnit tests. No newer tag or release candidate exists.

`Spring Boot` `Angular` `PostgreSQL/MongoDB` `JWT rotation` `Docker`

[Case study + 59-second demo →](https://ahmedol0.github.io/work/procureflow/) · [Repository →](https://github.com/AhmedOL0/ProcureFlow) · [Architecture →](https://github.com/AhmedOL0/ProcureFlow/blob/main/docs/architecture/overview.md) · [Tenant isolation →](https://github.com/AhmedOL0/ProcureFlow/blob/main/docs/architecture/multi-tenancy.md) · [Tests →](https://github.com/AhmedOL0/ProcureFlow/tree/main/backend/src/test/java/com/procureflow) · [CI →](https://github.com/AhmedOL0/ProcureFlow/actions)

### OdemLab

**Zorium internship · team of four · 2026**

Skincare commerce platform: backend business modules, web storefront and back-office. Mobile app and AI diagnosis by teammates.

- **What I owned:** server-side pricing, order state machine, idempotency; storefront, product page and admin screens; Flyway migrations and admin notifications.
- **Engineering evidence:** the OpenAPI artifact is generated and diffed in CI; the web app still imports hand-written runtime types, a documented gap. Flyway migrations replay from an empty database with duplicate-version protection.

`Spring Boot` `Next.js/React` `PostgreSQL/Redis` `OpenAPI` `Flyway` `GCP`

[Case study →](https://ahmedol0.github.io/work/odemlab/)

### Smart Campus

**Team of four · 2026**

Flutter campus app with QR room sheets, an AR view, timetable, bookings, moderated announcements and incident reports across three roles.

`Flutter` `Firebase/Firestore` `ARCore/ARKit`

[Case study →](https://ahmedol0.github.io/work/smart-campus/)

All seven case studies are on the [portfolio work section](https://ahmedol0.github.io/#work).

## Experience

**Zorium · Full-Stack Developer Intern** · Jun-Sep 2026 · Agadir

OdemLab skincare commerce platform, team of four. Backend order flow, storefront and back-office, Flyway migrations and admin notifications.

**MOUSSA SOFT · Full-Stack Developer Intern** · Jul-Sep 2025 · Remote

MediCare clinic management: specialty search, online booking, schedules and patient records across patient, doctor and admin roles. Slot checks prevent double bookings at write time.

**MOUSSA SOFT · Embedded Developer Intern** · Mar-Jun 2024 · Agadir

Cane counting system with ESP8266, laser sensor, OLED display and a PHP/MySQL Wi-Fi dashboard.

**Univers Architecture Maroc · QA Automation Intern** · Jun-Aug 2023

Replaced manual tests with Selenium suites replayed on every release, with one change point per UI change.

## Proof

- **Public code:** ProcureFlow is a public repository with architecture decisions, tenant-isolation documentation, contract CI and integration tests.
- **Private projects:** OdemLab and Smart Campus do not have public repositories; their case studies document my role, architecture and quality evidence.
- **Portfolio quality gates:** 608 Playwright checks across Chromium, Firefox, WebKit and mobile Chrome; 0 serious/critical axe violations; live Lighthouse on 13 December 2026: 95 mobile / 100 desktop performance, with accessibility and SEO at 100 in both; crawlable no-JS fallback.

## How I build

- **Contracts first:** OpenAPI-generated Angular types on ProcureFlow, server-side pricing and totals, explicit error states.
- **Tests gate the build:** JUnit 5, Testcontainers, ArchUnit and Playwright in CI.
- **Deploy with a rollback path:** Docker builds, Cloud Run revisions and health checks; rollback stays possible.
- **Accessible by default:** semantic HTML, visible focus, reduced motion, 44px targets and layouts from 320px to desktop.
- **Evidence over claims:** each case study separates my contribution from teammates' work and states what was verified.

## Toolbox

- **Backend:** Java 21 · Spring Boot · Spring Security · PostgreSQL · MongoDB · Redis · Flyway · OpenAPI
- **Frontend and mobile:** Angular · React · Next.js · TypeScript · Flutter · Firebase
- **Delivery and quality:** Docker · Google Cloud Run · GitHub Actions · Playwright · JUnit 5 · Testcontainers · ArchUnit

## Education

- **ENSIASD, Ibn Zohr University** · Engineering cycle, Software Engineering · 2024-2027
- **EST Oujda** · DUT, Embedded Computer Engineering · 2022-2024 · with honors

## CV

- [Full-stack CV — English](https://ahmedol0.github.io/assets/CV_Ahmed_Ouarrali_EN.pdf) · [CV full-stack — français](https://ahmedol0.github.io/assets/CV_Ahmed_Ouarrali_FR.pdf)
- [QA-focused CV — English](https://ahmedol0.github.io/assets/CV_Ahmed_Ouarrali_QA_EN.pdf) · [CV QA — français](https://ahmedol0.github.io/assets/CV_Ahmed_Ouarrali_QA_FR.pdf)

## Contact

[Portfolio](https://ahmedol0.github.io) · [Email](mailto:ahmedouarrali12@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ahmed-ouarrali) · [GitHub](https://github.com/AhmedOL0)

---

<p align="center"><sub>Java/Spring Boot backend, product-minded. Evidence over claims.</sub></p>
