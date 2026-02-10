---
name: ai-investigate
description: "Multi-agent investigation playbook for complex debugging and root cause analysis across codebases. Spawns parallel agents, maintains an investigation log, produces a validated hypothesis, and runs cross-model review. Designed to keep the human in the loop."
argument-hint: "[path-to-context.md]"
allowed-tools: Bash Read Write Edit Glob Grep AskUserQuestion Task TeamCreate TeamDelete TaskCreate TaskUpdate TaskList TaskGet SendMessage Skill
---

# AI Investigate — Multi-Agent Debugging Playbook

A structured investigation workflow for complex bugs that span multiple codebases, data sources, or systems. Deploys parallel agents to search, analyze, and correlate findings, then synthesizes them into a validated hypothesis for the human to act on.

**This skill investigates. It does not implement fixes.** The human reviews the validated hypothesis and decides what to do next.

The user invokes this skill as `/ai-investigate [path-to-context.md]`. The path is available as `$ARGUMENTS`.

## Philosophy

The quality of investigation output is directly proportional to the quality of the brief. This skill front-loads preparation — ensuring the human has assembled diagnostic artifacts, repo locations, repro steps, and prior attempts BEFORE any agents are deployed. A few minutes of preparation saves hours of unfocused searching.

## Workflow

### Phase 1: Context Assembly (Shift-Left)

This is the most important phase. Do not skip or rush it.

#### 1a. Check for context.md

If `$ARGUMENTS` is provided, read that file as the context brief.

If not provided, look for `context.md` in the current working directory.

If no context file exists, tell the user:

> "A good investigation starts with a good brief. Let me help you create a `context.md` before we begin."

Then walk through each section below using AskUserQuestion, and write the resulting `context.md` to the current directory.

#### 1b. Validate the brief

Read the context file and check for these elements. For each missing element, ask the user to provide it:

**Required — investigation cannot start without these:**

| Element | Why It Matters |
|---------|---------------|
| **Problem statement** | "What is broken?" — specific, not vague. "Objects leak after closing popout window" not "something is slow" |
| **Repro steps** | Numbered, specific steps to reproduce. Agents need to understand the exact scenario |
| **Repos involved + branches** | Full paths to cloned repos and which branch to investigate. Wrong branch = wasted investigation |

**Strongly recommended — dramatically improves results:**

| Element | Why It Matters |
|---------|---------------|
| **Diagnostic artifacts** | Heap dumps, crash logs, retention chains, error traces, performance profiles — concrete data agents can analyze, not just symptoms |
| **Screenshots / visual evidence** | Screenshots of error states, profiler output, diagnostic tools — agents can read images |
| **What's already been tried** | Existing fix branches, prior investigations, hypotheses that were ruled out — prevents agents from retreading old ground |
| **Bug/issue ID and link** | For traceability and PR references |

**Optional but helpful:**

| Element | Why It Matters |
|---------|---------------|
| **Success criteria** | "Find the root cause" vs "Find and fix" vs "Triage and prioritize" — sets the scope |
| **Affected components / keywords** | Class names, function names, error messages — gives agents starting points for search |
| **Environment details** | OS, runtime version, feature flags — context that affects behavior |

For each missing required element, stop and ask the user. For missing recommended elements, nudge:

> "Diagnostic artifacts (heap dumps, logs, traces) dramatically improve investigation quality. Do you have any to include?"

Once the context is validated, summarize what you have and confirm with the user before proceeding.

#### 1c. Prepare supporting files

Ensure any referenced files (diagnostic dumps, screenshots, logs) are accessible at the paths mentioned in context.md. If a file is missing, ask the user to provide it.

### Phase 2: Investigation Setup

#### 2a. Create investigation log

Create `investigation-log.md` in the current working directory. Start it with:

```markdown
# Investigation Log

## Context
- **Problem:** {from context.md}
- **Bug/Issue:** {ID if provided}
- **Repos:** {list with branches}
- **Date:** {today}

## Phase 1: Context Assembly
- Context brief validated with {N} artifacts
- {summary of what we have to work with}

## Phase 2: Investigation
```

This log will be updated in real-time as the investigation progresses. Every finding, decision, and dead end gets recorded here.

