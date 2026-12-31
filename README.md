# Skill Garden 🌱

19 Claude Code skills for my daily development work: building, reviewing, debugging and writing things up. Packaged as a plugin, so you can install all of them with two commands.

The skill instructions are written in Norwegian.

## Install

```bash
claude plugin marketplace add DevrMichael/skill-garden
claude plugin install skill-garden@skill-garden
```

Run a skill by name, for example `/skill-garden:review-code`, or describe what you need and Claude picks the matching skill.

## How I think about them

- **Understand before changing.** `diagnose-bugs` looks for the root cause, not the symptom. `resolve-merge-conflict` reads the intent behind both sides before touching anything.
- **Verify, don't assume.** `implement` writes the test first and type checks along the way. `research` goes to primary sources.
- **A human has the last word.** Skills that reply to people, such as `answer-pr-comments` and `answer-conversation`, write a draft. I send it.

## Skills

### Build

| Skill | What it does |
| --- | --- |
| `implement` | Builds a task test-first, then runs `review-code` until it passes |
| `review-code` | Reviews changes for correctness, security, performance and simplicity |
| `refactor-code` | Finds ways to make code easier to maintain without changing behaviour |
| `write-tests` | Adds tests for existing code, covering real behaviour and edge cases |
| `test-components-responsive-devices` | Checks UI on iOS and Android simulators in different sizes |

### Debug and maintain

| Skill | What it does |
| --- | --- |
| `diagnose-bugs` | Reproduces, isolates and finds the root cause of a bug |
| `debug-production-issue` | Stops the damage first, then finds the cause from logs and monitoring |
| `understand-codebase` | Maps architecture, data flow and entry points in an unfamiliar repo |
| `audit-dependencies` | Judges whether an upgrade is safe: merge, merge with conditions, or wait |
| `batch-cleanup` | Lists dead code, test gaps and unused dependencies, by priority |

### Pull requests and collaboration

| Skill | What it does |
| --- | --- |
| `describe-pr` | Writes a PR description a reviewer can follow without context |
| `answer-pr-comments` | Works through review comments one at a time |
| `answer-conversation` | Drafts a reply that matches the tone of a thread |
| `resolve-merge-conflict` | Resolves conflicts while keeping what both sides meant to do |

### Plan, learn and document

| Skill | What it does |
| --- | --- |
| `sharpen-plan` | Challenges a plan with hard questions before anything is built |
| `research` | Answers technical questions from official docs, specs and source code |
| `teach` | Explains a topic well enough that you can explain it to someone else |
| `thread-to-spec` | Turns a long discussion into a short spec with open questions |
| `write-doc-to-notion` | Writes a document and finds the right place for it in Notion |

## Structure

```
.claude-plugin/    plugin and marketplace manifests
skills/<name>/     one SKILL.md per skill
```

Each skill is plain Markdown. Open one to see exactly what Claude is told to do, or copy it and adjust it to your own way of working.
