---
name: rising-world-sandbox-game
description: "Kontext zum Sandbox-Spiel Rising World (Unity-Version): Beschreibung, Versionen, Updates und Quellen."
version: 0.1.0
author: Kryssi, Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [rising-world, game, unity, sandbox, voxel, kontext]
    related_skills: [rising-world-community-wiki, rising-world-plugin-erstellung]
---

# Rising World (Unity-Version) — Spiel-Kontext

Rising World ist ein voxelbasiertes, Open-World-Sandbox-Spiel von JIW-Games mit
prozedural generierter, vollständig zerstörbarer Welt, spielbar im Single- und
Multiplayer. Dieser Skill ist der **Kontext-Anker**: Er trägt die gemeinsamen
Spiel-Fakten (Engine, Versionsgeschichte, autoritative Quellen), auf denen die
zwei Sub-Skills aufbauen.

- **Sub-Skill — Community-Wiki:** `rising-world-community-wiki` (Erstellen /
  Pflegen des deutschen Community-Wikis).
- **Sub-Skill — Plugins:** `rising-world-plugin-erstellung` (Erstellen eigener Plugins in Java und
  Kommunikation über die Plugin-API mit dem Spiel).

Die beiden Sub-Skills liegen als **Unterordner** in diesem Skill-Ordner
(`rising-world-sandbox-game/<sub-skill>/SKILL.md`). Hermes indexiert sie
rekursiv als eigenständige Skills; die Verknüpfung läuft über `related_skills`.

## Unity-Version vs. Java-Version

- „Unity-Version" / „neue Version" = die seit 2019 in Entwicklung befindliche
  Neuimplementierung von Rising World in der Unity Engine.
- Der Originalbau basierte auf jMonkeyEngine in Java („Java-Version" /
  „alte Version").
- Am **31. Januar 2025** wurde die Unity-Version offiziell veröffentlicht und
  ersetzte die Java-Version (aus dem separaten Beta-Branch in den Hauptzweig
  überführt).
- **Dieses Skill-Set behandelt nur die Unity-Version.** Java-Version-Themen sind
  außerhalb des Scopes.

## Toolchain-Fakten

- Spiel-Engine: **Unity 6000.3.22**.
- Die Plugin-API nutzt **JDK 25 LTS**, rückwärtskompatibel zu JDK 20+.
  Für Plugin-Programmierung ist die gleiche Unity-Version wie im Spiel empfohlen.

## Update-Timeline (gekürzt)

| Datum | Version | Highlight |
|---|---|---|
| 2020-12-16 | 0.1 | Erste spielbare Tech-Demo |
| 2021-04-29 | 0.2 | Building-Update (Materialien, Formen, Docking) |
| 2021-08-31 | 0.3 | Multiplayer, Steam P2P, LAN, dedizierter Server |
| 2021-12-01 | 0.4 | Crafting, Schmelzen, viele Items |
| 2022-01-31 | 0.4.5 | Blaupausen, Truhen |
| 2022-06-22 | 0.4.8 | Vegetation, Landwirtschaft, volumetrische Wolken |
| 2022-10-31 | 0.5 | Weltgenerierung (randomisierte Welten) |
| 2023-03-01 | 0.6 | Tiere (29 Varianten) |
| 2023-04-12 | 0.6.5 | **Plugin-API**, Asset-Bundles, Objekte, Optimierungen |
| 2023-06-30 | 0.6.7 | Poster, Decals, Schilder, mehr Content |
| 2024-02-02 | 0.7 | Biome, Höhlen, Klimaregionen, reitbare Pferde |
| 2024-08-30 | 0.7.5 | Banditen, Monster, Karte, Segeln |
| 2024-12-18 | 0.8 | Jahreszeiten, Temperatur, mehr Survival |
| 2025-01-31 | 0.8.1 | **Neue (Unity-)Version offiziell** — ersetzt die Java-Version |
| 2025-04-29 | 0.8.5 | Fischen, Kleidung, Gewitter |
| 2025-10-31 | 0.9 | Points of Interest |
| 2025-12-22 | 0.9.1 | Steam-Cloud, Kleidung, Items, QoL |
| 2026-04-30 | 0.9.2 | Tier-Zucht, Item-Platzierung, Controller-Support |
| 2026-08-31 | 0.9.3 | Füttern/Zähmen von Tieren, Höhlen, Ozeanwellen |
| 2026-11-30 | 0.9.4 | Third-Person-Perspektive, smartere NPCs, Ozean-Kreaturen |
| 2026-12-16 | 0.9.4.5 | Gleitschirm, Holzschlitten, Schneebälle, Fixes |

## Autoritative Quellen

- Forum: https://forum.rising-world.net/ (EN + DE Boards; inkl. „New Plugin
  API", „Plugins (New Version)")
- Deutsches Community-Wiki: https://wiki.rising-world.net/
- Unity-Version-Seite: https://wiki.rising-world.net/Unity-Version
- Roadmap (Trello): https://trello.com/b/t5Leypcj/rising-world-development
- Steam-News (AppID 324080): https://store.steampowered.com/news/app/324080?updates=true

## Wann verwenden

- Nutzer braucht allgemeinen Rising-World-Kontext, Versionsgeschichte oder
  „Was ist Rising World?".
- Gemeinsame Fakten verankern, bevor an einem der Sub-Skills gearbeitet wird.

## Nicht verwenden für

- Tiefe Wiki-Bearbeitungs-Mechanik → `rising-world-community-wiki`.
- Plugin-Programmierung → `rising-world-plugin-erstellung`.
- Java-Version-Themen (außerhalb des Scopes).

## TODO (gemeinsam)

- [ ] Rolle dieses Skills bestätigen: reiner Kontext-Anker oder auch
      Spiel-Fragen beantworten?
- [ ] Update-Timeline nach jedem Steam-Update aktuell halten.
- [ ] Entscheiden, ob ein `references/`-Ordner nötig ist (z. B. vollständige
      Versionsgeschichte).
