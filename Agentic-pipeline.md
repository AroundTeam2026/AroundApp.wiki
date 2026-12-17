<!-- Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> -->

# The agentic pipeline

We write much of Around with AI coding agents, mainly Claude Code and OpenAI Codex. This page explains how a prompt becomes a merged PR, and who is responsible at each step.

The rule behind all of it is in [`AGENTS.md`](https://github.com/AroundTeam2026/AroundApp/blob/main/AGENTS.md): **you review the diff, and you own every line you submit.** "The agent wrote it" is not a defence.

```mermaid
flowchart LR
    A["Issue with a<br/>'Done when' list"] --> B["Prompt:<br/>goal, context, limits"]
    B --> C["Agent plans, codes<br/>and tests"]
    C --> D["Author reviews<br/>the diff"]
    D -->|not right yet| C
    D --> E["Pull request"]
    E --> F["CI and<br/>SonarCloud"]
    E --> G["A teammate<br/>reviews"]
    F -->|red| C
    G -->|comments| C
    F --> H["Merge"]
    G --> H
```

## What the agent works from

| File | What it gives the agent |
|---|---|
| [`AGENTS.md`](https://github.com/AroundTeam2026/AroundApp/blob/main/AGENTS.md) | The rules for every task: architecture, definition of done, tests, commits, code style |
| The GitHub issue | The goal, and the "Done when" list the work is checked against |
| [`pr-review/SKILL.md`](https://github.com/AroundTeam2026/AroundApp/blob/main/.github/skills/pr-review/SKILL.md) | The checklist for opening or reviewing a PR |
| [PR template](https://github.com/AroundTeam2026/AroundApp/blob/main/.github/pull_request_template.md) | What the description must say, AI help included |
| [`docs/`](https://github.com/AroundTeam2026/AroundApp/tree/main/docs) and the [README](https://github.com/AroundTeam2026/AroundApp#readme) | The Firestore schema, the architecture diagrams, and how to set up, test and deploy |

These files are in the repository, so every teammate's agent gets the same rules, whichever tool they use. When a rule changes, it changes in a PR, like code.

## From prompt to merged PR

### 1. Write the issue
A task is small enough for one reviewable PR, and its "Done when" list can be checked point by point. A vague issue gives a vague PR, with an agent even more than with a person.

### 2. Prompt the agent
The author gives the goal, the context, the acceptance criteria and the permissions. For example:

> Read AGENTS.md and issue #123. Find the code it touches and tell me your plan before you edit anything. Cover each "Done when" point with a test. Don't push: I'll read the diff first.

### 3. Agree on the plan
The agent reads the code and says what it will change. This is the cheapest moment to correct it: a wrong approach, a class that already exists, or a change that should be two PRs.

### 4. Code and test
The agent writes the code and its unit tests, then runs `./gradlew ktfmtCheck check` and fixes what fails. Tests use fakes or the Firebase emulators, never the real project.

### 5. Credit the AI
- A `Co-authored-by` line at the top of each file it helped write
- A `Co-authored-by` line at the end of each commit message
- The "AI help acknowledged" box in the PR

### 6. The author reviews the diff
Before opening the PR, the author reads the whole diff and makes sure they can explain it. Questions that catch the most:
- Does it do what the issue asks, and nothing else?
- What would have to break for each test to fail?
- Does the code it calls really exist and behave that way?
- Do the comments and the PR description match the code?

### 7. Automatic checks
[CI](https://github.com/AroundTeam2026/AroundApp/blob/main/.github/workflows/ci.yml) runs on every push to a PR: formatting, lint, unit tests, the Cloud Functions' tests and the device tests on an emulator. SonarCloud then reports issues and coverage; we ask for at least 95% line coverage on new code.

### 8. A teammate reviews
A teammate reviews every PR with the same checklist, whoever or whatever wrote the code. The author answers each comment, and can ask the agent for the fix, but reads that diff too.

### 9. Merge
`main` only accepts a PR with a green CI and one approval. A new push dismisses earlier approvals, so a fix made after the review is reviewed as well.

## Rules a machine checks

An agent can miss a written rule, so we let the build enforce what it can:

| Rule | What enforces it |
|---|---|
| Code is formatted | `ktfmtCheck` |
| No fake ends up in the APK | `checkNoFakesInMain`, part of `./gradlew check` |
| Only the app container builds repositories | `checkProvidersOnlyInContainer`, part of `./gradlew check` |
| Dependency versions don't change unnoticed | Gradle's dependency locking |
| Users only reach the data they may | `FirestoreRulesTest` and `StorageRulesTest`, on the emulators |
| Nothing reaches `main` unchecked | The `protect-main` ruleset |

The other rules, such as "ViewModels never import Firebase", are for the author and the reviewer to check.

## A real example: #824

[#819](https://github.com/AroundTeam2026/AroundApp/issues/819) asked for a reminder before a chat closes. [#824](https://github.com/AroundTeam2026/AroundApp/pull/824), written with Claude Code, added the Cloud Function that sends it.

1. **The first version was green.** It had its own tests, and CI passed.
2. **The review still found real problems:**
   - The function set no region, so it [would have run in the US](https://github.com/AroundTeam2026/AroundApp/pull/824#discussion_r4772137681), away from our database in Europe.
   - A transaction stops two overlapping runs from sending a reminder twice, but [no test would have failed without it](https://github.com/AroundTeam2026/AroundApp/pull/824#discussion_r4772137697).
   - The reminder records [would have outlived their chats](https://github.com/AroundTeam2026/AroundApp/pull/824#discussion_r4772137713).
3. **The fixes came with proof.** The new test was run once with the transaction removed: it failed, with 4 reminders instead of 2.
4. **The push dismissed the first approval.** The reviewer checked the fixes and approved again, and the PR was merged.

A green CI shows that the code passes its tests. It doesn't show that the tests check the right things, which is why a person reviews every PR.

## Your first task with an agent

1. Set up the project with the README's [Getting started](https://github.com/AroundTeam2026/AroundApp#getting-started).
2. Read `AGENTS.md` yourself: you'll be checking the agent against it.
3. Check that your tool loads `AGENTS.md` by asking it for our commit format. If it doesn't know, tell it to read the file.
4. Pick a small issue, and start with a prompt like the one in step 2.
5. Before opening the PR, have the agent go through `.github/skills/pr-review/SKILL.md`, then read the diff yourself.

If an agent keeps making the same mistake, propose a rule for `AGENTS.md`, or better, a check that fails.
