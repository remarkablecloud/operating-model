# Changelog

## 1.3.0

The Auto run mode: design and decide everything first, say "start", and let the build run unattended to a run report.

- Run modes, Attended (as before) and Auto, independent of the Full and Lite profiles (`OPERATING-MODEL.md`, "Run modes"; `CLAUDE.md` values).
- The design phase closes the design for an Auto run: every open question answered or given a default, standing answers for foreseeable decisions, success written as runnable scenarios, holdout scenarios kept outside the repository, the run's envelope, and a pre-flight that reads the package as the architect will (`DESIGN-PHASE.md`; `DESIGN-PACKAGE.md`, new section 15).
- A readiness gate before kickoff refuses to start an Auto run with anything missing, and sends the list back to the design session (`KICKOFF.md`).
- During the run: standing answers first, assumptions logged and counted, founder decisions park their card and not the run, a verifier runs the holdouts on development after each milestone, stop conditions set `hold` by themselves (`OPERATING-MODEL.md`; the heartbeat).
- At the end: a run report, and a design retro that turns every assumption, parked decision and failed holdout into a proposed standing answer, checklist question or scenario. Misses per run join the measures.
- New files: `design/SCENARIO-TEMPLATE.md` (scenarios and holdouts, with an example), `paseo/verifier-prompt.txt` (the verifier's run), `templates/skills/run-report/` (the run report and the design retro). The Verifier profile runs as its own Unix user, and the holdouts sit in a directory only that user can read (`paseo/README.md`).
- Skills: `ask-decision` checks standing answers first and parks instead of stopping; `write-brief` draws every check from a scenario ID; `morning-report` adds assumptions, parked cards, verifier counts and stop conditions; `weekly-retro` turns a repeated assumption into a standing answer.
- Not yet: `tools/tick-state.sh` does not report the stop conditions; the architect reads them from `docs/DESIGN.md`.

Upgrading: nothing changes for a project that stays Attended. To run one Auto, add "Run mode", HOLDOUT_LOCATION and VERIFIER_IDENTITY to its `CLAUDE.md`, fill section 15 of its design, and pass the readiness gate.

## 1.2.0

The outcome is checked by someone who did not build it. Suggested by a reader of the public template.

- Acceptance checks: the architect writes one per item in the brief, before any code, saying where it runs; the Coder makes it pass and never changes it (`write-brief`, `CLAUDE.md`).
- Evidence: an exercised item in the close-out and the pull request carries the command and output, the request and response, or a screenshot; a statement alone goes back (`close-out`, `review-merge`, the pull request template).
- The architect runs the acceptance checks itself on a clean checkout of the pull request before merging, never in the Coder's worktree (`review-merge`).
- Production: the carried cards' acceptance checks join the quick checks after each train; a failure rolls back and opens an Urgent Bug linked to the card (`release-train`).
- Escapes: Bugs traced to a card that passed review are a measure, have a "Shipped by" field on the Bug form, and every one is looked at in the retro (`weekly-retro`, `morning-report`).
- The design package asks how each feature's acceptance will be checked.

Upgrading: briefs written before 1.2.0 have no acceptance checks; add them when a draft brief is next filled, not to cards already in progress.

## 1.1.0

From the first project that adopted 1.0.0.

- CI: the merge queue is the default where the repository has one (MERGE_QUEUE); "merge main before the last push" remains for repositories without it.
- A question to the founder stays visible: agents write on cards while one is open, every question carries the line the founder can type to answer it, and the heartbeat's last line repeats open questions.
- Never end a turn while a background command is running (CLAUDE.md, the close-out).
- Development mirrors production after every train: the release and the reference data, never customer data or secrets.
- Briefs are written ahead for the next cards (MAX_CODERS plus two).
- A `hold` mode beside `pause`: finish what runs, report, start nothing new. `tick-state.sh` reports `mode`.
- Two memories: an agent's private memory is for its own procedures only; shared knowledge goes in `docs/memory/`.

## 1.0.0

The first project-neutral version.

- Every project-specific name, id, host and number is a placeholder or a configuration value.
- `CLAUDE.md` is short and split by role; `OPERATING-MODEL.md` is copied unchanged into a project instead of pasted into `CLAUDE.md`.
- Procedures are skills (`templates/skills/`), loaded only when needed: write-brief, close-out, ask-decision, review-merge, morning-report, release-train, weekly-retro.
- The heartbeat is a short dispatcher over `tools/tick-state.sh`; a quiet tick ends in one line.
- Project memory (`templates/memory/`): Coders report what they learned in the close-out and propose memory rows in the pull request; the architect reviews them.
- The weekly retro reads the week's close-outs, guard log and reviews, and proposes changes to memory and to the rules, with evidence.
- Decisions keep one numbering (D1, D2, ...) from the design session on.
- Agent identities and the architect's restricted production access are kickoff prerequisites.
- Lite profile for small projects.
- Tools read `tools/board.json`; `board-setup.sh`, `tick-state.sh` and the pull request template added; the Coder guard reads a configuration file.
