# Features

Status labels: ✅ Implemented · 🚧 In progress · 🗺️ Planned

## Public site

| Feature | Status | Notes |
|---|---|---|
| Home page with live impact numbers, recent stories and a donate band | ✅ Implemented | |
| About, leadership, volunteer guide, donate, contact | ✅ Implemented | Most copy lives in one content file, so non-developers can edit it |
| Donations | ✅ Implemented | Links out to external donation providers. Each one hides itself if it isn't set up. No payments are taken on the site |
| Contact form | ✅ Implemented | Bot checks, rate limit, validation; optional email notification |
| Privacy policy with real retention periods | ✅ Implemented | The periods stated match scheduled database clean-up jobs |
| Social share image and favicon | ✅ Implemented | Generated at build time |

## Stories

| Feature | Status | Notes |
|---|---|---|
| Story list with category filters, search and paging | ✅ Implemented | |
| RSS feed | ✅ Implemented | |
| Submit a story (account required) | ✅ Implemented | Minimum and maximum length enforced; Markdown accepted |
| Editor review and publishing | ✅ Implemented | A rejected story is blocked from publishing at every step: the review form, the post table, status changes and clean-up |
| Sanitized Markdown | ✅ Implemented | Submitted Markdown is parsed and sanitized before rendering |
| Automatic clean-up of rejected submissions | ✅ Implemented | A scheduled job removes them 30 days after the decision |

## Volunteer accounts

| Feature | Status | Notes |
|---|---|---|
| Sign up, log in, password reset, email confirmation | ✅ Implemented | Supabase Auth |
| Dashboard with personal totals | ✅ Implemented | |
| Log hours with a photo of the cards | ✅ Implemented | Large photos are resized in the browser before upload. HEIC files are accepted and converted for viewing in the admin area |
| Delivery choice per entry | ✅ Implemented | Volunteer delivers the cards, or prints and ships them |
| Clubs | ✅ Implemented | Create a club, or join one with an invite code. An entry is tied to the club the volunteer was in when they logged it, so joining or leaving a club later doesn't move past hours |
| Personal certificate (PDF) | ✅ Implemented | Cumulative: each new one covers the full approved total |
| Club certificate | ✅ Implemented | Club leaders see club totals only |
| Public certificate verification | ✅ Implemented | Reached by an unguessable code; shows no private fields; not indexed by search engines |
| Delete my account | ✅ Implemented | Self-service |
| Under-13 accounts | ✅ Implemented | Held by a parent, guardian or teacher. Can log hours, but can't submit stories, and no school is stored |

## Admin

| Feature | Status | Notes |
|---|---|---|
| Review and approve hour entries, with proof photos | ✅ Implemented | Photos are private and opened through short-lived signed links |
| Story review and post management | ✅ Implemented | Only drafts can be deleted; a live post has to be unpublished first |
| Certificates: list and revoke | ✅ Implemented | Volunteers issue their own; admins can only revoke |
| Funds-raised figure | ✅ Implemented | Entered by hand; other impact numbers are computed |
| Messages inbox | ✅ Implemented | Handled messages are removed by a scheduled job after 7 days |
| Email previews | ✅ Implemented | Every email the site sends, rendered from the real templates |
| Team management with owner and editor roles | ✅ Implemented | Invite admins; editors see only the story tools |
| AI-image check on proof photos | 🚧 In progress | Owner-only, one photo per click, via an external detection API. The score is a hint for the reviewer, never grounds on its own to reject |

## Platform

| Feature | Status | Notes |
|---|---|---|
| Runs with no environment variables | ✅ Implemented | Starter blog content, placeholder numbers, forms that explain they aren't switched on yet |
| Security headers and a content security policy | ✅ Implemented | Applied to every route |
| Unit tests in CI | ✅ Implemented | Vitest runs on every pull request alongside lint and a production build. 38 tests passed in a local run on 2026-12-03 (that count includes tests for the in-progress AI check) |
| Browser QA scripts | ✅ Implemented | Run by hand against a local stack; not part of CI |
| Vercel Analytics and Speed Insights | ✅ Implemented | |

## Screenshots

Public pages are in the [README](../README.md#demo). They were taken on 2026-12-03 from a local production build with no backend, and event photos of real people are blurred.

Not captured yet, because they need a database with test data:

- Account dashboard
- Certificate PDF and verification page
- Admin hour review
