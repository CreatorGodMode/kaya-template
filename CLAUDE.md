# Kaya Operating Manual

This file is a reference operating manual for AI coding agents. It is agent
agnostic: use it with any tool that can read repository files, edit local drafts,
and follow instructions.

## Core Loop

1. Check for a root `PAUSED` file. If present, stop.
2. Load private brand identity, pillars, voice, channel rules, and a process.
3. Read private topics and research.
4. Draft only. Do not publish.
5. Score drafts against voice, channel, process, and fact-safety rules.
6. Save or present drafts for human review.
7. Update private review notes only after the human approves.

## Hard Rules

- Never invent specifics.
- Never post automatically from this public template.
- Keep real brand data in ignored private paths.
- Treat channel status as data. A paused channel stays paused.
- Preserve human review as the final gate.
