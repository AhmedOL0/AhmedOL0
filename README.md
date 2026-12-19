<p align="center">
  <a href="https://ahmedol0.github.io">
    <picture>
      <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/profile-banner-mobile-dark.png">
      <source media="(max-width: 600px)" srcset="assets/profile-banner-mobile.png">
      <source media="(prefers-color-scheme: dark)" srcset="assets/profile-banner-dark.png">
      <img src="assets/profile-banner.png" alt="Ahmed Ouarrali, Java / Spring Boot full-stack engineer. Open for a PFE internship, February-June 2027." width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://ahmedol0.github.io"><strong>Portfolio</strong></a> ·
  <a href="https://ahmedol0.github.io/assets/CV_Ahmed_Ouarrali_EN.pdf">CV (EN)</a> ·
  <a href="https://github.com/AhmedOL0/ProcureFlow">ProcureFlow</a> ·
  <a href="https://www.linkedin.com/in/ahmed-ouarrali">LinkedIn</a> ·
  <a href="mailto:ahmedouarrali12@gmail.com">Email</a>
</p>

---

I'm Ahmed Ouarrali, a Java / Spring Boot full-stack engineer. Most of my work is backend: tenant boundaries, approvals, budgets, permissions and the tests around them. I pair that with Angular or React frontends, and my QA background is why testing starts early in my projects.

I'm in my final year of software engineering at ENSIASD, Ibn Zohr University. Outside code, I train at a martial arts gym and keep small projects on GitHub. My portfolio and CVs are in English and French.

```yaml
now:
  building: ProcureFlow (v0.1.0 release candidate)
  studying: Software Engineering, ENSIASD (2027)
  looking_for: PFE internship, Feb-Jun 2027
  based_in: Morocco, UTC+1
  open_to: backend or full-stack, Morocco or Europe
  work_mode: on-site or remote
```

## Projects I want to talk about

### ProcureFlow

**Solo build · 52 days · 382 non-Dependabot commits**

ProcureFlow is a multi-tenant procurement platform with suppliers, purchase requests, approvals, budgets, orders, invoices, and an AI copilot that answers with citations from the workspace.

The part I'm most proud of is tenant isolation. A cross-tenant request gets a 404, not a 403 that confirms the record exists. Approvals move through defined steps, delegation has limits, budget is reserved inside the approval transaction, and refresh tokens rotate.

