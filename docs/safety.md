# Safety

Kaya is intentionally conservative.

## Defaults

- Draft-only output
- No live posting from the public template
- Private data stored under ignored paths
- All channels paused until explicitly activated in a private instance
- Human review before posting

## Private Data Boundary

Keep real instance data in `private/` or another private repo. Do not commit real
brand strategy, voice examples, drafts, research, schedules, or logs to a public
repository.

## Fact Safety

The agent must not fabricate facts. When source material is missing, the correct
behavior is to ask, draft with placeholders, or make a more general claim.