#### 2b. Switch repos to correct branches

For each repo mentioned in context.md, verify it's on the correct branch:

```bash
cd <repo-path> && git branch --show-current
```

If on the wrong branch, ask the user before switching:

> "Repo {name} is on branch {current}. Context says {expected}. Switch to {expected}?"

#### 2c. Plan agent deployment

Based on the context, determine what agents to spawn. The pattern: **one agent per data source**.

Common configurations:

| Data Sources | Agent Plan |
|---|---|
| 1 diagnostic dump + 1 repo | 2 agents: dump-analyzer + repo-explorer |
| 1 diagnostic dump + 2 repos | 3 agents: dump-analyzer + repo-1-explorer + repo-2-explorer |
| 1 diagnostic dump + 2 repos + existing fix branch | 4 agents: dump-analyzer + repo-1-explorer + repo-2-explorer + branch-checker |
| Multiple log files + 1 repo | 2-3 agents: log-analyzer(s) + repo-explorer |

Present the agent plan to the user:

> "I'm planning to deploy {N} agents in parallel:
> - **{name}**: {role} — analyzing {data source}
> - **{name}**: {role} — searching {repo} for {what}
> - ...
>
> Does this look right?"

Wait for user confirmation before spawning.

### Phase 3: Parallel Investigation

#### 3a. Spawn agents

Create a team and spawn the planned agents. Each agent gets a focused brief:

**For diagnostic dump analyzers:**
- Read the dump file thoroughly
- Extract retention chains, error timelines, affected sessions, event correlations
- Identify the specific objects/types that are leaked/broken/failing
- Report: what is retained, by whom, through what chain

**For repo explorers:**
- Search for the class names, function names, and keywords from the diagnostic analysis and context.md
- Identify lifecycle methods (init, dispose, cleanup, destroy, close, unmount)
- Check for empty or incomplete cleanup methods
- Check for ESLint/linter suppressions — often a smoking gun
- Check for feature flags gating cleanup behavior
- Check for documented known issues in code comments
- Report: relevant files with line numbers, disposal patterns, potential root causes

**For existing branch/fix checkers:**
- Diff the fix branch against the base
- Identify what the existing fix addresses and what it doesn't
- Report: what's fixed, what's still missing

Give each agent clear boundaries: analyze and report, don't implement.

#### 3b. Monitor and log

As agents report back, update `investigation-log.md` with their findings under a new phase section for each agent's report. Include:
- What the agent searched
- Key findings with file paths and line numbers
- Evidence (code snippets, retention chain excerpts)

#### 3c. Shut down agents

As each agent completes, send a shutdown request. Don't leave idle agents running.

### Phase 4: Synthesis

This is the team lead's job — connecting findings across sources. Agents search; the lead synthesizes.

#### 4a. Cross-source correlation

Map findings from the diagnostic analysis to the source code. This is typically the breakthrough moment. Create a correlation table:

```markdown
## Cross-Source Correlation

| Diagnostic Finding | Source Code Location | Connection |
|---|---|---|
| {object/type from dump} | {file:line from repo} | {how they connect} |
```

#### 4b. Identify root cause chain

Trace the full chain from symptom to root cause:

```markdown
## Root Cause Chain

1. {Trigger event}
2. {What happens in the code}
3. {What should happen but doesn't}
4. {Why it doesn't happen}
5. {The root cause}
```

#### 4c. Prioritize findings

Separate proven findings from speculative ones:

- **Proven** — Direct evidence (code shows empty cleanup, linter suppression, documented known issue)
- **Likely** — Strong correlation but needs verification
- **Speculative** — Possible contributing factor, needs investigation

Update `investigation-log.md` with the full synthesis.

### Phase 5: Hypothesis Document

#### 5a. Write hypothesis.md

Create `hypothesis.md` in the current working directory. Use the hypothesis template structure:

