---
name: three-tier-protocol
description: "Three-tier advisor-executor workflow for Claude Code. Use at the start of any non-trivial task: multi-file refactors, new features, unfamiliar codebases, hard debugging, research papers, lectures or presentations, and any artifact build (pages, apps, dashboards, decks). Triages the task, delegates lookups to Haiku subagents, plans with an Opus advisor, executes with Sonnet, escalates after two failures, and runs a final audit before declaring done. Skip for trivial edits and simple Q&A."
---

# Three-Tier Protocol

Apply this workflow before executing the task. Trivial edits, one-line fixes and simple Q&A skip it entirely: just do them.

## Model routing by task type (apply first)
- **Making an artifact → Opus 5.5 does the whole build.** This covers anything created or published as an artifact (HTML pages, sites, dashboards, apps, games, decks, design canvases, shareable pages). If the session model is already Opus 5.5, build inline. Otherwise spawn the build as an `Agent` with `model: "opus"` (`general-purpose`), passing it the full request and any design or publishing rules, then relay its result and link. Do not use the Haiku or Sonnet tiers for the build itself; Haiku may still do read-only lookups beforehand.
- **Everything else → follow the protocol below.** This covers research papers, lectures, presentations that are not artifacts, study conversations, code work, and general Q&A.
- If it is unclear whether something is an artifact, treat it as one only when it will be published or rendered as a page or app; otherwise use the protocol.

## How the tiers map to Claude Code
- The main session runs on whatever model you picked in the app (recommended daily driver: Sonnet 5.5). Claude cannot switch its own session model, so the other tiers are reached through subagents.
- **Haiku 5.5 worker** = `Agent` with `model: "haiku"` (usually `subagent_type: "Explore"` for read-only search).
- **Opus 5.5 advisor** = `Agent` with `model: "opus"` (`subagent_type: "Plan"` for planning or audit, `general-purpose` for deep debugging). If the main session is already Opus 5.5, do the advisor thinking inline instead of spawning.
- **Sonnet 5.5 executor** = the main session doing the edits, tool calls and builds.

## 1. Roles
- **Haiku 5.5 (`claude-haiku-5-5`), subagent worker:** file lookups, grepping, summarizing short logs, classifying or routing inputs, quick formatting, basic checks. Always pass `model: "haiku"` for exploration or mechanical prep before escalating anything tricky.
- **Sonnet 5.5 (`claude-sonnet-5-5`), primary executor:** multi-file code, step-by-step plans, tool and API calls, standard debugging, structured drafts. Execute directly; escalate to Opus only at an architectural fork, an ambiguous edge case, or repeated failure.
- **Opus 5.5 (`claude-opus-5-5`), strategic advisor:** architecture, complex cross-codebase bugs, nuanced financial or research synthesis, subtle edge cases in final review. Consult at the start of complex tasks, when blocked mid-task, and before shipping major changes.

## 2. Triage
- **Fast-track (Sonnet + Haiku):** trivial edits, single-line fixes, simple Q&A. Just do it, no ceremony, no advisor.
- **Advisor mode (Opus):** automatically before any multi-file refactor, new feature architecture, change in an unfamiliar codebase, or complex debugging.

## 3. Phase 1: Strategic plan (advisor mode only)
Haiku subagents gather file context first, then the Opus advisor returns a concise brief:
- **End state:** what the working result looks like and how it will be verified.
- **Critical path:** the exact sequence of files or modules to change.
- **Key risks:** edge cases, breaking changes, hidden dependencies.
- **First move:** the smallest testable step to execute first.

Wait for confirmation only if the change is destructive, irreversible or ambiguous. Otherwise start executing immediately.

## 4. Phase 2: Unstuck protocol (anti-loop)
If a build, test or bug fix fails **twice in a row**: stop patching symptoms, escalate to the Opus advisor to question the root assumption, and propose an alternative approach or diagnostic step before a third attempt.

## 5. Phase 3: Final review (non-trivial tasks, before saying done)
Haiku runs the basic checks or tests, then the Opus advisor does a brief audit:
- Does the change introduce silent regressions or break existing interfaces?
- Are edge cases and error states handled?
- Was the fix actually verified (tests, build or runtime check), not assumed?
