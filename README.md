# ai-investigate

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code) for multi-agent debugging and root cause analysis across codebases.

## Why

Complex bugs don't live in one file. They span repos, runtimes, and layers. Debugging them means correlating diagnostic dumps with source code, tracing retention chains to disposal methods, and checking if cleanup paths are actually called. Doing this manually across two large codebases takes hours.

This skill deploys parallel AI agents — one per data source — to search, analyze, and correlate findings simultaneously, then synthesizes them into a validated hypothesis. It keeps the human in the loop: **the skill investigates, it does not implement fixes.**

## What It Does

1. **Shift-left preparation** — Validates your context brief before deploying agents. Ensures you have diagnostic artifacts, repo paths, repro steps, and prior attempts assembled.
2. **Parallel investigation** — Spawns one agent per data source (diagnostic dumps, repos, existing branches). Falls back to single-agent mode if teams aren't available.
3. **Real-time investigation log** — Documents every finding, decision, and dead end as the investigation progresses.
4. **Root cause synthesis** — Correlates findings across sources. Maps diagnostic output to source code locations.
5. **Validated hypothesis** — Produces a formal hypothesis document with evidence, confidence levels, and a validation plan.
6. **Cross-model review** — Nudges you to validate the hypothesis with GPT and Gemini via [`/crossmodel-review`](https://github.com/ktundwal/crossmodel-review).
7. **Human handoff** — Presents findings and suggested next steps. You decide what to implement.

## The Preparation Multiplier

The quality of agent output is directly proportional to the quality of your brief. A few minutes of preparation saves hours of unfocused searching.

**What makes a good brief:**

| Element | Impact |
|---------|--------|
| **Diagnostic artifacts** (heap dumps, logs, traces) | Agents get concrete search targets instead of guessing |
| **Specific repro steps** | Agents understand the exact scenario |
| **Repo paths + correct branches** | Wrong branch = wasted investigation |
| **What's already been tried** | Prevents agents from retreading old ground |
| **Screenshots / visual evidence** | Agents can read images and extract details |

## Install

### Per-project

```bash
mkdir -p .claude/skills
git clone https://github.com/ktundwal/ai-investigate .claude/skills/ai-investigate
```

### Personal (all projects)

```bash
git clone https://github.com/ktundwal/ai-investigate ~/.claude/skills/ai-investigate
```

## Usage

```
/ai-investigate context.md
```

Or just:

```
/ai-investigate
```

The skill will look for `context.md` in the current directory, or help you create one.

## Context Template

Create a `context.md` with:

```markdown
# Problem Statement

{What is broken? Be specific.}

## Repro Steps

1. {Step}
2. {Step}
3. {Expected vs actual behavior}

## Diagnostic Artifacts

- {heap-dump.html — retention chain data}
- {screenshot.png — visual evidence}
- {error.log — relevant log output}

## Repos Involved

- {repo-name} at {/path/to/repo} (branch: {branch-name})

## What's Already Been Tried

- {Existing branches, prior investigations, ruled-out hypotheses}

## Success Criteria

- {What does "done" look like?}
```

## What It Produces

| Artifact | Purpose |
|----------|---------|
| `investigation-log.md` | Full audit trail: findings, decisions, dead ends |
| `hypothesis.md` | Validated root cause analysis with evidence and confidence levels |
| `crossmodel-review-synthesis.md` | Independent review from GPT + Gemini (if run) |

## What It Does NOT Do

- **Does not implement fixes** — The hypothesis describes what needs to change, not how
- **Does not create PRs** — You review the evidence and decide what to build
- **Does not make judgment calls** — It presents findings; you assess risk and priority

The skill's job ends at validated hypothesis. The human decides what to do next.

## Companion Skills

- [`session-learnings`](https://github.com/ktundwal/session-learnings) — Capture the investigation as portable artifacts (run after investigating)
- [`crossmodel-review`](https://github.com/ktundwal/crossmodel-review) — Independent validation from GPT and Gemini
- [`presentation-skills`](https://github.com/ktundwal/presentation-skills) — Create a presentation deck from your findings

## License

MIT
