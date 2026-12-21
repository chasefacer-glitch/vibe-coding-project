# PROMPTS.md: Living Prompt Pack

> Module 3 · Prompt Chaining. Re-architect the build with prompt chains; capture the reusable ones here.

## How to use this pack

_Each prompt is a reusable step. Chain them: the output of one becomes the input to the next._

## Prompt chain: Dashboard Chain

### Step 1: Expand: add the two missing screens
```
Build the next phase of this app in a strict sequence:
1. Add a screen "Mobile checkout load time". Show mobile vs. desktop checkout page load time, this week vs. last, and where mobile users drop off in checkout. Use numbers from the existing dataset.
2. Add a screen "Pause underperforming mobile ad sets". List the top 2 ad sets driving the mobile drop with spend, mobile CVR and change vs. last week, plus a "Confirm pause" button.
3. Navigation: the "Investigate" button on Home opens Mobile checkout load time. The "Pause" button on Home opens Pause underperforming mobile ad sets. Mobile checkout load time links to Pause underperforming mobile ad sets with "Site looks fine → pause the top 2 ad sets".

Build these in order so Mobile checkout load time is the anchor for Pause underperforming mobile ad sets. Match the existing Home screen's cards, spacing and type, and keep the sidebar and top bar on both new screens. Don't change Home or Mobile checkout campaigns.
```

### Step 2: Behavior: handle loading, empty and error states
```
Apply the following logic constraints to the Mobile checkout campaigns flow:
- Use skeleton rows for the ranked campaign table loading state (match the table's columns, show for ~1 second on load).
- If no data is present, show the empty state: "No paid social campaigns ran this week. Once campaigns are live, you'll see which ones are driving the mobile drop here."
- On fetch failure, trigger the error state: "We couldn't load campaign data. Refresh to try again — your dashboard numbers are unchanged." Include a "Try again" button that reloads the table.
- Add a URL parameter (?state=loading, ?state=empty, ?state=error) so each state can be previewed for testing.

Maintain the same design language throughout and tether all behavior strictly to these rules. Don't change any other screen.
```

### Step 3: Refine: polish one thing on one screen
```
The Home screen needs a professional Monarch-style polish.
1. Start by listing the 3 biggest gaps in typography and spacing compared to the attached Monarch dashboard screenshot.
2. Once you've identified those, resize the headers and update the recommended action buttons to match: Monarch's warm off-white background, white rounded cards with soft shadows, orange accent, and inline section titles with a muted subtitle. Rename the buttons to "Review campaigns", "Review & pause" and "Check load time".

Don't change anything else in the project or touch the underlying logic.
```

## Reusable techniques learned

- All steps: end every prompt with a scope guard ("Don't change X") so later prompts don't break earlier ones.
- Expand: tell the AI where the numbers come from, or it stops to ask or makes them up.
- Expand: say where the numbers come from; if the data doesn't exist, the tool will stop and ask (or invent it).
- Behavior: write the exact words for empty and error screens, and add ?state= so you can show them on demand.
- Refine: audit first, then change one element; fold Show & Swap feedback (CTA labels) into this step.

## What broke (and the fix)

_Where a single mega-prompt failed and chaining fixed it._

No load-time data: Lovable asked what to show, and I picked "site looks fine" to fit the story.
Orphan screens: the first draft didn't link from Home, so I added the Investigate and Pause links.
Error copy mismatch: it says "Refresh," but only the button works, so change the copy to "Try again below."

## Show & Swap read

_What my partner understood from my prompts with no explanation, and what I'll change._

- **What they said each prompt does:** N/A. Feedback was informal and live in class, so there are no written notes.
- **What they'd swap to reuse it:** N/A
- **What I'll tighten:** N/A
