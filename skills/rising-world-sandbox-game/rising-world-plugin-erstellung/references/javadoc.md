# Rising World Plugin-API — JavaDoc-Übersicht

Diese Datei ist die JavaDoc-Referenz des Rising-World-Plugin-Skills: sie
beschreibt die API-Pakete und -Klassen der Rising World Plugin-API (Stand:
`javadoc.rising-world.net/latest/`). Die Skill-Hauptdatei `SKILL.md` verlinkt
hierher, wenn API-Details nötig sind.

- Javadoc gesamt: https://javadoc.rising-world.net/
- Paket-Übersicht (Kern): https://javadoc.rising-world.net/latest/net/risingworld/api/package-summary.html
- Paket-Übersicht (Assets): https://javadoc.rising-world.net/latest/net/risingworld/api/assets/package-summary.html

## Package `net.risingworld.api` (Kern der Plugin-API)

Die Basis-Klassen der Plugin-API (Quelle: Paket-Übersicht, verlinkt oben):

| Klasse | Beschreibung |
|---|---|
| [Plugin](https://javadoc.rising-world.net/latest/net/risingworld/api/Plugin.html) | Basisklasse aller Plugins (`onEnable`/`onDisable`, `registerEventListener`, `getPath`) |
| [Server](https://javadoc.rising-world.net/latest/net/risingworld/api/Server.html) | Repräsentiert das Server-Objekt |
| [Server.Type](https://javadoc.rising-world.net/latest/net/risingworld/api/Server.Type.html) | Server-Typ (Enum) |
| [Timer](https://javadoc.rising-world.net/latest/net/risingworld/api/Timer.html) | Timer, der in bestimmten Intervallen executes |
| [World](https://javadoc.rising-world.net/latest/net/risingworld/api/World.html) | Repräsentiert die aktuelle Server-Welt |
| [Internals](https://javadoc.rising-world.net/latest/net/risingworld/api/Internals.html) | Zugang zur internen API |

Verwandte Pakete des Kern-Pakets (Verlinkungen zur jeweiligen
package-summary): `assets`, `callbacks`, `collider`, `database`, `definitions`,
`events`, `objects`, `sounds`, `ui`, `utils`, `world`, `worldelements`.

Wichtigste Pakete für die Plugin-Programmierung:

- **`events`** (+ Subpakete `general`, `npc`, `player`, `player.inventory`,
  `player.ui`, `player.world`, `world`): Event-System der API —
  https://javadoc.rising-world.net/latest/net/risingworld/api/events/package-summary.html
  Events werden mit `@EventMethod`-Handler beantwortet (siehe SKILL.md).
- **`objects`**: Spieler- und Weltobjekte, u. a. `Player`
  (`getPlayer()`, `sendTextMessage()`, `addGameObject()`):
  https://javadoc.rising-world.net/latest/net/risingworld/api/objects/package-summary.html
- **`worldelements`**: benutzerdefinierte Weltobjekte — `GameObject` (Basisklasse),
  `Prefab`, `Model`, `Light`:
  https://javadoc.rising-world.net/latest/net/risingworld/api/worldelements/package-summary.html
- **`ui`**: UI-Elemente (inkl. `UIVideo` für VideoAssets):
  https://javadoc.rising-world.net/latest/net/risingworld/api/ui/package-summary.html

## Package `net.risingworld.api.assets` (Assets laden und verwalten)

Die Asset-Klassen zum Laden und Verwalten von Dateien (Quelle: Paket-Übersicht,
verlinkt oben):

| Klasse | Beschreibung |
|---|---|
| [Asset](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/Asset.html) | Abstrakte Basisklasse aller Assets |
| [Asset.Source](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/Asset.Source.html) | Die Asset-Quelle (woher geladen wird) |
| [Asset.Type](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/Asset.Type.html) | Der Asset-Typ |
| [AssetBundle](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/AssetBundle.html) | Ein in Unity erstelltes AssetBundle (Container) |
| [PrefabAsset](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/PrefabAsset.html) | Repräsentiert ein Prefab (aus Bundle, Datei oder Spiel) |
| [ModelAsset](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/ModelAsset.html) | Eine 3D-Modelldatei (fbx, obj, gltf, …) |
| [MeshAsset](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/MeshAsset.html) | Ein Mesh, programmatisch aus Vertices/Indices |
| [MaterialAsset](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/MaterialAsset.html) | Ein Material für das visuelle Aussehen eines Objekts |
| [TextureAsset](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/TextureAsset.html) | Eine Textur / ein Bild (jpg, png, tga, …) |
| [SoundAsset](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/SoundAsset.html) | Eine Audiodatei (ogg, mp3, wav, …) |
| [AnimationAsset](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/AnimationAsset.html) | Ein Animations-Clip |
| [StyleSheetAsset](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/StyleSheetAsset.html) | Ein UI-Style-Sheet (USS) |
| [VideoAsset](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/VideoAsset.html) | Ein Video, abspielbar auf einem `UIVideo`-Element |
| [ModelImportSettings](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/ModelImportSettings.html) | Erweiterte Einstellungen beim Import von Modellen |

Zentraler Einstiegspunkt für Bundles:
[AssetBundle.loadFromFile(String)](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/AssetBundle.html#loadFromFile(java.lang.String))
— erwarteter absoluter Pfad, typisch zusammengesetzt aus `Plugin.getPath()`
und dem Plugin-Verzeichnis.

## Siehe auch

- JavaDoc Kern-Paket: https://javadoc.rising-world.net/latest/net/risingworld/api/package-summary.html
- JavaDoc Assets-Paket: https://javadoc.rising-world.net/latest/net/risingworld/api/assets/package-summary.html
- JavaDoc `Plugin`-Klasse: https://javadoc.rising-world.net/latest/net/risingworld/api/Plugin.html
- JavaDoc `AssetBundle`-Klasse: https://javadoc.rising-world.net/latest/net/risingworld/api/assets/AssetBundle.html
- JavaDoc `PrefabAsset`-Klasse: https://javadoc.rising-world.net/latest/net/risingworld/api/assets/PrefabAsset.html
- JavaDoc `TextureAsset`-Klasse: https://javadoc.rising-world.net/latest/net/risingworld/api/assets/TextureAsset.html
- JavaDoc `SoundAsset`-Klasse: https://javadoc.rising-world.net/latest/net/risingworld/api/assets/SoundAsset.html
- Javadoc gesamt (mit Tree/Deprecated/Index): https://javadoc.rising-world.net/
- Wiki: Plugin-Erstellung — https://wiki.rising-world.net/Plugin-Erstellung
- Wiki: Eclipse-Entwicklungsumgebung — https://wiki.rising-world.net/Plugin-Erstellung/Java/Eclipse_Entwicklungsumgebung
- Wiki: AssetBundles Erstellung (Unity) — https://wiki.rising-world.net/Plugin-Erstellung/Unity/AssetBundles_Erstellung
- Wiki: Arbeiten mit AssetBundle (Java) — https://wiki.rising-world.net/Plugin-Erstellung/Java/Arbeiten_mit_AssetBundle
- Wiki Hauptseite: https://wiki.rising-world.net/
- Wiki Kategorien: Plugin-API, Plugin-Erstellung, Java, Unity
- Forum: Create a Plugin (4757) — https://forum.rising-world.net/thread/4757-create-a-plugin/
- Forum: Create Asset Bundles (12491) — https://forum.rising-world.net/thread/12491-create-asset-bundles/
- Forum: Assetbundle invisible (14863) — https://forum.rising-world.net/thread/14863-assetbundle-invisible/
- Forum: Code Schnipsel (12581) — https://forum.rising-world.net/thread/12581-code-schnipsel/