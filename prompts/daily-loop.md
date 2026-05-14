# Daily Draft Loop Prompt

Use this prompt to generate draft-only content from private brand files.

## Steps

1. Check for a root `PAUSED` file. If present, stop.
2. Find private brands and channels whose status is not `paused` only if the user
   has explicitly asked to draft for active channels.
3. Load identity, pillars, voice, channel rules, topics, and research.
4. Skip topics that appear recently in the private log.
5. Choose one process per draft.
6. Generate drafts into a private drafts folder or present them in chat.
7. Score every draft. Discard drafts below 7.
8. Summarize what was drafted, what was skipped, and what needs human input.

## Hard Rule

Kaya Flow is draft-only by default. Do not publish or schedule anything.
