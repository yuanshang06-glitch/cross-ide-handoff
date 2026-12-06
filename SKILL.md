---
name: cross-ide-handoff
description: "Keep one live task brief (.ai/HANDOFF.md) for model or coding-tool handoffs, dispatch, receiving work, and independent acceptance. Use when the user says 交接 / 接回来 / 派单 / 派给 Codex / 验收 / 换个 IDE 继续, or wants task state preserved across models or coding tools."
---

# Cross-IDE Handoff

One project-local file, `.ai/HANDOFF.md`, is the live state of the **current** task. Stable project rules belong in `AGENTS.md` / `CLAUDE.md`, not here. History belongs in `.ai/handoff-archive/`, not here.

## Roles

Record both model and role in the handoff's **Roles** field.

- **Dispatcher** — 6.2 Astra (`gpt-6.2-astra`). Defines and dispatches tickets.
- **Executor** — 6.2 Sol (`gpt-6.2-sol`). Implements, fixes, self-checks, and fills **Executor self-report**. Unresolved visual trade-offs go under **Aesthetic pending**.
- **Independent acceptor** — resolve the user's active scheme before each review. Follow [Acceptance routing](references/acceptance-routing.md) for classifying the ticket, invoking the selected reviewer, and recording results.

The executor never fills **Acceptance**. Whoever modified the work cannot independently accept those edits: if Astra implements a change, it records self-checks and needs another independent reviewer. Switching models alone does not establish independent review; the reviewer must separately inspect the actual change and evidence.

## Writing or updating a handoff

1. Gather only current-task evidence: the existing handoff, files touched in this conversation, `git status`, a targeted diff, validation output already on hand. No broad repo scan.
2. **Archive before rewriting.** If `.ai/HANDOFF.md` exists and the Task changed (or a fail verdict sends the same task back for a new attempt), move the whole file to `.ai/handoff-archive/<YYYY-MM-DD-HHMM>.md` first. Then write a fresh file and set **Previous** to that archive path. Within one attempt, roles edit their own fields in place: the executor fills **Executor self-report**, the acceptor fills **Acceptance** — no archive for that. Never append "history" sections to HANDOFF.md.
   - **Not a Git repository?** `git status` can't tell whose changes are whose. Record in **Baseline** the files you will touch with size + mtime (or sha256), and keep pre-change copies (e.g. `<ticket>/source-before/`) so the acceptor can diff.
3. Fill the schema in [handoff-schema.md](references/handoff-schema.md). Hard limit about 500 words; if longer, it is a transcript — cut it.
4. State results honestly: a check that was not run goes under "Not run". No secrets, tokens, keys or `.env` contents.
5. If the receiving tool needs a pointer to the handoff, read [tool-integration.md](references/tool-integration.md) and add the short directive there. Preserve existing instructions.

## Dispatching and receiving prompts

Default to the shared `.ai/HANDOFF.md` and its **Receiving prompt**, naming the receiving model and role. When already authorized and the platform supports explicit model routing, dispatch to that model. Ordinary internal handoffs do not require repeated approval; obtain necessary authorization for new external spending or actions outside the user's scope. If model routing is unavailable, provide the corresponding receiving prompt, state that no switch or dispatch occurred, and continue preparation that can be completed locally. Do not silently fall back to another model.

## Receiving a handoff (any tool)

Read `.ai/HANDOFF.md`, then only its **Read first** files. Do not open `.ai/handoff-archive/` unless the current file points to a specific entry you need. Compare **Baseline** with `git status` and the targeted diff; treat unlisted changes as the user's work and leave them alone. Do your role's part of **Next action**. Ask only if the state is contradictory or the next action would broaden scope. Update the handoff before stopping.

## Accepting a delivery

The selected independent acceptor checks the delivery against the frozen criteria in **Task**, independently inspects the evidence, reruns relevant verification where accessible, and supplies the signed verdict and reasons for **Acceptance**. For visuals, inspect the rendered output. Keep unverified items pending. When the task is done, record the outcome, clear **Next action**, and archive on the next new task.

## Rules

- One live handoff per project. No tool-specific copies.
- Small explicit file lists beat repository search.
- No tool named → keep the current default model and role in the shared handoff and receiving prompt; do not reduce the role to a generic Codex label.
