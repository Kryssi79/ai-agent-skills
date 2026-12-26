# AI Agent Skills

Portable, community-shareable skills for AI agents in the `SKILL.md` format —
usable with Hermes, Claude Code and other agents that read markdown skill files.

## Skills

- `skills/samsung-tv-lan-control` — Control Samsung TVs directly on the local
  network (no cloud, no OAuth): device-info REST API on port 8001, remote
  control WebSocket on port 8002, one-time approval popup + token persistence,
  key sending with timing rules, app launching via REST, a bundled key-code
  table (`references/Key_codes.md`) and a config-driven Tkinter GUI recipe
  (native color emoji, per-button XML parameters).

- `skills/samsung-smart-tv` — Control Samsung TVs via SmartThings (OAuth app +
  device control): one-time OAuth app provisioning via a headless setup script,
  token persistence in a local `.env`, SmartThings device-command guidance;
  companion to the LAN remote-control skill.

## Use with Hermes

Subscribe with:

```
hermes skills tap add Kryssi79/ai-agent-skills
hermes skills search samsung
hermes skills install Kryssi79/ai-agent-skills/samsung-tv-lan-control
```