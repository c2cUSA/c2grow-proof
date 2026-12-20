# C2Grow: human-controlled opportunity radar

## What it is
A local tool that finds public buying signals and remote job leads, scores them, and drafts messages. A person approves every step.

## Design controls
- Nothing is sent automatically. No emails, DMs or job applications go out by themselves.
- A lead cannot be marked "contacted" until a draft has been approved.
- Automated fetching is off unless switched on, and fails closed on a missing or invalid setting.
- Every opportunity stores its source URL, timestamp and exact public evidence, and duplicates are caught with a SHA-256 content hash.
- An append-only audit log records events, and the pipeline exports to CSV.
- Template drafts are the default; AI drafting is optional.

## What I did
I designed the approval flow and the audit and safety rules, and directed the build with AI coding tools.

## Tech
Python (standard library only), Cloudflare worker, automated tests, CI. It runs only on my own computer, so there is no live link.

## Source
The source code is private.

Raj Singh | C2C Consulting LLC | admin@codetocapital.us
