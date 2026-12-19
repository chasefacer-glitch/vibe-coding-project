# Full-Stack: Data, Access Rules, Edge Cases, Deploy

> Module 5 · Full-Stack. Add data schemas, access rules, and edge cases; stress-test and deploy.

## Deployed link

_The working, shareable link that survives real users._

https://funnel-scout-campaign-compass.lovable.app

## Data schema

| Entity | Key fields | Notes |
|---|---|---|
| Campaign data: campaigns, campaign_weekly_metrics, channel_weekly_metrics, channel_conversion_history, checkout_load_times (+ shared channels) | user_id (owner), campaign_id, channel_id, week_start, device, spend, sessions, add_to_carts, checkout_starts, conversions, revenue | Reused the existing M4 tables and added a user_id owner. Ownerless rows are a hidden sample template; a signup trigger copies them to each new account (idempotent). Screens now query these rows instead of dataset.ts; all KPIs (−22% conversions, CVR, CPA) are computed from them. |
| action_statuses | user_id, action_id, status (open / done / dismissed), updated_at; primary key (user_id, action_id) | New table. Dismiss saves 'dismissed', Confirm pause saves 'done'. A missing row = open. Saved cards stay hidden after refresh. |

## Access rules

_Who can see / do what? Where are the auth boundaries?_

Email + password sign-up/sign-in (email confirmation required); all four screens require sign-in, signed-out visitors are redirected and returned after login. RLS: signed-in users read only rows where user_id = their session; channels is read-only for signed-in users; users can read/insert/update only their own action_statuses. No browser writes to metrics (only the seed function). Sample template rows and all tables return nothing to signed-out requests. Verified with two accounts (+a / +b): A's dismissal does not affect B.

## Edge cases hardened

| Case | Before | After |
|---|---|---|
| Empty / first-run state | No accounts; everyone saw the same hardcoded dataset.ts. A new user with no rows would have seen a blank dashboard. | New accounts are seeded with the sample dataset at signup. If an account is still empty, an empty state offers a 'Load sample data' button. All actions dismissed shows an all-caught-up card that survives refresh. |
| Bad / malicious input | Four tables were publicly readable with the public key; no login; Dismiss lived only in React state and reset on refresh. | Public read policies removed; RLS blocks reading or writing another user's rows (tested with two accounts). Signed-out API calls return no rows. Dismiss / Confirm pause are disabled while a save is in flight to prevent duplicates. Zero values are guarded against NaN / Infinity (unit-tested). |
| Failure / offline | Page was blank while data loaded; loading/error states were simulated with a 1-second timer; a failed request or dropped connection left the UI hanging. | Layout-shaped skeletons while loading; requests time out at 15s; failed loads show an inline error with Retry on every screen; failed Dismiss/pause saves restore the card with an inline error and Retry; expired sessions redirect to sign-in and back. |

## Stress test results

_What you threw at it, and what held / broke._

Kill Switch: blocked all backend requests mid-session. UI showed an inline error with Retry instead of hanging; Retry recovered once the connection was back. Pass.
Ghost User: signed up with a new email. No blank screen; the account loads seeded sample data, with a "Load sample data" fallback. Pass.
Decision: no P0 blockers, ship.
Known gaps: no password reset; deleting an account doesn't delete its data; top-bar account and date selectors don't work yet.
