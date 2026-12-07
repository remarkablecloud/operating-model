# Design package: {{PROJECT}}

Produced by the Designer in the design session (`DESIGN-PHASE.md`), read by the architect at kickoff (`../KICKOFF.md`). Every section is filled; "not now, because ..." is an answer, a blank is not.

**Founder:** {{FOUNDER}}. **Date of "go":** {{DATE}}. **Design session:** {{LINK OR FILE}}.

## 1. The goal
What success is, measured how, by when. The pre-mortem: why this could fail, and what we do about each reason.

## 2. The users
Who, what they do today instead, why they switch, what they pay.

## 3. The market
Competitors and alternatives, each with what they do well and badly and what users complain about (sources and dates). The positioning: where this project leads rather than follows.

## 4. The first release
The features (the smallest version that reaches the goal), each with its acceptance in one sentence and how it will be checked: what is run or looked at, and the result that proves it. "It works" is not a check. In an Auto run each acceptance is written as scenarios in `scenarios/` (section 15). What is left out and why. What comes after, in order.

## 5. The look
Mockups (files in `mockups/`): landing, first screen after sign-up, the main working screens, settings, billing. The visual style and the tone of the copy; the languages.

## 6. The journey and onboarding
The user journey from first contact to a paying, returning user (`journey.md` or an image). Onboarding step by step, with the first value moment marked; where users drop off and what catches them.

## 7. The business model
Prices, cost per user, margin, the free tier and its abuse limits, payments and refunds.

## 8. The architecture
Stack, hosting, data, integrations and vendors, build-versus-buy, environments. Which of these are **locked** (they become CLAUDE.md's locked decisions).

## 9. Security, abuse, privacy and legal
Accounts and authentication, secrets, permissions, fraud and rate limits, personal data and retention, terms and privacy, regulated data, licenses.

## 10. Operations and metrics
Deploys and rollback, backups, monitoring, support, the release rhythm. The metrics from day one and where they are read.

## 11. Risks
Each risk, its mitigation, and the signal that it is happening.

## 12. Decisions taken
D1, D2, ... each with who, the reasoning (options weighed, the deciding facts, why) and the signal to revisit. They keep their numbers at kickoff.

## 13. Open questions
Each with who decides it and whether it blocks the first release. They become pending decisions at kickoff. In an Auto run none is left open: each has an answer, or a default the architect applies (section 15).

## 14. Constraints for the build
The profile (Full or Lite) and the run mode (Attended or Auto). Budget (vendor and model spend ceilings), the founder's model quota and its reset, the deadline if any, the founder's availability for decisions.

## 15. The Auto run
Only when the run mode is Auto; otherwise "not used". See `DESIGN-PHASE.md`, "Closing the design for an Auto run".
- **Standing answers:** the decisions foreseen for the build, each a founder decision with its D number in section 12.
- **Defaults:** each question of section 13 with the answer the architect applies, why, and the signal to revisit it.
- **Scenarios:** `scenarios/`, one file per feature, in the shape of `SCENARIO-TEMPLATE.md`; each scenario gives the starting state, the action, the expected result and where it runs.
- **Holdout scenarios:** where they are kept (a place neither the Coders' user nor the architect can read) and the identity the verifier runs under. Never in this package or the repository.
- **Stop conditions:** the spend that stops the run, the number of parked cards that stops it, a holdout failing twice on the same feature, an escape in production, the date by which the run must be done.
- **Releases:** what reaches development on its own (normally every merge), what may reach production on a train without the founder, and what waits for the founder (the founder-gated list always waits).
- **Done:** what ends the run (normally every card of the first release Done and every scenario and holdout passing on development) and where the run report goes.
- **Pre-flight:** the date it ran, and "no questions left".
