# Iteration: Analytics, Sprint, Final Recommendation

> Module 6 · Evals & Iteration. Read the analytics, run an iteration sprint, present with evidence.

## What the evidence says

_What real usage showed: numbers if your tool has analytics, counted behavior if it does not. Put the signal that matters on screen._

- **Primary signal:** Session duration, Views per visit
- **What moved:** 4 of 7 visitors got past sign-in to the Campaigns page, where the top recommended action leads.
- **What didn't:** Short visits, and only 1 visitor each opened the load-time and pause screens. Other pages that aren't built yet could be a distraction, since they don't load and return error states.

_Analytics snapshot (Lovable, Dec 19, 2026): visitors 7; page views 62; views per visit 8.86; duration 51s. Bounce rate reads 0%, but I'm not counting it: Home redirects signed-out visitors to sign-in, so nearly every visit logs two page views._

## Iteration sprint

| Change | Hypothesis | Result |
|---|---|---|
| Sidebar now only links to built screens; unbuilt items are disabled with a "Coming soon" label instead of opening error pages. | Removing dead-end pages keeps first-time users on Home and clicking a recommended action instead of wandering. | Verified: no more error pages, nothing else broke. Too early for new user data. |

## Peer feedback

N/A

## The recommendation

**Decision:** ☐ Go  ☑ Iterate  ☐ Kill

_The evidence that justifies the call:_

4 of 7 visitors reached Campaigns, an early positive signal. But that's too few users, bounce rate isn't reliable behind sign-in, and the 15s action test hasn't been run, so iterate. Next: run it with 5 first-time testers.

## Final showcase

- **Demo link:** https://funnel-scout-campaign-compass.lovable.app
- **The one-sentence story:** A paid social dashboard that tells marketing managers where to take action first, not just what happened.
- **Where it landed on the Confidence Line (M2 → now):** Some users reach the action path (4 of 7). Still need at least 5 testers to prove the 15-second goal.
