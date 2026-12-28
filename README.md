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

- `skills/rising-world-sandbox-game` — Rising World (Unity version) game
  context: engine, version history, update timeline, and authoritative sources.
  Umbrella skill for the two Rising World sub-skills, nested as sub-folders
  (Hermes indexes them recursively as standalone skills).
  - `rising-world-community-wiki` — Create and maintain the German Rising
    World community MediaWiki (wiki.rising-world.net): editing workflow, image /
    table maintenance, article naming, markup tags, and version templates.
  - `rising-world-plugin-erstellung` — Build custom Rising World plugins in
    Java and communicate with the game over its Plugin API (Unity 6000.3.22,
    JDK 25 LTS): SDK setup, plugin.yml, events, chat commands, and dynamic
    compilation.

## Use with Hermes

Subscribe with:

```
hermes skills tap add Kryssi79/ai-agent-skills
hermes skills search samsung
hermes skills install Kryssi79/ai-agent-skills/samsung-tv-lan-control
```