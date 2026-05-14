# Kaya Flow

```text
 _  __                  _____ _               
| |/ /__ _ _   _  __ _ |  ___| | _____      __
| ' // _` | | | |/ _` || |_  | |/ _ \ \ /\ / /
| . \ (_| | |_| | (_| ||  _| | | (_) \ V  V / 
|_|\_\__,_|\__, |\__,_||_|   |_|\___/ \_/\_/  
              |___/                         
```

**Agent-assisted content operations for turning documented brand strategy into reviewed drafts.**

Kaya Flow helps a person or team define identity, voice, content pillars,
channel rules, reusable drafting processes, and review rituals so an AI coding
agent can produce better drafts without guessing who it is writing for.

[![License: MIT](https://img.shields.io/badge/license-MIT-111111.svg)](LICENSE)
![Draft only](https://img.shields.io/badge/default-draft--only-0f766e.svg)
![No auto publish](https://img.shields.io/badge/no-auto--publish-7c2d12.svg)
![Private data](https://img.shields.io/badge/private--data-ignored-4338ca.svg)

## Why It Exists

Most AI content workflows fail because the agent is asked to write before the
system has defined taste. Kaya Flow flips the order:

1. Define the brand.
2. Define the voice.
3. Define the channel constraints.
4. Define repeatable content processes.
5. Draft, score, review, and refine.

The result is not a posting bot. It is a documented operating system for making
better human-reviewed drafts.

## What You Get

- Brand identity and pillar templates
- Voice rules, examples, and antipattern templates
- Channel configuration templates
- Reusable content process recipes
- Agent-readable prompts for daily drafting, ad-hoc drafting, and weekly review
- Safety defaults for private data, human review, and no fabricated specifics
- Fictional examples for solo-founder and company-brand setups

## Safety Posture

Kaya Flow is draft-only by default. It does not include publisher integrations,
automatic posting, account credentials, or live scheduling workflows.

The human owns the taste, facts, private context, and final approval. The agent
helps turn documented source material into draft options.

## Quickstart

```sh
git clone https://github.com/CreatorGodMode/kaya-flow.git
cd kaya-flow
mkdir -p private/brands/my-brand private/pipeline
cp -R templates/brand/* private/brands/my-brand/
cp -R templates/pipeline/* private/pipeline/
```

Then fill in:

- `private/brands/my-brand/identity.md`
- `private/brands/my-brand/pillars.md`
- `private/brands/my-brand/voice/rules.md`
- `private/brands/my-brand/voice/examples.md`
- `private/brands/my-brand/voice/antipatterns.md`
- `private/brands/my-brand/channels/x.md` or another channel file

Run your AI coding agent against `prompts/ad-hoc.md` for a single draft or
`prompts/daily-loop.md` for a draft batch. Review everything manually before
posting anywhere.

## Repo Map

| Path | Purpose |
| --- | --- |
| `docs/` | Setup, safety, voice, and dry-run workflow docs |
| `templates/` | Copyable brand, channel, voice, and pipeline starters |
| `examples/` | Fictional examples for learning the system |
| `processes/` | Reusable content recipes |
| `prompts/` | Agent-readable operating prompts |
| `TEXTART.md` | ASCII/TextArt marks for README, docs, and terminals |

## Core Loop

```text
private context -> documented voice -> process recipe -> draft -> score -> human review
```

A Kaya Flow run should be able to explain:

- what files it read
- what process it used
- why the draft fits the channel
- what facts need human verification
- why a weak draft was discarded

## Non-Negotiables

- Do not invent numbers, quotes, testimonials, events, or personal stories.
- Do not commit real brand data to a public repository.
- Do not publish automatically from this repo.
- Keep private instance data in `private/` or another private repo.
- Treat examples as training wheels, not source material.

## Docs

- [Quickstart](docs/quickstart.md)
- [Brand setup](docs/brand-setup.md)
- [Voice system](docs/voice-system.md)
- [Dry-run workflow](docs/dry-run-workflow.md)
- [Safety](docs/safety.md)
- [GitHub publishing checklist](docs/github.md)
- [TextArt](TEXTART.md)

## Release

Current release: `v0.1.0` - public draft-only foundation.

See [CHANGELOG.md](CHANGELOG.md) for release notes.

## License

MIT
