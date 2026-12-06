# `.ai/HANDOFF.md` schema

Use these headings. About 500 words maximum: an execution brief, not a transcript. Older versions live in `.ai/handoff-archive/`.

```markdown
# Active handoff

## Task
One-sentence user goal. Acceptance criteria (frozen once work starts; changing them = new task + archive).

## Roles
- Dispatcher: `<6.2 Astra / gpt-6.2-astra by default>`
- Executor: `<6.2 Sol / gpt-6.2-sol by default>`
- Independent acceptor: `<active scheme, ordinary or major, actual reviewer and model>`
- Review independence: `<reviewer did not modify this change; separate inspection and evidence>`
- Aesthetic review needed: `<yes / no>`

## Baseline
- Branch/commit: `<commit or not a Git repository>`
- Working tree: `<clean / files changed before this handoff>`
- Last updated: `<local timestamp>` by `<tool>`
- Previous: `<.ai/handoff-archive/...md or none>`

## State
- Done: `<results>`
- In progress: `<what is partial and why>`
- Decisions: `<only decisions that affect the next edit>`

## Read first
1. `<path>` — `<why it matters>`

## Change set
- `<path>` — `<what changed or is intended to change>`

## Executor self-report
- Ran: `<exact command>` → `<result>`
- Not run: `<what and why>`
- Bridge result: `<.codex-bridge/<ts>/RESULT.md or none>` — filled by the dispatcher after the run (the executor cannot see the output path); executors leave it as is.

## Acceptance
Verdict supplied by the independent acceptor. `<pending / pass / fail>` — `<reviewer, receipt, reasons, what was rerun>`. A dispatcher may record a detached reviewer's verdict with its receipt. Each implementer needs a separate reviewer.

## Aesthetic pending
- `<page/component>` — `<the trade-off to decide>` (executor lists, independent reviewer inspects; "none" if empty)

## Next action
One concrete action, with the role that owns it and a command when appropriate.

## Guardrails
- Do not `<specific thing likely to cause damage>`.

## Receiving prompt
Receiving model and role: `<6.2 Sol — executor, or the selected independent reviewer>`. Read the shared handoff and the files under **Read first**. Verify **Baseline** with the targeted diff and evidence, preserve unrelated changes, and do your role's part of **Next action**. A detached reviewer returns the verdict in its reply. The dispatcher records that verdict in the shared handoff with the reviewer and receipt. Executors sign **Executor self-report**.
```

Keep implementation prose out when the diff is the authority. Write unknowns as unknown rather than inventing an explanation.
