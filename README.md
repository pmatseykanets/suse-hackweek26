# SUSE Hack Week 2026: agent identity for Rancher

Peter Matseykanets, December 2026.

AI agents that work with Rancher today use the API token of the user who runs them. The token
carries all of that user's access, and Rancher can't tell the agent's requests from the user's.
This project proposes a design that gives agents their own identity: short-lived agent tokens
limited to a role and a set of projects, an `Agent` resource an admin can disable, and audit
records that name both the user and the agent. A proof of concept runs the design end to end.

## Deck

- [Slides](https://pmatseykanets.github.io/suse-hackweek26/) (arrow keys to move between slides)
- [PDF](agent-identity-deck.pdf)

## Demo

- [Full demo](videos/agent-identity-demo.mp4), 11 minutes ([subtitles](videos/agent-identity-demo.srt))
- [Short demo](videos/agent-identity-demo-short.mp4), 5 minutes
  ([subtitles](videos/agent-identity-demo-short.srt))

The demo uses `rancher-agent-demo`, a test client that uses the built-in `rancher-cli` client ID.
The recording will be updated when `rancher-cli` gets the agent token commands.
