# Changelog

## 1.3.0

The founder's profile travels between projects. From the second project, which started without the first project's months of corrections.

- `templates/FOUNDER.md`: how the founder works with an architect (decisions, candor, his time, spend, safety, how work is run), in his own words; kept in the project's private repository and read at every session's start (`KICKOFF.md`, `README.md`).

Upgrading: copy the founder's filled profile from another of his private repositories into `docs/FOUNDER.md`, or fill the template with him.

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
