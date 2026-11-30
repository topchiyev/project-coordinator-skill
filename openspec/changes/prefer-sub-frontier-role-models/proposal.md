## Why

The Architect and Reviewer currently default to the frontier tier. They should instead default to the tier just below it while keeping high reasoning effort.

## What Changes

- Select a suitable sub-frontier model at high effort for the Architect and Reviewer. On the current OpenAI stack, that is GPT-6.2 Sol at high effort.
- Leave the Developer's workhorse/medium and the Coordinator's session settings unchanged.

## Capabilities

### Modified Capabilities

- `project-coordination`: Change the default model tier for planning and review.

## Impact

Updates the skill's role instructions and its model selection guide. No provider-specific model is pinned in the optional agent profiles.
