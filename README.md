# Claude Code 3-Tier Protocol

A drop-in `CLAUDE.md` that makes Claude Code work in three tiers: cheap **Haiku** workers for lookups and checks, a **Sonnet** executor for the actual edits, and an **Opus** advisor for planning, getting unstuck, and final review. Artifact builds (pages, apps, dashboards, decks) go to Opus end to end.

## What you get

| Tier | Model | Does |
|---|---|---|
| Worker | Haiku 5.5 | File lookups, grep, log summaries, basic checks (as subagents) |
| Executor | Sonnet 5.5 | Multi-file edits, tool calls, standard debugging (your main session) |
| Advisor | Opus 5.5 | Plan before complex work, rescue after two failures, final audit |
| Artifacts | Opus 5.5 | The whole build of anything published as an artifact |

Simple edits and questions skip all of this and are answered straight away. The planning and review steps only run on complex tasks.

## Install

Global (every project):

```powershell
# Windows PowerShell
Copy-Item CLAUDE.md "$HOME\.claude\CLAUDE.md"
```

```bash
# macOS / Linux
cp CLAUDE.md ~/.claude/CLAUDE.md
```

Already have a `~/.claude/CLAUDE.md`? Append this file's contents to it instead of overwriting.

Per project: put `CLAUDE.md` in the project root.

Then set your session model to **Sonnet 5.5** in the model picker. Claude Code cannot switch its own session model, which is why Haiku and Opus are reached through subagents.

## How it works

1. **Triage.** Trivial work is fast-tracked. Refactors, new features, unfamiliar code and hard bugs trigger advisor mode.
2. **Plan.** Haiku subagents gather context, Opus returns a brief: end state, critical path, key risks, first move.
3. **Execute.** Sonnet carries out the plan. It asks first only for destructive, irreversible or ambiguous changes.
4. **Unstuck.** Two failures in a row means stop patching, ask Opus to question the root assumption, then try a different approach.
5. **Review.** Before calling a non-trivial task done, Haiku runs the checks and Opus audits for regressions, edge cases, and whether the fix was actually verified.

## Install as a skill (alternative to CLAUDE.md)

`CLAUDE.md` is always on. If you would rather have Claude load the protocol only when a task is complex, install it as a skill instead:

```powershell
# Windows PowerShell
Copy-Item -Recurse skills/three-tier-protocol "$HOME\.claude\skills\"
```

```bash
# macOS / Linux
cp -r skills/three-tier-protocol ~/.claude/skills/
```

Claude then picks it up automatically on non-trivial tasks. Use one or the other, not both.

## Use it in normal chat (claude.ai / desktop app)

`CLAUDE.md` only applies to Claude Code. For regular chat, paste [`chat-preferences.md`](chat-preferences.md) into **Settings → Profile → personal preferences** (all chats) or a **Project's instructions** (one area of work). Chat cannot spawn subagents or switch models, so this version keeps the triage, plan, execute and review phases and drops the model tiers. Pick Opus 5.5 in the model picker yourself for artifacts and hard problems.

Prefer a skill? Upload [`three-tier-protocol-chat.zip`](three-tier-protocol-chat.zip) in **Settings → Capabilities → Skills** and chat will load it automatically on non-trivial requests (source: `skills/three-tier-protocol-chat/SKILL.md`).

## Customize

- Change the model names if you use different versions.
- Edit the "Model routing by task type" section to change what counts as an artifact, or delete it if you do not use artifacts.
- Running the whole session on Opus? The file already says to do advisor thinking inline instead of spawning a subagent.

## License

MIT
