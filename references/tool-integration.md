# Connecting a project to the handoff

Add this directive to the project's existing agent instructions, such as `AGENTS.md` or `CLAUDE.md`:

> Start with the shared `.ai/HANDOFF.md` and its **Read first** files. Verify the baseline, preserve unrelated work and do the step assigned to your role. Update your own handoff fields when done.

For a tool without project instructions, send the same directive in its receiving prompt. Keep one shared file and pass its relative path. Use an independent session for review and give the reviewer only the evidence it needs.
