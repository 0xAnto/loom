# Loom Summary Protocol

Every Loom subagent must produce a Loom Summary block at the end of its work. This is the authoritative definition of that format.

## Format

```
## Loom Summary
- status: complete | partial | blocked
- output: <one-line description of what was produced>
- artifact: <file path or "none">
- decisions: <key choices made, 1-3 bullets>
- blockers: <what's preventing progress, or "none">
- suggested_next: <skill name, or "none">
```

## Field Definitions

- **status**: `complete` — task fully done. `partial` — some work done but incomplete; orchestrator will re-invoke with a continuation prompt. `blocked` — cannot proceed without external input.
- **output**: One sentence describing what was produced.
- **artifact**: A file path if a file was created or modified, otherwise `"none"`.
- **decisions**: 1–3 key choices made during the task. Use `"none"` if no significant decisions.
- **blockers**: What is preventing progress, or `"none"` if status is `complete`.
- **suggested_next**: The name of the Loom skill the orchestrator should invoke next, or `"none"`.

## Usage

Each skill's `## Output` section embeds this schema inline and adds:
> (Canonical definition: PROTOCOL.md)

`PROTOCOL.md` is the single source of truth. When the format changes, update this file first, then propagate to all skill `## Output` sections.
