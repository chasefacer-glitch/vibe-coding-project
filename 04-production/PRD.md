# Living PRD

> Module 4 · Production Specs. Refactor for readability; extract a living PRD that stays true as the build evolves.

> **Updated after M5 (Dec 19):** This document records the build at the end of Module 4. Since then, screens read from the database, sign-in is required, users only see their own data, and Pause/Dismiss are saved per user. Loading and error states are real, `/campaigns` has the shared sidebar and top bar, the error button says "Retry", and unbuilt sidebar pages are disabled. Running the app now requires the database and an account. Current details: `05-fullstack/fullstack.md`.

## Problem

_What user problem does this solve? Tie to the validated hypothesis._

Marketing managers open the paid social dashboard at the start of the week, see 12 charts, and leave without acting. 60% of sessions bounce in under 15 seconds with no interaction, 74% of users export to a spreadsheet to think, and the most-requested metric takes 6 clicks to reach. "I open it, see twelve charts, and have no idea which one I'm supposed to act on. So I close it." (Marketing manager)

This prototype tests (not yet validated) the hypothesis:
> Hypothesis: Prioritizing 3–4 hero metrics above the fold and positioning prescriptive recommended actions directly beneath them—rather than hiding insights behind filters, charts, and pivot tables—lets marketing managers diagnose the weekly conversion driver and choose the right action in under 15 seconds without coaching.
> Success: 4 of 5 first-time testers name the top problem and click a recommended action within 15 seconds, before scrolling to the secondary dashboard.

## Users & jobs

- **Primary user:** Growth Marketing Manager or Performance Marketing Lead at a mid-market DTC e-commerce brand, checking paid social performance (Meta, TikTok) at the start of the week. Accountable for CPA, ROAS, and weekly conversion targets.
- **Job to be done:** When weekly paid social conversions drop significantly, I want to immediately verify whether the issue stems from checkout latency or specific paid ad sets, so that I can halt wasted spend and reallocate budget without manually building spreadsheets across ad networks and site monitors.

## Scope

- **In:** - Monarch-styled dashboard (/): 4-metric KPI strip (Paid social conversions, Mobile checkout CVR, Desktop checkout CVR, Paid social CPA) with week-over-week badges; account and date-range selectors; account summary card (Spend, Revenue, ROAS, CTR, plus campaign, channel and conversion counts); three action cards linking to /campaigns, /pause-ad-sets and /checkout-load-time.
- Ranked campaign drill-down (/campaigns): campaigns ranked by share of the mobile conversion drop; 1-second skeleton loading, empty state, and error state with a working "Try again" button, previewable via ?state=loading|empty|error.
- Site health & funnel (/checkout-load-time): mobile vs. desktop checkout load time (this week vs. last); 4-step mobile checkout funnel with the drop-off step called out; link "Site looks fine → pause the top 2 ad sets".
- Pause flow (/pause-ad-sets): top 2 underperforming campaigns standing in for ad sets, with spend, mobile CVR and % drop; simulated "Confirm pause" with a disabled state and confirmation toast.
- Shared app shell: sidebar and top bar on Home, /checkout-load-time and /pause-ad-sets (not yet on /campaigns).
- **Out (explicitly):** - Live ad platform integrations: no read/write access to Meta, TikTok or Google Ads APIs.
- Live analytics pipelines: no Shopify, GA4 or real-user page-speed monitoring.
- Persistent storage: no database; pause and dismiss live in browser memory and reset on refresh.
- Campaign changes beyond pause: no creative, bid or budget editing.
- Account/date switching: dropdowns are interactive but don't change the dataset.
- Creatives, Audiences, Reports and Settings screens: sidebar shows a "not part of this test" notice.

## Requirements

| # | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| 1 | KPI Metric Derivation & Alignment | P0 | All four KPI cards derive dynamically from raw counts in src/lib/prototype.ts. Mobile and Desktop CVR must calculate as conversions / checkoutStarts for an exact apples-to-apples comparison. Values, delta badges, and comparison text must stay vertically aligned via CSS subgrid across responsive breakpoints. |
| 2 | Prescriptive Action Cards | P0 | Home renders exactly three action cards with title, tag, rationale, primary orange button, and outlined dismiss button. Primary CTAs must navigate to /campaigns, /pause-ad-sets, and /checkout-load-time respectively. Dismiss button hides the card for the active session. |
| 3 | Ranked Campaign Attribution Table | P0 | /campaigns displays all active paid social campaigns ordered by their contribution to the mobile conversion drop. Columns must include Campaign name, Channel tag, Mobile conversions, Desktop conversions, and Share of mobile drop. |
| 4 | State Fallback & Preview Harness | P0 | /campaigns shows skeleton rows for ~1s on initial load. ?state=empty displays: "No paid social campaigns ran this week. Once campaigns are live, you'll see which ones are driving the mobile drop here." ?state=error displays: "We couldn't load campaign data. Refresh to try again — your dashboard numbers are unchanged." with a functioning "Try again" button. |
| 5 | Checkout Funnel & Load Time Triage | P1 | /checkout-load-time displays mobile (2.48s) vs. desktop (1.61s) load speeds and plots the 4-step mobile checkout funnel, marking Checkout Start → Conversion as the primary drop-off. Must include a prominent link to /pause-ad-sets. |
| 6 | Simulated Ad Pause Flow | P1 | /pause-ad-sets displays the top 2 campaigns driving the drop, combined spend, and mobile CVR drop. Clicking "Confirm pause" disables the button, updates label to "2 ad sets paused", and triggers a confirmation toast via Sonner. |
| 7 | Consistent Shell & Navigation | P2 | Screens /checkout-load-time and /pause-ad-sets wrap in AppShell with working back-links to prior screens and persistent sidebar access. |

## Data & events

_What gets stored, what gets tracked._

Honesty matrix: mocked vs. real
- Raw performance metrics (Mocked): impressions, clicks, sessions, add-to-carts, checkout starts, conversions, spend and revenue are static fictional records in src/lib/dataset.ts for two fixed weeks (Nov 23 vs. Nov 30, 2026).
- Analytical math (Real / Derived): all CVRs, CPAs, WoW deltas, conversion losses and driver shares are calculated live in src/lib/prototype.ts and reconcile across screens.
- Checkout load speeds (Mocked): fictional constants (2.48s mobile, 1.61s desktop, flat WoW) to simulate a healthy checkout.
- Ad sets (Mocked proxy): the dataset is campaign-level; /pause-ad-sets shows the top 2 campaigns as stand-ins for ad sets.
- Pause action (Mocked): local React state only; nothing is sent to an ad platform.
- Dismiss (Mocked): shows a notice; no other effect.
- Loading & error states (Simulated): client-side timer and ?state= URL parameter in src/lib/campaign-states.ts.

Telemetry & event schema (production target, not implemented)
- dashboard_viewed: account_id, date_range, blended_cvr_change, primary_kpi_value
- recommended_action_clicked: action_tag (Mobile Checkout | Underperforming Ads | Site Health), action_title, target_route
- recommended_action_dismissed: action_tag
- campaign_drilldown_viewed: campaign_count, top_driver_share
- load_time_inspected: mobile_load_ms, desktop_load_ms, funnel_drop_step
- ad_sets_paused: campaign_ids, aggregate_spend, mobile_cvr_drop

## Open questions

1. Hypothesis validation: the 5-tester kill-switch test hasn't been run. Does the action-first screen get 4 of 5 testers to act within 15s?
2. Write permissions vs. deep links: will teams allow OAuth write access (ads_management) to pause ads directly, or should Phase 1 deep-link into Meta/TikTok Ads Manager?
3. Significance guardrails: what minimum spend or checkout-start sample size should be required before flagging an ad set as underperforming?
4. Attribution latency: how should weekly comparisons account for delayed conversion reporting (Meta attribution windows, SKAdNetwork delays)?
5. Granularity: is campaign-level pausing enough, or do managers need ad-set and creative-level detail before pausing?
