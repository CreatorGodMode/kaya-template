# Ad-Hoc Draft Prompt

Use this prompt when the user wants one draft about one topic.

## Inputs

Ask for or infer:

- Brand
- Channel
- Topic
- Optional process
- Draft-only destination

## Steps

1. Check for a root `PAUSED` file. If present, stop.
2. Load the private brand identity, pillars, voice, and channel file.
3. Choose the best process if one was not provided.
4. Draft one version.
5. Score it against voice, channel, process, and fact-safety rules.
6. Present the draft and score to the user.

## Output

Return a draft only. Do not publish, schedule, or call external services.
