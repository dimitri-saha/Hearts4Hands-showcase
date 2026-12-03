# Tech stack

| Area | Technology | Used for |
|---|---|---|
| Framework | Next.js 16, App Router | Server-rendered pages, server actions, route handlers, build-time image generation |
| UI | React 19 | Server Components by default; client components only for forms, mobile nav and login |
| Language | TypeScript, strict mode | Everything |
| Styling | Tailwind CSS v4 (CSS-first config), Tailwind Typography | Design tokens, story text |
| Fonts | Baloo 2, Patrick Hand, Nunito via `next/font` | Headings, handwritten accents, body text |
| Database | Supabase Postgres, row-level security | All persistent data |
| Auth | Supabase Auth, `@supabase/ssr` | Volunteer and admin sessions |
| Files | Supabase Storage | Private proof photos |
| Scheduled jobs | pg_cron | Data retention |
| Validation | Zod v4 | Every form and server action |
| Markdown | unified, remark, rehype-sanitize | Rendering submitted stories safely |
| PDF | pdf-lib, fontkit | Volunteer and club certificates |
| Images | heic-convert | Converting iPhone HEIC photos to JPEG for reviewers |
| Email | Resend (HTTP API, no SDK) | Optional confirmations and notifications |
| Hosting | Vercel, Vercel Analytics, Speed Insights | Production |
| Testing | Vitest, Playwright | Unit tests; browser QA scripts run by hand |
| CI | GitHub Actions | Lint, unit tests and a production build on every pull request |

## Codebase at a glance

Approximate counts, measured 2026-12-03:

- 114 TSX and 47 TS files
- 29 pages and 6 route handlers
- 8 database migrations
- About 86 commits since August 2026
