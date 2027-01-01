<p align="center">
  <a href="https://ahmedol0.github.io">
    <picture>
      <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="profile-banner-mobile-dark.png">
      <source media="(max-width: 600px)" srcset="profile-banner-mobile.png">
      <source media="(prefers-color-scheme: dark)" srcset="profile-banner-dark.png">
      <img src="profile-banner.png" alt="Ahmed Ouarrali, Java / Spring Boot full-stack engineer. Open for a PFE internship, February-June 2027" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://ahmedol0.github.io"><strong>Portfolio</strong></a> ·
  <a href="CV_Ahmed_Ouarrali_EN.pdf">CV (EN)</a> ·
  <a href="CV_Ahmed_Ouarrali_FR.pdf">CV (FR)</a> ·
  <a href="https://github.com/AhmedOL0/ProcureFlow">ProcureFlow</a> ·
  <a href="https://www.linkedin.com/in/ahmed-ouarrali">LinkedIn</a> ·
  <a href="mailto:ahmedouarrali12@gmail.com">Email</a>
</p>

---

I'm Ahmed Ouarrali, a Java / Spring Boot full-stack engineer. Most of my work is backend: tenant isolation, approvals, budgets, permissions and the tests around them. I pair that with Angular or React frontends, and my QA background is why testing starts early in my projects.

I'm in my final year of software engineering at ENSIASD, Ibn Zohr University. Outside code, I train at a martial arts gym and keep small projects on GitHub. My portfolio and CVs are in English and French.

```yaml
now:
  building: ProcureFlow (v0.1.0 unsigned release candidate; production readiness: NO-GO)
  studying: Software Engineering, ENSIASD (2027)
  looking_for: final-year engineering internship (PFE), Feb-Jun 2027
  based_in: Morocco
  open_to: backend or full-stack, Morocco or Europe
  work_mode: on-site or remote
```

## Projects I want to talk about

### ProcureFlow

**Solo build · 52-day initial build · 415 non-Dependabot commits**

ProcureFlow is a multi-tenant procurement platform with suppliers, purchase requests, approvals, budgets, orders, invoices, and an AI copilot designed to answer questions with citations from workspace data. Its provider integration is disabled by default and has not been verified against a live provider.

The part I'm most proud of is tenant isolation. Cross-tenant access returns 404, never 403, so the response does not reveal whether the requested resource exists. Approvals move through defined steps, delegation has limits, budget is reserved inside the approval transaction, and refresh tokens rotate.

v0.1.0 is the release candidate I tagged on 29 November 2026; it is unsigned and there is no newer tag. Since that tag, `main` has moved to Java 25 LTS and Spring Boot 4.2.1, with post-tag hardening through 27 December 2026 that includes the jjwt/CVE-2026-142242 mitigation. The 27 December 2026 full CI verify passed 250 integration tests and 187 unit/ArchUnit tests on the backend, plus 85 Vitest and 121 Playwright runs on the frontend (643 automated tests). I also spent real time on race conditions, with 18 two-thread tests spread across 12 integration classes, because approvals and budgets are where a second request arriving at just the wrong moment can do real damage.

The QA-craft review rates automated quality CLEAN. Production gates remain open: rollback verification, a staging smoke test, live AI-provider verification and fresh performance evidence.

`Java 25` `Spring Boot 4.2.1` `Angular 21` `PostgreSQL` `MongoDB` `Spring Security` `Docker`

