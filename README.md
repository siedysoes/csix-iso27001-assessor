# csix-iso27001-assessor

![csix-iso27001-assessor banner](assets/banner.png)

**Free bilingual (EN/ID) ISO 27001 Lead Assessor learning base — ISMS auditing, ISO 19011 principles, Stage 1 & Stage 2 audits, accreditation, and the assessor career path.**

[![CI](https://github.com/siedysoes/csix-iso27001-assessor/actions/workflows/ci.yml/badge.svg)](https://github.com/siedysoes/csix-iso27001-assessor/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-live-22d3ee)](https://siedysoes.github.io/csix-iso27001-assessor/)
[![ISO/IEC 27001](https://img.shields.io/badge/ISO%2FIEC%2027001-2022-22d3ee)](https://www.iso.org/standard/27001)
[![ISO 19011](https://img.shields.io/badge/ISO%2019011-2026-22d3ee)](https://www.iso.org/standard/19011)

`csix-iso27001-assessor` is a structured, beginner-friendly knowledge base
for learning how ISO/IEC 27001 audits actually work — and how to build a
career as an ISMS auditor / lead assessor. Short, practical, cross-linked
articles covering audit principles (ISO 19011), the certification audit
stages, accreditation, and the Lead Assessor / Lead Auditor credential track.

> ⚠️ **Independent study resource.** "Lead Assessor" and "Lead Auditor"
> credentials are issued by independent training and certification bodies
> (there is no single official ISO qualification). ISO's standards are
> copyrighted by ISO. This site is independent and unofficial — always
> confirm course details, exam formats, prices, and requirements with the
> issuing body.

> 🌐 **Read it on the web:** **https://siedysoes.github.io/csix-iso27001-assessor/**

## Version note (as of November 2026)

- **ISO 19011 (guidelines for auditing management systems) is currently in
  its 2026 edition** — verified on [iso.org](https://www.iso.org/standard/19011);
  history: 1990 (as ISO 10011-1) → 2002 → 2011 → 2018 → **2026**.
- The audited standard is **ISO/IEC 27001:2022 + Amendment 1:2024** (see
  [csix-iso27001](https://siedysoes.github.io/csix-iso27001/) for the
  standard itself).
- Certification bodies operate under **ISO/IEC 17021-1** (general) and
  **ISO/IEC 27006-1** (ISMS-specific); audited certificates are checkable in
  **IAF CertSearch**. The IAF ceased operations on 1 January 2026 — its role
  passed to **Global Accreditation Cooperation Incorporated (GAC)**.
- Personal credentials (e.g. PECB, CQI/IRCA, TRECCERT) each have their own
  syllabus, exam, and experience requirements — **verify with the issuing
  body before enrolling**.

## What's inside

### Audit Fundamentals (4 articles)

| Article | You'll learn |
|---------|--------------|
| [What Is ISMS Auditing](en/fundamentals/what-is-isms-auditing.md) | Purpose, 1st/2nd/3rd-party audits, audit vs assessment |
| [Auditor, Team Leader & Assessor](en/fundamentals/audit-roles.md) | Roles, independence, competence, naming variants |
| [Audit Principles & ISO 19011](en/fundamentals/audit-principles.md) | The seven principles, current ISO 19011 edition |
| [The Audit Process](en/fundamentals/audit-process.md) | Planning → executing → reporting → follow-up |

### Certification Audits (5 articles)

| Article | You'll learn |
|---------|--------------|
| [Stage 1: Readiness Review](en/implementation/stage-1.md) | Readiness checks, documented-info review |
| [Stage 2: Compliance Audit](en/implementation/stage-2.md) | Evidence-based conformity testing in depth |
| [Surveillance & Recertification](en/implementation/surveillance-recert.md) | 12-month surveillance, 3-year certification cycle |
| [Nonconformity & Corrective Action](en/implementation/nonconformity.md) | NCs, corrective-action plans, verification & closure |
| [Certification Bodies & Accreditation](en/implementation/accreditation.md) | 17021-1, 27006-1, national accreditation, IAF CertSearch, GAC |

### Lead Assessor Career (4 articles)

| Article | You'll learn |
|---------|--------------|
| [Lead Assessor Certifications](en/certification/lead-assessor-cert.md) | Provider landscape, designations, ISO 17024 schemes |
| [Lead Auditor Course & Exam](en/certification/lead-assessor-course.md) | Typical ~5-day format, prerequisites, exam day |
| [Core Audit Skills](en/certification/audit-skills.md) | Interviewing, sampling, report writing, professional attributes |
| [Careers for Lead Assessors](en/certification/assessor-careers.md) | CB auditor, internal auditor, consultant — and independence rules |

Every article exists in **English** (`en/`) and **Indonesian** (`id/`).

## Read on the web

The site is a static single-page app (no server, no tracking) served by
GitHub Pages — it renders the Markdown files from this repo live:

- 🌐 **https://siedysoes.github.io/csix-iso27001-assessor/**
- Language toggle **EN ↔ ID** in the top bar
- Search box filters topics as you type
- In-article links navigate without page reloads

## Repository layout

```
csix-iso27001-assessor/
├── index.html        # web app shell
├── app.js            # router + search + language toggle
├── style.css         # dark theme
├── topics.json       # topic manifest (titles + paths, EN/ID)
├── assets/           # banner
├── en/               # English articles
│   ├── fundamentals/
│   ├── implementation/
│   └── certification/
├── id/               # Indonesian articles
│   ├── fundamentals/
│   ├── implementation/
│   └── certification/
└── .github/workflows # CI: link + manifest validation
```

## Companion site

- **[csix-iso27001](https://siedysoes.github.io/csix-iso27001/)** — the
  standard itself: clauses, Annex A controls, risk management, and the
  certification process from the organization's point of view.

## Contribute

1. Fork and add/edit Markdown under `en/` (and translate under `id/`).
2. Register new topics in `topics.json` (both languages).
3. Open a pull request — CI checks that all links and manifest entries resolve.

Article style: pure Markdown, no front matter, `# Title` first line,
one `## See also` section with relative links at the end.

## Languages

- English (this file)
- [Bahasa Indonesia](README.id.md)

## License

MIT — see [LICENSE](LICENSE). Content is free to learn from, share, and
adapt with attribution. ISO standards are published by ISO; this project is
an independent, unofficial study resource — certification details vary by
provider, so verify everything with the issuing body.
