# Kaya Flow

Kaya Flow is an agent-assisted content operating system for turning documented brand strategy into reviewed drafts.
It helps a person or team define brand identity, voice, channels, reusable
content processes, and review rituals so an AI coding agent can produce better
drafts without guessing who it is writing for.

Kaya Flow is draft-only by default. It does not include publisher integrations,
automatic posting, account credentials, or live scheduling workflows.

## What Kaya Flow Includes

- Brand identity and pillar templates
- Voice rules, examples, and antipattern templates
- Channel configuration templates
- Reusable content process recipes
- Agent-readable prompts for daily drafting, ad-hoc drafting, and weekly review
- Safety defaults for private data, human review, and no fabricated specifics

## Quickstart

1. Copy `templates/brand/` into a private location, such as `private/brands/my-brand/`.
2. Fill in identity, pillars, voice, and channel files using `docs/brand-setup.md`.
3. Copy `templates/pipeline/` into `private/pipeline/`.
4. Run an AI coding agent against `prompts/ad-hoc.md` or `prompts/daily-loop.md`.
5. Review drafts manually before posting anywhere.

The `.gitignore` file excludes `private/` and `pipeline/` by default. Keep real
brand data, drafts, research, and logs out of your public repository.

## Repository Map

- `docs/` - setup, safety, and workflow documentation
- `templates/` - copyable brand, voice, channel, and pipeline starters
- `examples/` - fictional examples for learning the system
- `processes/` - reusable content recipes
- `prompts/` - agent-readable operating prompts

## Philosophy

Kaya separates thinking from formatting. The human owns the taste, facts,
experience, and final approval. The agent helps turn that material into clear
drafts that match documented voice and channel rules.

## Safety Defaults

- Draft-only by default
- No publisher integration included
- Private data ignored by Git
- All channels start paused
- No fabricated facts, numbers, quotes, testimonials, or personal stories
- Human review required before anything is posted

## License

MIT
