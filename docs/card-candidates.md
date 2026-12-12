# Card candidates

New AgentTacho features that earn a feature card on the landing page. The card grid fills in pairs, so cards are added two at a time: once two candidates are listed as ready, one pull request adds both cards to `src/data/features.ts`, their stems and capture steps in the app repository, the new shots, and raises the card count in `tests/page.test.ts`. Then both entries leave this list.

A feature that changes an existing shot (for example `glance`) still recaptures it in its own pull request; only new cards wait here.

## How to add an entry

The app pull request that ships a card-worthy feature adds its entry here in a site pull request, linked from the app pull request.

- **Feature**: the name a card title could use
- **App**: the spec or issue, and the pull request
- **Status**: `planned` (spec exists), `ready` (merged in the app, demo scenario shows it)
- **Shot idea**: what the new shot should show, and which demo state it needs
- **Card copy draft**: one or two sentences, no em dash or en dash

## Candidates

### Reset countdown

- **App**: AgentTacho spec 046, Most Severe Window and Reset Countdown ([app PR #14](https://github.com/AgentTacho/agenttacho/pull/14))
- **Status**: planned
- **Shot idea**: The demo menu bar with a Fable limit showing its remaining reset time and another account highlighting a window at a warning threshold.
- **Card copy draft**: See how long you have to wait when Claude or Codex hits a limit. The menu bar names the window or model and counts down to its reset.
