<div align="center">

<img src="src/app/icon.svg" alt="" width="64" height="64">

# LibraSearch

**Syllabus-aware discovery and demand-adaptive circulation for a campus library.**

[![CI](https://github.com/shakthi-raja/librasearch/actions/workflows/ci.yml/badge.svg)](https://github.com/shakthi-raja/librasearch/actions/workflows/ci.yml)
![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)
![MySQL 9.7](https://img.shields.io/badge/MySQL-9.7-4479A1?logo=mysql&logoColor=white)
![Qdrant 1.19](https://img.shields.io/badge/Qdrant-1.19-DC244C)
![Redis 8](https://img.shields.io/badge/Redis-8.10-FF4438?logo=redis&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)

<img src="docs/screenshots/home.png" alt="LibraSearch home page with a search box and a floor plan of the library showing where a copy sits" width="900">

</div>

Students search by meaning and land on the chapter their syllabus is talking about, with the copy on the shelf and the rack it sits on. Faculty confirm which chapters cover each unit. The desk issues, returns and holds copies under rules the database itself enforces, and lending tightens on its own when an exam is close and copies are short.

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Scripts](#scripts)
- [Testing and CI](#testing-and-ci)
- [Project layout](#project-layout)

## Features

**For students**
- Hybrid search: semantic matches from Qdrant and keyword matches from MySQL, fused by reciprocal rank, over chapters and whole books.
- Abbreviations such as `cn`, `dbms` or `daa` and course codes such as `UE24CS351A` are understood, and a signed-in student's own syllabus ranks first.
- Every result shows how many copies are on the shelf and the rack to walk to.
- Holds with a queue position, renewals, fines, and an estimate of when an all-out book will be back.
- A signed digital library card whose QR renews itself every few minutes.
- Live alerts when a held copy is ready to collect.

**For faculty**
- The 2026 CSE syllabus: every course, its units and its prescribed books.
- A chapter-level reading list per unit that faculty approve, and a coverage view of what is still missing.

**For the library desk**
- Issue, return, renew and hold, with every rule enforced in MySQL procedures, triggers and scheduled events.
- Demand-adaptive lending: loan periods shorten when an exam is near and copies are scarce.
- QR labels for every copy, phones as scanners, a self-checkout kiosk and rack stocktakes.
- Purchase requests, fines and waivers, an audit trail, analytics, and a console for the vector index.
- An open shelf of books their authors publish for free.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/search-student.png" alt="Search results for normalisation, with chapters, copies on the shelf and rack codes"><br><sub><b>Search.</b> Meaning and words, fused, with the shelf for each result.</sub></td>
    <td width="50%"><img src="docs/screenshots/admin.png" alt="Librarian overview with counts for loans, overdue items, holds and unpaid fines"><br><sub><b>Library overview.</b> The desk, the stacks and the queue in one place.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/desk.png" alt="Circulation desk form for issuing or returning a copy by barcode"><br><sub><b>Circulation desk.</b> Issue and return by barcode or camera scan.</sub></td>
    <td><img src="docs/screenshots/holds.png" alt="Hold queue listing members waiting for each title"><br><sub><b>Holds.</b> The queue for every title and the copies waiting to be collected.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/demand.png" alt="Demand page listing courses with upcoming exams and scarce copies"><br><sub><b>Demand.</b> Courses with an exam close and too few copies.</sub></td>
    <td><img src="docs/screenshots/faculty-units.png" alt="Faculty view of syllabus units and their approved chapters"><br><sub><b>Faculty units.</b> Chapters suggested and approved for each unit.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/vector.png" alt="Vector console showing collection drift and the outbox"><br><sub><b>Vector console.</b> Drift between MySQL and Qdrant, and the outbox.</sub></td>
    <td><img src="docs/screenshots/search-dark.png" alt="Search page in dark mode"><br><sub><b>Dark mode.</b> Follows the system setting or a toggle.</sub></td>
  </tr>
</table>

## Architecture

```mermaid
flowchart LR
    B[Browser or phone] --> N[Next.js<br>pages, server actions,<br>/api/v1 routes]
    N --> S[Services]
    S --> R[Repositories]
    R -->|one pool per<br>database account| M[(MySQL<br>source of truth)]
    S --> Q[(Qdrant<br>semantic index)]
    S --> D[(Redis<br>cache, limits, live)]
    M -->|outbox rows<br>written by triggers| W[Worker]
    W -->|embeds and upserts| Q
    W -->|publishes| D
```

- **MySQL is the source of truth.** Constraints, generated columns, triggers, stored procedures, scheduled events, roles and grants carry the library's rules, so a bad loan is refused whichever code path asks for it.
- **Qdrant is a derived index.** Triggers write changes to an outbox table; the worker embeds them locally with `bge-small-en-v1.5` (384 dimensions) and upserts them. The whole index can be rebuilt from MySQL at any time.
- **Redis is never a source of truth.** It holds rate limits, search caches, trending searches and the pub/sub channel behind live alerts.
- **Least privilege at the database.** Every page checks the session and role on the server, and every connection runs as an account that can only do what its role may do. The sign-in path, for example, uses `app_auth`, which can read the columns it needs to verify a password and write sessions, and nothing else.

SQL is written by hand through `mysql2`, with no ORM. Sessions are opaque tokens with Argon2id passwords, with no auth library.

## Tech stack

| Layer | Choice |
|---|---|
| Web | Next.js 16 (App Router), React 19, TypeScript 7, Tailwind CSS 4 |
| Source of truth | MySQL 9.7 LTS: constraints, generated columns, triggers, procedures, events, roles and grants |
| Semantic index | Qdrant 1.19 with local embeddings (`Xenova/bge-small-en-v1.5`) |
| Shared state | Redis 8.10 for rate limits, search caches, trending searches and live updates |
| Auth | Opaque sessions, Argon2id, optional Google sign-in |
| Quality | Biome, strict TypeScript, Vitest, Playwright, lefthook, GitHub Actions |

## Getting started

**Prerequisites:** Node 24 LTS, pnpm 12, and Docker with Compose. MySQL, Qdrant and Redis run in containers.

```bash
cp .env.example .env          # then replace every change-me value
docker compose up -d mysql qdrant redis   # mysql on 3307, qdrant on 6333, redis on 6380
pnpm install
pnpm db:migrate               # schema, grants and application accounts
pnpm db:seed                  # syllabus, catalogue, demo accounts and history
pnpm worker:rebuild           # fill the semantic index from MySQL
pnpm dev                      # http://localhost:3000
```

MySQL listens on host port 3307 so it can sit beside a local server on 3306.

### Running everything in containers

```bash
docker compose up -d --build   # web on 3000, with mysql, qdrant and redis beside it
pnpm db:migrate                # from the host, against the same MySQL
```

The image builds the Next.js app in standalone mode and runs it as the `node` user. The health endpoint at `/api/health` answers 200 only while the database is reachable, and compose waits for it before calling the service healthy.

### Demo accounts

Seeded for local development only. The seed also lays down twelve weeks of library use up to the moment it runs: loans and returns, a few overdue books, late fines, hold queues on the textbooks that are all out, purchase requests and searches, so every screen has something to show.

| Role | Sign in with | Password |
|---|---|---|
| Librarian | `librarian@librasearch.local` | `Libra@2026` |
| Faculty | `faculty@librasearch.local` | `Libra@2026` |
| Student | `student@librasearch.local` or `PES1UG24CS001` | `Libra@2026` |
| Student | `PES1UG25CS843` or `PES2UG23CS277` | `Libra@2026` |

## Configuration

Every setting is read from `.env` and validated at boot. A missing or placeholder secret stops the process and names the variable. [`.env.example`](.env.example) lists them all. The admin database credential is used by migrations, seed and tests only, never by the running app.

### Google sign-in

Optional. Create an OAuth client of type "Web application" in the Google Cloud console, add `APP_URL/api/v1/auth/google/callback` as an authorised redirect URI (for example `https://library.example.org/api/v1/auth/google/callback` behind a tunnel), and set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`.

- Nobody is created by Google sign-in. The first time, a member is found by the verified address Google returns; after that, by Google's account id.
- A member whose Google address differs from the college email signs in with the university ID once and links Google from the account page.
- Without the two variables the button is hidden and the routes refuse.

### Phones and the camera

Cameras only work over HTTPS (or on localhost), so phones reach the app through a tunnel or a reverse proxy with a certificate. Set `APP_URL` to that public address before printing labels, because each label's QR encodes `APP_URL/c/<barcode>`. Google sign-in needs the same address for its redirect.

- **Labels:** Admin, Catalogue, a book, Print copy labels. A4 sheets of 21.
- **Library card:** students and faculty open Card. Set `CARD_SECRET` to at least 32 random characters.
- **Kiosk:** sign a tablet in as a librarian and open `/kiosk`. Members borrow with their card and return books by scanning them.
- **Stocktake:** Admin, Desk, Stocktake, choose a rack and scan along it.

The app can be installed to a phone's home screen from the browser menu.

## Scripts

| Command | What it does |
|---|---|
| `pnpm dev` | Development server |
| `pnpm build`, `pnpm start` | Production build and server |
| `pnpm check` | Biome, route types and `tsc` |
| `pnpm db:migrate`, `pnpm db:status` | Apply or list migrations; provisions database accounts |
| `pnpm db:reset` | Drop and rebuild the development schema |
| `pnpm db:seed` | Load development data |
| `pnpm worker:dev` | Run the outbox worker that keeps Qdrant in step |
| `pnpm worker:rebuild` | Rebuild the semantic index from MySQL |
| `pnpm test:unit` | Pure logic, no services needed |
| `pnpm test:db` | Constraints, triggers, routines and grants against a fresh `_test` schema |
| `pnpm test:e2e` | Browser suite on its own server (port 3100) and a freshly seeded `_e2e` schema; needs `pnpm build` first |

## Testing and CI

- **Unit tests** cover search fusion, alias expansion, loan rules and the other pure logic.
- **Database tests** run against a fresh schema and prove that constraints, triggers, procedures, events and grants refuse what they should.
- **Browser tests** drive the real app with Playwright through the student, faculty and desk flows.
- **GitHub Actions** runs lint, types, unit tests and a production build, then the migrations and database tests against MySQL, a dependency audit and a secret scan on every push.

## Project layout

```
src/
  app/            routes: public, student, faculty, admin, kiosk and /api/v1
  components/     shared UI
  server/
    auth/         sessions, passwords, Google sign-in
    db/           connection pools, one per database account
    repositories/ hand-written SQL
    services/     business logic
    search/       keyword, semantic, hybrid, aliases, suggestions
    vector/       embeddings and the Qdrant client
worker/           outbox worker and index rebuild
db/
  migrations/     ordered SQL migrations
  seed/           syllabus, catalogue and demo history
tests/            unit, database and browser suites
docs/             design, operations and database documentation
```
