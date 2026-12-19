# Iteration: Analytics, Sprint, Final Recommendation

> Module 6 · Evals & Iteration. Read the analytics, run an iteration sprint, present with evidence.

## What the evidence says

_What real usage showed: numbers if your tool has analytics, counted behavior if it does not. Put the signal that matters on screen._

- **Primary signal:** Session duration, Views per visit
- **What moved:** It works, nobody bounced after the landing on home screen. All 3 visitors went from the home screen, through sign-in, to the Campaigns page without help.
- **What didn't:** Short visits, and not all action items were clicked or opened. Other pages that aren't built yet could be a distraction, since they don't load and return error states.

_Analytics snapshot: visitors 3; page views 32; views per visit 10.67; duration 51s; bounce 0%._

## Iteration sprint

| Change | Hypothesis | Result |
|---|---|---|
| Sidebar now only links to built screens; unbuilt items are disabled with a "Coming soon" label instead of opening error pages. | Removing dead-end pages keeps first-time users on Home and clicking a recommended action instead of wandering. | Verified: no more error pages, nothing else broke. Too early for new user data. |

## Peer feedback

N/A

## The recommendation

**Decision:** ☐ Go  ☑ Iterate  ☐ Kill

_The evidence that justifies the call:_

0% bounce now. All 3 visitors reached Campaigns unaided. Early signals are positive, but too few users and the 15s action test is still untested, so iterate.

## Final showcase

- **Demo link:** https://funnel-scout-campaign-compass.lovable.app
- **The one-sentence story:** A paid social dashboard that tells marketing managers where to take action first, not just what happened.
- **Where it landed on the Confidence Line (M2 → now):** Usability risk partly closed: users find and follow the action path unaided. Still iterating on proving the 15s first action with 5 testers.
