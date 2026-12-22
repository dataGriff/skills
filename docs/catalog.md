# Skill catalog

Seven skills in four families. You do not run them by hand: an agent
picks a skill when your request matches its description, so ask for the
outcome ("mock this API with Microcks", "slice this epic"). Most tasks need one skill. Families exist because some
work runs through several in order, and so you can install only what
you use.

## Using a skill

- **Ask for the outcome.** The trigger is the description; the phrases in
  the "Use when" column below are the ones that match.
- **Name it to force it.** "Use the microcks skill on this spec", or
  `/microcks` in Claude Code. Do this when two skills could fit, or
  when a skill did not trigger.
- **Give it a scope.** A path, a PR or a diff instead of "the repo": the
  audit skills cost tokens in proportion to what they read.
- **Follow the hand-offs.** Each skill names its neighbours ("Writing the
  spec itself is openapi-authoring's job"); when it says to, run the next one.

## Install only what you use

Every installed skill's name and description load into every
conversation, whether or not it triggers. Install the families you work
in:

```bash
task install:skills GROUP=repo            # one family
task install:skills GROUP=api,data        # several
task install:skills SKILLS=microcks       # single skills; combines with GROUP
```

The Claude Code plugin (`/plugin install datagriff-skills@datagriff`)
installs everything. [install.md](install.md) covers agents and
uninstalling.

## Moved to the hungovercoders marketplace

Ten skills whose evals showed lift over the baseline now live in
[hungovercoders/agent-standards](https://github.com/hungovercoders/agent-standards):
`repo-health`, `bus-factor`, `repo-consistency-checker`, `repo-declutter`,
`repo-optimization`, `openapi-authoring`, `asyncapi-authoring`,
`api-security`, `odcs-authoring` and `requirements-to-gherkin`. Install
them from there. The skills below hand off to them by name.

A skill here moves too once a harder eval shows it makes a difference.

## API testing — `GROUP=api`

| Skill | Use when |
|---|---|
| `microcks` | you need a mock API, fake endpoints or sample events, or to check a running implementation conforms to its spec |

## Data contracts — `GROUP=data`

| Skill | Use when |
|---|---|
| `datacontract-cli` | linting, testing data against, exporting or importing a contract with the `datacontract` CLI |

## BDD — `GROUP=bdd`

| Skill | Use when |
|---|---|
| `gherkin-feature-authoring` | writing or reviewing `.feature` files |
| `cucumber-js-automation` | making Gherkin scenarios run in a JavaScript or TypeScript project |

Write the scenarios, then automate them.

## Planning and writing — `GROUP=practice`

| Skill | Use when |
|---|---|
| `goldratt-4-questions` | deciding whether to adopt a technology, or why an adopted one is not paying off |
| `work-breakdown` | a piece of work or a PR is too big and needs slicing into shippable units |
| `orwell-prose` | prose outside a repo (an essay, email or article) is wordy or reads as AI-written |

These are independent. A common chain: decide with
`goldratt-4-questions`, slice the work with `work-breakdown`, and edit
the write-up with `orwell-prose`.
