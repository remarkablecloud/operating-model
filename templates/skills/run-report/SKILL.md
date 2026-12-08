---
name: run-report
description: Architect only, Auto run mode. Use when the run's "done" in docs/DESIGN.md section 15 is met (the full report and the design retro), or when a stop condition has put the run on hold (the short report).
---
# The run report

In an Auto run the founder does not follow the build; this report is what they read instead. Write it once when the run is done, and in its short form each time a stop condition puts the run on hold. Numbers are read, not remembered: from the board, the decision log, the verifier's issues, the CI, the billing pages, the clock.

## 1. Gather

- `docs/DESIGN.md`, sections 4 and 15: the features, the budget, the stop conditions, "done".
- The board: every card of the first release with its status, and the Needs Attention cards.
- `docs/DECISIONS.md`: the decisions marked **assumption** since the run started, and how many choices each standing answer covered.
- `docs/DECISIONS-PENDING.md`: the parked decisions, how long each has waited and what each blocks; the founder-gated releases waiting.
- The verifier's issues ("Verifier, ..."): each holdout's result and evidence. `docs/scenarios/`: each visible scenario's last result.
- Spend and hours against the budget; estimate against actual; escapes; every `hold` set during the run and why.

## 2. Write it

A new issue, "Run report, <date>", pinned, and mailed to the founder with the same subject. In this order:

1. **Result:** done, or stopped by which condition, with its numbers. One paragraph the founder can read in a minute.
2. **What was built:** per feature, its cards done out of the total, its scenarios and holdouts passing out of the total, and where it runs (development, production).
3. **What waits on you:** every parked decision in its four parts with the line the founder can type to answer it, and every founder-gated release, ordered by how much each unblocks.
4. **Spend and time:** model and vendor spend against the budget, hours against the estimates, CI minutes.
5. **Assumptions:** every one, with its D number and one line, so the founder can reverse any of them with a word.
6. **Holdouts:** the results; each failed one with its Bug card and the note that it is now in `docs/scenarios/`.
7. **Stops:** each `hold` during the run, why, and how it was cleared.

## 3. The design retro (full report only)

Every assumption, parked decision and failed holdout is something the design did not foresee. For each, propose one line of one kind:

- **a standing answer**, when the same kind of choice will come again;
- **a checklist question** for the design phase, when the design should have asked it;
- **a scenario**, when success was not written down.

Each line carries its evidence (the D number, the card, the holdout ID) and its scope: this project only (it goes into `docs/DESIGN.md` for the next run) or every project (a card labeled `operating-model`, for the founder to carry to the operating model's repository). Put the lines on one card in Needs Attention, "Design retro, <date>", in the four parts of a decision; the founder accepts or rejects each. End with the misses of this run (assumptions, parked decisions, failed holdouts) against the last run's, when there was one.

## 4. After

Make sure `hold` is set on the pinned "Pause" issue. Post the report's first part and the typed answer lines in the chat. Nothing new starts until the founder removes `hold`. A new run on the same project starts with a new pre-flight on the updated design.

## The short form (a stop condition)

Only parts 1 and 3 of section 2, plus what the run would do next once the founder clears the condition. No design retro.