v0.1.0 is a tagged, unsigned release candidate from 29 November 2026. At that tag the backend had 236 integration tests and 87 unit/ArchUnit tests, with JaCoCo line and branch minimums enforced in CI. Main at [368add3](https://github.com/AhmedOL0/ProcureFlow/commit/368add3) now runs on Java 25 LTS and Spring Boot 4.1.3 and reports 248 integration tests and 150 unit/ArchUnit tests after a local rerun on 19 December 2026; the 17 December full verify at [70d5e50](https://github.com/AhmedOL0/ProcureFlow/commit/70d5e50) reported 247 integration and 123 unit tests. The suite includes 18 two-thread race tests across 12 integration-test classes.

The QA-craft pass rates the automated quality checks CLEAN and recommends NO-GO for production. Rollback, staging smoke, live provider proof and fresh performance evidence are still unverified. There is no newer tag or release candidate.

`Spring Boot` `Angular` `PostgreSQL/MongoDB` `JWT rotation` `Docker`

[Case study and 59-second demo](https://ahmedol0.github.io/work/procureflow/) · [Repository](https://github.com/AhmedOL0/ProcureFlow)<br>
[Architecture](https://github.com/AhmedOL0/ProcureFlow/blob/main/docs/architecture/overview.md) · [Tenant isolation](https://github.com/AhmedOL0/ProcureFlow/blob/main/docs/architecture/multi-tenancy.md) · [Tests](https://github.com/AhmedOL0/ProcureFlow/tree/main/backend/src/test/java/com/procureflow) · [CI](https://github.com/AhmedOL0/ProcureFlow/actions)

### OdemLab

**Internship · Team of four · Zorium, 2026**

OdemLab is a skincare commerce platform. My work was mostly the order flow: server-side pricing, explicit order states, and idempotency so a duplicate submission doesn't create a second order. I also built parts of the storefront and back office, plus Flyway migrations and admin notifications.

The backend publishes an OpenAPI artifact that CI generates and diffs. The web app now derives its runtime types from the generated schemas, 52 DTOs in total (PR #43), and the api-contract CI job fails on drift.

Two gaps remain open and documented: ArchUnit still locks layers rather than modules, and Redis is shared state rather than a cache. Flyway migrations replay from an empty database, and a test checks for duplicate versions.

`Spring Boot` `Next.js/React` `PostgreSQL/Redis` `OpenAPI` `Flyway` `GCP`

[Case study](https://ahmedol0.github.io/work/odemlab/)

### Smart Campus

**Team of four · Flutter · Firebase**

A campus app with QR room sheets, an AR view, a timetable, room bookings, moderated announcements, and incident reports, with separate flows for three roles.

`Flutter` `Firebase/Firestore` `ARCore/ARKit`

[Case study](https://ahmedol0.github.io/work/smart-campus/)

The other four projects are on the [portfolio work section](https://ahmedol0.github.io/#work): MediCare, FitTrack, SmartSummarizer and the cane-counting system.

## A few things you can check

- ProcureFlow is public. You can read the [architecture docs](https://github.com/AhmedOL0/ProcureFlow/blob/main/docs/architecture/overview.md), the [tenant-isolation notes](https://github.com/AhmedOL0/ProcureFlow/blob/main/docs/architecture/multi-tenancy.md), and the [CI configuration](https://github.com/AhmedOL0/ProcureFlow/actions).
- OdemLab and Smart Campus are private, so their case studies explain what I did and what I can show.
- The portfolio has 616 Playwright checks across Chromium, Firefox, WebKit, and mobile Chrome. An axe scan finds no serious or critical issues. A live Lighthouse run on 13 December 2026 scored 95 mobile and 100 desktop for performance, with 100 for accessibility and SEO in both. There is also a crawlable no-JS fallback.

## Experience

**Zorium, Full-Stack Developer Intern** (Jun-Sep 2026, Agadir)

I worked on OdemLab with three other developers: order flow, web storefront, Flyway migrations and admin notifications.

**MOUSSA SOFT, Full-Stack Developer Intern** (Jul-Sep 2025, Remote)

I worked on MediCare, a clinic management app. Patients search by specialty and book appointments, doctors manage their schedules, and admins manage patient records. Slot checks at write time stop double bookings.

**MOUSSA SOFT, Embedded Developer Intern** (Mar-Jun 2024, Agadir)

I built a cane counting system with an ESP8266, a laser distance sensor, an OLED display, and a PHP/MySQL dashboard.

**Univers Architecture Maroc, QA Automation Intern** (Jun-Aug 2023)

I replaced manual regression tests with Selenium suites that ran on every release. Page objects meant a UI change only had to be made in one place.

## How I work

- I like APIs that are written down and frontend types that come from them.
- I test the money and permission paths, not only the happy path.
- I try to leave a way back if a deploy goes wrong.
- I care about keyboard and screen-reader behavior because it is easy to get wrong.

## Tools I use

**Backend:** Java, Spring Boot, Spring Security, PostgreSQL, MongoDB, Redis, Flyway, OpenAPI

**Frontend and mobile:** Angular, React, Next.js, TypeScript, Flutter, Firebase

**Delivery and quality:** Docker, Google Cloud Run, GitHub Actions, Playwright, JUnit 5, Testcontainers, ArchUnit

## Education

**ENSIASD, Ibn Zohr University** (2024-2027)

Engineering cycle, Software Engineering.

**EST Oujda** (2022-2024)

DUT, Embedded Computer Engineering, with honors.

## CV and contact

- [Full-stack CV (English)](https://ahmedol0.github.io/assets/CV_Ahmed_Ouarrali_EN.pdf)
- [CV full-stack (français)](https://ahmedol0.github.io/assets/CV_Ahmed_Ouarrali_FR.pdf)
- [QA-focused CV (English)](https://ahmedol0.github.io/assets/CV_Ahmed_Ouarrali_QA_EN.pdf)
- [CV QA (français)](https://ahmedol0.github.io/assets/CV_Ahmed_Ouarrali_QA_FR.pdf)

Email is the fastest way to reach me. I'm looking for a PFE internship from February to June 2027.

[Portfolio](https://ahmedol0.github.io) · [Email](mailto:ahmedouarrali12@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ahmed-ouarrali) · [GitHub](https://github.com/AhmedOL0)
