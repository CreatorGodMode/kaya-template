# Dry-Run Workflow

Use dry runs before any publishing integration exists.

## Daily Dry Run

1. Check whether a `PAUSED` file exists. If it does, stop.
2. Load one private brand and one paused channel.
3. Read private topics and research.
4. Generate draft files into `private/pipeline/drafts/YYYY-MM-DD/`.
5. Score each draft against voice, channel, and process rules.
6. Present the drafts and scores to the human reviewer.

## Weekly Review

1. Collect the week's approved and rejected drafts.
2. Identify patterns in what worked and failed.
3. Update private voice examples and antipatterns.
4. Adjust channel cadence only after review.