[Case study and 59-second demo](https://ahmedol0.github.io/work/procureflow/) · [Repository](https://github.com/AhmedOL0/ProcureFlow)<br>
[Architecture](https://github.com/AhmedOL0/ProcureFlow/blob/main/docs/architecture/overview.md) · [Tenant isolation](https://github.com/AhmedOL0/ProcureFlow/blob/main/docs/architecture/multi-tenancy.md) · [Tests](https://github.com/AhmedOL0/ProcureFlow/tree/main/backend/src/test/java/com/procureflow) · [CI](https://github.com/AhmedOL0/ProcureFlow/actions)

### OdemLab

**Internship · Team of four · Zorium, 2026**

OdemLab is a skincare commerce platform. My work was mostly the order flow: server-side pricing, explicit order states, and idempotency so a duplicate submission doesn't create a second order. I also built parts of the storefront and back office, plus Flyway migrations and admin notifications.

The backend publishes an OpenAPI artifact that CI generates and diffs. The web app now imports TypeScript API types generated from the schemas, 52 DTOs in total (PR #43), and the api-contract CI job fails on drift.

Two documented architecture follow-ups remain: ArchUnit enforces layer boundaries rather than module-level dependencies, and Redis currently serves shared application state rather than a caching layer. Separately, Flyway migrations replay from an empty database, with a test guarding against duplicate migration versions.

`Spring Boot` `Next.js/React` `PostgreSQL/Redis` `OpenAPI` `Flyway` `GCP`

[Case study](https://ahmedol0.github.io/work/odemlab/)

### Smart Campus

**Team of four · My contribution: Flutter mobile app**

A campus app with QR room sheets, an AR view, a timetable, room bookings, moderated announcements, and incident reports, with separate flows for three roles.

`Flutter` `Firebase/Firestore` `ARCore/ARKit`

[Case study](https://ahmedol0.github.io/work/smart-campus/)

The other four projects are on the [portfolio work section](https://ahmedol0.github.io/#work): MediCare, FitTrack, SmartSummarizer and the cane-counting system.

## A few things you can check

- ProcureFlow is public. You can read the [architecture docs](https://github.com/AhmedOL0/ProcureFlow/blob/main/docs/architecture/overview.md), the [tenant-isolation notes](https://github.com/AhmedOL0/ProcureFlow/blob/main/docs/architecture/multi-tenancy.md), and the [CI configuration](https://github.com/AhmedOL0/ProcureFlow/actions).
- OdemLab and Smart Campus are private, so their case studies explain what I did and what I can show.
- The portfolio website itself has 840 Playwright checks across Chromium, Firefox, WebKit, and mobile Chrome. An axe scan finds no serious or critical issues. A live Lighthouse run on 13 December 2026 scored 95 mobile and 100 desktop for performance, with 100 for accessibility and SEO in both. There is also a crawlable no-JS fallback and an A4 print dossier.

## Experience

**Zorium, Full-Stack Developer Intern** (Jun-Sep 2026, Agadir)

I worked on OdemLab with three other developers: order flow, web storefront, Flyway migrations and admin notifications.

**MOUSSA SOFT, Full-Stack Developer Intern** (Jul-Sep 2025, Remote)

I worked on MediCare, a clinic management app. Patients search by specialty and book appointments, doctors manage their schedules, and admins manage patient records. Slot checks at write time stop double bookings.

**MOUSSA SOFT, Embedded Developer Intern** (Mar-Jun 2024, Agadir)

I built a cane counting system with an ESP8266, a laser distance sensor, an OLED display, and a PHP/MySQL dashboard.

**Univers Architecture Maroc, QA Automation Intern** (Jun-Aug 2023)

I replaced manual regression tests with Selenium suites that ran on every release. The Page Object Model centralized selectors and UI interactions, so an interface change had one place to be maintained.

## How I work

- I like APIs that are written down and frontend types that come from them.
- I test the money and permission paths, not only the happy path.
- I try to leave a way back if a deploy goes wrong.
- I care about keyboard and screen-reader behavior because it is easy to get wrong.

## Tools I use

**Core backend:** Java, Spring Boot, Spring Security, SQL, PostgreSQL, REST APIs, OpenAPI

**Frontend and mobile:** Angular, TypeScript, React, Next.js, Flutter

**Data and infrastructure:** MongoDB, Redis, Docker, Google Cloud Run, Flyway, Firebase

**Testing and quality:** JUnit 5, Testcontainers, ArchUnit, Playwright, GitHub Actions

## Education

**ENSIASD, Ibn Zohr University** (2024-2027, expected)

Engineering cycle, Software Engineering.

**EST Oujda** (2022-2024)

DUT, Embedded Computer Engineering, with honors.

## CV and contact

- [Full-stack CV (English)](CV_Ahmed_Ouarrali_EN.pdf)
- [CV full-stack (français)](CV_Ahmed_Ouarrali_FR.pdf)
- [QA-focused CV (English)](CV_Ahmed_Ouarrali_QA_EN.pdf)
- [CV QA (français)](CV_Ahmed_Ouarrali_QA_FR.pdf)

Email is the fastest way to reach me: [ahmedouarrali12@gmail.com](mailto:ahmedouarrali12@gmail.com).
