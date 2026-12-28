---
name: rising-world-community-wiki
description: Erstellen und Pflegen des deutschen Rising-World-Community-Wikis (MediaWiki).
version: 0.1.0
author: Kryssi, Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [rising-world, wiki, mediawiki, community, dokumentation]
    related_skills: [rising-world-sandbox-game, rising-world-plugin-erstellung]
---

# Rising-World-Community-Wiki — Deutsche MediaWiki

Erstellen und Pflegen des **deutschen Rising-World-Community-Wikis** unter
`https://wiki.rising-world.net/`. Er wird von Community-Ehrenamtlichen betrieben
und konzentriert sich auf die **Unity- („neue") Version** von Rising World.
Hauptautor ist Kryssi.

Gemeinsame Spiel-Fakten (Engine, Versionsgeschichte, Quellen) stehen im Skill
`rising-world-sandbox-game`.

## Wann verwenden

- Wiki-Artikel erstellen, bearbeiten oder umstrukturieren.
- Bilder, Tabellen und Versions-Vorlagen aktuell halten.
- Den Gestaltungsrichtlinien des Wikis folgen.

## Nicht verwenden für

- Spiel-Fakten / Versionsgeschichte → `rising-world-sandbox-game`.
- Plugin-Programmierung → `rising-world-plugin-erstellung`.

## Wichtige Seiten

- Hauptseite: https://wiki.rising-world.net/
- Autorenportal: https://wiki.rising-world.net/Rising_World_Wiki:Autorenportal
- Gestaltungsrichtlinien: https://wiki.rising-world.net/Rising_World_Wiki:Gestaltungsrichtlinien
- Unity-Version-Seite: https://wiki.rising-world.net/Unity-Version

## Bearbeitungs-Workflow

- VisualEditor: „Bearbeiten"-Tab klicken.
- Präzise Arbeiten: „Quelltext bearbeiten" — empfohlen.
- **Vor dem Speichern immer die Vorschau nutzen.**

## Bilder aktuell halten

- Im Spiel die Konsole öffnen und `renderitems` bzw. `renderobjects` ausführen,
  um Vorschau-Bilder zu erzeugen. Weitere Render-Befehle:
  https://wiki.rising-world.net/Konsole#Rendering
- Die Bilder landen in einem Unterordner des Screenshot-Verzeichnisses:
  `RisingWorld\Screenshots\Render\`.
- Vorhandene Dateien: https://wiki.rising-world.net/Spezial:Dateien
- Neue hochladen: https://wiki.rising-world.net/Spezial:Hochladen

## Tabellen aktuell halten

- Die RW-Definitions-Datenbank öffnen, um alle Werte zu lesen:
  `data\StreamingAssets\definitions.db`.
- Anleitung: https://wiki.rising-world.net/Rising_World_Wiki:Autorenportal/Tabelle_generieren

## Artikel-Namen (JSON-Sprachdatei)

- Items, Objekte und Artikel sollen exakt so benannt sein wie in der
  **deutschen** Spielversion. Die JSON-Sprachdatei liefert die richtigen Namen:
  https://wiki.rising-world.net/Rising_World_Wiki:Autorenportal/Json_Sprachdatei_auslesen
- Namensregeln: siehe Gestaltungsrichtlinien, Abschnitt „Wie benenne ich einen
  Artikel?".

## Unterstützte Markup-Tags

- Verfügbare XML/HTML-artige Tags: `<categorytree> <ce> <chem> <gallery>
  <imagemap> <indicator> <inputbox> <langconvert> <math> <nowiki> <poem>
  <pre> <ref> <references> <source> <syntaxhighlight> <templatedata>`.
- Installierte Erweiterungen: https://wiki.rising-world.net/Spezial:Version
- Parser-Funktionen & Magic Words: siehe MediaWiki-Hilfe (fortgeschrittene
  Autoren).

## Versions-Vorlagen (aktuell halten)

- `Vorlage:Unity_Version` → rendert z. B. „Unity 6000.3.22".
- `Vorlage:JDK_Version` → rendert z. B. „JDK 25 LTS".

## Kategorien

- Items; Objekte (CraftingStations, Equipment, Furnishings);
  Tutorial (Plugin-API, Tutorial); Plugin-Erstellung (Java, Funktionierende
  Plugins, Unity).

## TODO (gemeinsam)

- [ ] vollen Text der Gestaltungsrichtlinien ergänzen (Seite ist derzeit
      stub-artig).
- [ ] definitions.db-Schema / Tabellengenerierungs-Schritte dokumentieren.
- [ ] Schritte zum Auslesen der JSON-Sprachdatei dokumentieren.
- [ ] In-Game-Render-Befehle auflisten (Konsole#Rendering).
- [ ] `references/`-Layout festlegen (z. B. `references/gestaltungsrichtlinien.md`).
