# Security and privacy

A high-level summary of how the site protects its users. Some volunteers are children, and some stories are personal, so most decisions start from "collect less".

## Access model

- **No direct database access from the browser.** Public reads run on the server with a read-only key. Database policies allow anonymous users to see only published stories and the public numbers.
- **Writes only through validated server actions.** Each one checks for bots, rate-limits, validates input, and then writes. The user id comes from the session, never from the form.
- **Admin roles enforced in the database, not just the UI.** Editors can reach story tools only. Every other admin capability is owner-only at the policy level. A check in the app alone wouldn't stop someone calling the database API directly with an editor's session.
- **Scoped queries plus policies.** Queries state their own scope, and policies catch mistakes.
- **Privileged lookups return only what's needed.** Public certificate verification and club totals go through database functions that return a fixed set of fields or totals, never raw rows.
- **Private file storage.** Proof photos sit in a private bucket and are opened through short-lived signed links.

## Children under 13

US COPPA applies once a site *knows* it's collecting a child's personal data, and an age question creates exactly that knowledge. The response is to collect less, not to add a tickbox:

- Age bracket is required at sign-up, so the site knows which rules apply.
- Under-13 accounts are held by a parent, guardian or teacher. The child's name is on the profile only because the certificate names them.
- These accounts can't submit stories. Publishing a child's writing under their name needs more consent than an account can carry. This is enforced in the form, in the server action and by a database trigger.
- No school is stored for these accounts, so a school plus a town can't single out a child.
- Certificate verification pages are excluded from search engines, so a shared link doesn't put a child's name in an index.

## Content safety

- Submitted Markdown is parsed and sanitized before it's rendered. Stored text is never injected as raw HTML.
- A rejected story stays rejected: publishing is blocked at the review form, the post table, status changes and clean-up.
- Live posts can't be deleted in one click. They have to be unpublished first.

## Platform

- Security headers and a content security policy on every route.
- Server-only modules are guarded so privileged keys can't be bundled into client code.
- Retention periods on the privacy page are enforced by scheduled database jobs, not just stated.
- No volunteer-service award is implied. The site issues its own certificate rather than suggest hours count toward a programme it can't certify for.
