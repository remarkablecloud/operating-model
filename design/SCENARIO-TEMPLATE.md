# Scenarios: {{FEATURE}}

Used in an Auto run (`DESIGN-PHASE.md`, "Closing the design for an Auto run"). One file per feature of the design package's section 4: the visible scenarios go in `scenarios/` beside the package and become `docs/scenarios/` at kickoff; the holdout scenarios go to HOLDOUT_LOCATION and never enter the repository.

A scenario says what a user does and what they see, not how the code works, so it stays true whatever the build chooses.

**Feature:** {{FEATURE}} (section 4). **Acceptance:** {{THE ONE-SENTENCE ACCEPTANCE FROM SECTION 4}}.

## S-{{FEATURE-ID}}-1. {{SHORT TITLE}}

- **Where:** a clean checkout of the pull request, development (say what development lacks), or production after the train (read-only checks only).
- **Given:** the starting state, concrete: which accounts, which data, which settings.
- **When:** the action, as a user or a client of the product would take it.
- **Then:** the expected result, observable and measurable: what appears, what is stored, within how long, and what must not happen.
- **Evidence:** what the check keeps to prove it: the request and response, the command and its output, a screenshot.

## Rules

- **One behavior per scenario.** A scenario that checks three things fails without saying which.
- **Concrete values.** "A valid address" is not a starting state; "new-user-01@{{TEST_DOMAIN}}, never registered" is.
- **At least one failure path per feature:** wrong input, no permission, the vendor down, the limit reached.
- **Holdouts** are named H-{{FEATURE-ID}}-n and follow the same shape. They test the same feature from a different angle than the visible ones: another kind of user, an edge value, an unusual order of steps, a second visit. A holdout that copies a visible scenario catches nothing.
- **No secrets.** Test accounts are named here; their credentials live with whoever runs the check (the architect for visible scenarios, the verifier for holdouts).
- **Stable IDs.** A scenario keeps its ID for the life of the project. A holdout that failed and was shown keeps its H ID when it moves into `docs/scenarios/`.

## Example

This is a template example, not a real feature.

### S-SIGNUP-1. A new address signs up and reaches the first screen

- **Where:** development (no real mail delivery: the mail is read from the development mail catcher).
- **Given:** the address new-user-01@{{TEST_DOMAIN}} has never registered.
- **When:** the user opens the sign-up page, enters the address and a password of 12 characters, and follows the link in the confirmation mail.
- **Then:** the confirmation mail arrives within 60 seconds; the link opens the first screen with an empty project named "My first project"; one account row exists for the address, and no second mail is sent.
- **Evidence:** the mail catcher entry with its time, a screenshot of the first screen, the account count for the address.

### H-SIGNUP-1. (A holdout, shown here only to illustrate the shape)

- **Where:** development.
- **Given:** the address returning-user-01@{{TEST_DOMAIN}} signed up yesterday and never confirmed.
- **When:** the user signs up again with the same address.
- **Then:** no second account is created, a fresh confirmation mail arrives within 60 seconds, and the old link no longer works.
- **Evidence:** the account count for the address, both mails with their times, the response of the old link.
