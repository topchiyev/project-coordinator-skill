## Context

The Coordinator selects a model and reasoning effort separately from the options available on the execution surface.

## Decisions

- Interpret sub-frontier as the tier immediately below frontier. Select a model in that tier that is suitable for each role's planning or review work. Roles can use the same model at different effort levels.
- Treat GPT-6.2 Sol as the current OpenAI example, not a fixed model identifier or a guarantee of availability. Preserve explicit overrides and the existing effort mapping and announcements.
- If no suitable sub-frontier model is selectable, prefer a suitable frontier model at high effort for planning and review before using the guide's general availability fallbacks.
