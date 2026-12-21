# Prototype (v3): The Build That Tests the Hypothesis

> Module 2 · Validation. The prototype is a hypothesis test, not a demo.

## Link 
- M1: https://the-dashboard-nobody-reads.lovable.app
- M2: https://channel-pulse-atlas.lovable.app

_____

## What it tests

_Tie it back to the validation brief: which assumption does this prototype put in front of a user?_

The data is all there, but users can't find the insight, so they bounce.

## Context injected (no placeholders)

- **Real user quotes (shaped the build, not shown in the UI):** “I open it, see twelve charts, and have no idea which one I'm supposed to act on. So I close it.” / “It tells me *what* happened but never *what to do about it*. I still export to a spreadsheet to think.”
- **Problem metrics (shaped the build, not shown in the UI):** 60% bounce rate: sessions under 15s with no interaction. / 12 charts on the default landing view. / 74% of users export to a spreadsheet to actually analyze.
- **Domain metrics on screen (fictional dataset):** Conversions 1,501 (down 22%) / Mobile checkout CVR 40.1% (down 27%) / Desktop checkout CVR 65.1% (flat) / CPA $35.49 (up 27%).

## Iteration log (v1 → v3)

| Version | Change | Why |
|---|---|---|
| v1 | First build from the context-injected prompt, on my M1 design. 3 hero metrics plus a takeaway, then action cards, then a quieter secondary dashboard, with a drill-down from the primary action. Why: to test whether a metrics → actions hierarchy gets users to act within 15 seconds. | Test whether showing metrics first and actions second gets users to act within 15 seconds. |
| v2 | Added a left sidebar with filters and secondary actions. Why: users can check the data without losing focus on the main action. | Let users check the data without pulling focus from the main action. |
| v3 | Replaced hardcoded numbers with a consistent fictional marketing dataset. Why: the numbers needed to feel real and add up across screens. | Make the numbers feel real and add up across screens. |