```markdown
# Hypothesis: {Title}

## Bug / Issue
{ID, title, link}

## Summary
{2-3 sentences: what happens, when, impact}

## Root Cause Analysis

### Primary Cause
{What and where, with file paths and line numbers}

**Evidence:**
{Code snippets, retention chains, error outputs}

### Why This Causes the Problem
{Step-by-step chain from cause to symptom}

### Contributing Factors
{Table of secondary factors with status and impact}

## Identified Issues (Prioritized)
1. **HIGH**: {Proven root cause}
2. **MEDIUM**: {Likely contributing factor}
3. **LOW**: {Speculative issue}

## Proposed Fix Direction
{High-level description of what needs to change — NOT implementation code}

## Evidence Confidence
- **High confidence:** {what's proven}
- **Medium confidence:** {what's likely}
- **Speculative:** {what needs more investigation}

## Validation Plan
- [ ] {How to verify the root cause}
- [ ] {How to prove a fix works}
```

**Important:** The hypothesis describes what needs to change at a high level. It does NOT include implementation code. The human decides how to implement.

### Phase 6: Cross-Model Review

#### 6a. Nudge for cross-model review

Tell the user:

> "The hypothesis is ready. **Strongly recommended:** run `/crossmodel-review hypothesis.md` to get independent validation from GPT and Gemini before you act on these findings. Cross-model review catches blind spots — in our experience, different models find different gaps."
>
> - **Run cross-model review** (Recommended)
> - **Skip** — I'm confident in the findings

If the user chooses to run it, invoke `/crossmodel-review hypothesis.md`. Save the synthesis as `crossmodel-review-synthesis.md`.

If crossmodel-review skill is not installed, tell the user:

> "Install the crossmodel-review skill for independent validation: `git clone https://github.com/ktundwal/crossmodel-review ~/.claude/skills/crossmodel-review`"

#### 6b. Incorporate review feedback

If cross-model review was run, update `hypothesis.md` with a new section:

```markdown
## Cross-Model Review

### Agreements (High Confidence)
- {Points both models confirmed}

### Disagreements (Needs Judgment)
- {Points where models diverged — flag for human decision}

### Additional Actions Identified
- {New items surfaced by reviewers}
```

Update `investigation-log.md` with the review results.

### Phase 7: Handoff to Human

Present the findings to the user clearly:

> "**Investigation complete.** Here's what I found:"
>
> **Root cause:** {1-2 sentence summary}
>
> **Confidence:** {High/Medium/Low} — {why}
>
> **Files involved:**
> - {file:line — what's wrong}
>
> **Artifacts produced:**
> - `investigation-log.md` — Full investigation trail
> - `hypothesis.md` — Validated root cause analysis
> - `crossmodel-review-synthesis.md` — (if review was run)
>
> **Suggested next steps:**
> 1. Review the hypothesis and evidence
> 2. Decide on implementation approach
> 3. Consider running `/session-learnings` to capture this investigation for future reference
>
> "What would you like to do next?"

**Do not offer to implement the fix or create a PR.** The human reviews the evidence and decides what action to take. The skill's job ends at validated hypothesis.

## Fallback: Single-Agent Mode

If the Teams feature is not available (agent spawning fails), fall back to single-agent mode:

1. Follow the same phases sequentially instead of in parallel
2. Analyze the diagnostic dump first (retention chains give search targets)
3. Search repos one at a time, using findings from each to guide the next
4. The investigation will take longer but follows the same methodology

Tell the user:

> "Multi-agent teams aren't available. Running in single-agent mode — same investigation methodology, just sequential instead of parallel."

## Notes

- **The investigation log is sacred** — update it continuously, not retroactively. It's the audit trail.
- **One agent per data source** — Agents are searchers. Don't overload one agent with multiple repos.
- **Shut down agents when done** — Don't leave idle agents consuming resources.
- **Diagnostic artifacts are the multiplier** — A heap dump with retention chains gives agents concrete search targets. Without artifacts, agents can only guess from source code.
- **Dead ends are valuable** — Log what was explored and ruled out. It saves time in follow-up sessions.
- **ESLint/linter suppressions are often smoking guns** — A suppressed lint rule means someone saw the warning and chose to ignore it.
- **Feature flags gate behavior** — Always check if cleanup/disposal code is behind a flag that might be off.
- **Cross-model review catches blind spots** — Different models have different strengths. Use both before acting.
- Use `2>nul 2>/dev/null` for cross-platform stderr suppression (Windows + Unix).
