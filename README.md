# Hearts4Hands

The website and volunteer-operations platform for Hearts4Hands, a student-led nonprofit that makes handmade cards for kids in children's hospitals, publishes volunteer-written stories, and raises money for card materials and cancer research.

> **Note:** This is a showcase repository. The source code is private; this repo documents the project's design, features and status.

## Overview

Hearts4Hands needed more than a brochure site. Volunteers log hours and want a certificate that says so, people send in personal stories that an editor has to review before they go live, and the people reading the site include sick kids and their families.

The site is a Next.js app backed by Supabase. Public pages are server-rendered. Volunteers have accounts where they log hours with a photo of the cards they made, join school clubs, and download a PDF certificate that anyone can check online. A separate admin area handles review, publishing and impact numbers.

## Status

In production use. The core site, accounts, hour logging, certificates, story review and admin tools are built and wired up. An AI-image check for proof photos is in progress. Last updated 2026-12-03.

## Features

| Feature | Status | Notes |
|---|---|---|
| Public site: home, about, volunteer, donate, contact, leadership, privacy, terms | ✅ Implemented | Server-rendered; donations link out to external providers (no on-site payments) |
| Stories blog with categories, search, paging and RSS feed | ✅ Implemented | Markdown is sanitized before rendering |
| Story submission with editor review | ✅ Implemented | Draft → approved/rejected → published; rejected stories can't be republished |
| Volunteer accounts | ✅ Implemented | Email sign-up, password reset, self-service account deletion |
| Hour logging with photo proof | ✅ Implemented | Large phone photos are resized in the browser; iPhone HEIC photos are converted for reviewers |
| School clubs | ✅ Implemented | Join with an invite code; hours are attributed to the club at logging time |
| PDF volunteer certificates with public verification | ✅ Implemented | Cumulative certificates; verify page shows no private data and isn't indexed |
| Club certificates | ✅ Implemented | Leaders see club totals, not per-member detail |
| Admin area | ✅ Implemented | Review hours and stories, publish posts, revoke certificates, edit funds raised, read messages, preview all emails |
| Owner and editor roles | ✅ Implemented | Editors handle stories only; everything else is owner-only, enforced in the database |
| Live impact numbers | ✅ Implemented | Volunteers, hours and cards are computed from approved records; funds raised is entered by hand |
| Confirmation and notification emails | ✅ Implemented | Optional; the site works without an email provider |
| Works with no backend configured | ✅ Implemented | Falls back to starter content and friendly "not switched on yet" messages |
| AI-image check on proof photos | 🚧 In progress | Owner-only hint for reviewers; never grounds on its own to reject |

More detail: [docs/features.md](docs/features.md).

## Demo

Taken from a local production build with no backend connected, so it shows the bundled starter content. Event photos of real people are blurred on purpose.

![Home page](assets/home.jpg)

| Stories | A story |
|---|---|
| ![Stories list with category filters and search](assets/stories.jpg) | ![A story page](assets/story.jpg) |

| Sign-up with no backend connected | Mobile |
|---|---|
| ![Sign-up page showing the friendly "not switched on yet" state](assets/signup.jpg) | ![Home page on a phone](assets/home-mobile.jpg) |

The sign-up shot shows what the site does when no database is configured: the page renders normally and explains that accounts aren't switched on yet, instead of failing.

## Architecture

```mermaid
flowchart LR
  B[Browser] --> V[Vercel: Next.js App Router]
  V -->|server components: reads| DB[(Supabase Postgres<br/>with row-level security)]
  V -->|server actions: validated writes| DB
  V --> AUTH[Supabase Auth]
  V --> ST[Supabase Storage<br/>private proof photos]
  V -.optional.-> EM[Resend email]
  CRON[pg_cron retention jobs] --> DB
```

The browser never talks to the database directly. Reads run on the server; every write goes through a server action that checks for bots, rate-limits, validates input, and only then writes. See [docs/architecture.md](docs/architecture.md).

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, React Server Components), React 19 |
| Language | TypeScript (strict) |
| Styling | Tailwind CSS v4, hand-drawn SVG illustrations |
| Data, auth, files | Supabase: Postgres, Auth, Storage, pg_cron |
| Validation | Zod |
| PDFs | pdf-lib |
| Hosting | Vercel |
| Testing and CI | Vitest, ESLint, GitHub Actions |

Full list: [docs/tech-stack.md](docs/tech-stack.md).

## Design

The brief was "a crayon-drawn children's book". Every illustration is drawn in SVG in-house, with no icon library or stock art. Shapes use uneven corners, flat offset shadows and SVG noise filters so edges look hand-cut. See [docs/design-system.md](docs/design-system.md).

## Privacy and security

Kids are part of the audience, and some volunteers are under 13. The design choices around that, along with the access model, are in [docs/security-privacy.md](docs/security-privacy.md).

## Roadmap

- 🚧 AI-image check on proof photos
- 🗺️ Translated content for international volunteers

See [docs/roadmap.md](docs/roadmap.md).

## How this was built

This project was developed with AI-assisted, agentic tooling (Claude Code). I defined the product direction and requirements, wrote the product spec and the technical guidance the agent works from, directed the implementation, reviewed and tested its output, and iterated on design and behaviour. I also wrote browser-driven QA scripts to check the volunteer, admin and certificate flows end to end.

## License

Documentation in this repository is licensed under [CC BY 4.0](LICENSE). The Hearts4Hands source code is not included here and is not licensed for reuse. All rights reserved.
