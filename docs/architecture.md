# Architecture

## Overview

One Next.js App Router application hosted on Vercel, with Supabase for the database, authentication and file storage. There's no separate API server: pages are React Server Components that read data on the server, and forms post to server actions.

```mermaid
flowchart TB
  subgraph Client
    B[Browser]
  end
  subgraph Vercel
    P[Public pages<br/>server components]
    A[Account pages]
    AD[Admin area<br/>own layout, always dynamic]
    SA[Server actions]
    R[Route handlers<br/>PDF, RSS, photo conversion, auth callbacks]
  end
  subgraph Supabase
    DB[(Postgres + row-level security)]
    AU[Auth]
    ST[Storage: private bucket]
    CR[pg_cron]
  end
  EM[Resend, optional]

  B --> P & A & AD & R
  B -->|form posts| SA
  P -->|public key, read-only| DB
  A & AD -->|user session| DB
  SA -->|service key, after validation| DB
  SA --> ST
  SA -.-> EM
  A & AD --> AU
  CR --> DB
```

## A form submission

Every public form goes through the same steps, in the same order.

```mermaid
sequenceDiagram
  participant U as Browser
  participant S as Server action
  participant D as Postgres
  U->>S: Submit form
  S->>S: Bot check (honeypot field + minimum fill time)
  S->>S: Rate limit per client
  S->>S: Validate with Zod schema
  alt invalid
    S-->>U: Field errors + entered values
  else valid
    S->>D: Insert (user id taken from the session, never from the form)
    S-->>U: Success panel replaces the form
  end
```

The browser has no direct write access to the database. There are no public insert policies, so the only way in is a server action that has already validated the input.

## Who can see what

| Role | Reads |
|---|---|
| Anonymous visitor | Published stories and the public impact numbers |
| Volunteer | Their own profile, hours, story submissions and clubs |
| Editor | Story submissions and posts |
| Owner | Everything |

Account and admin pages read through the signed-in user's own session, so database policies apply rather than being bypassed. Each query also states its own scope (for example, "this user's rows only"). The policies are a backstop in case a query forgets, not the filter itself. This came from a real bug: an admin's personal dashboard summed every volunteer's hours, because two read policies combined.

## Graceful degradation

The site is meant to build, deploy and look finished with no configuration at all:

| Data path | Configured | Not configured |
|---|---|---|
| Stories | Read from the database | Starter stories bundled with the app |
| Impact numbers | Computed from records | Fallback figures |
| Forms | Saved | Shown normally, with a friendly "not switched on yet" message |
| Admin | Login | Setup instructions |

Errors from the backend are logged, and the page falls back instead of failing.

## Proof photos

```mermaid
flowchart LR
  PH[Phone photo] --> C{Over size limit?}
  C -- yes --> RS[Resized to a JPEG in the browser]
  C -- no --> UP
  RS --> UP[Uploaded with the hour entry]
  UP --> BK[(Private storage bucket)]
  BK -->|short-lived signed link| ADM[Admin reviewer]
  BK -->|HEIC only: converted to JPEG on view| ADM
```

The original file is kept as uploaded. HEIC conversion happens when an admin views the photo, not when it's uploaded.

## Data retention

Scheduled database jobs (pg_cron) enforce the retention periods stated on the privacy page:

- Story submissions that weren't approved are deleted 30 days after the decision, along with any unpublished drafts made from them.
- Handled contact messages are deleted after 7 days.

## Shipping changes

```mermaid
flowchart LR
  BR[Feature branch] --> L[Local checks:<br/>build, lint, tests, dev server]
  L --> PR[Pull request]
  PR --> CI[GitHub Actions:<br/>lint, tests, build]
  CI --> M[Merge commit into main]
  M --> VD[Vercel production deploy]
```
