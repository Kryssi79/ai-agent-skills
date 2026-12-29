---
name: rising-world-plugin-erstellung
description: Erstellen eigener Plugins in Java und Kommunikation über die Plugin-API mit dem Rising World Sandbox-Spiel.
version: 0.2.0
author: Kryssi, Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [rising-world, plugin, java, api, modding, sandbox-game]
    related_skills: [rising-world-sandbox-game, rising-world-community-wiki]
---

# Rising World Plugin-Erstellung

Erstellen eigener **Plugins in Java** für das Sandbox-Spiel Rising World und
**Kommunikation über die Plugin-API** mit dem Spiel — die API erlaubt es, die
Spielfunktionalität durch benutzerdefinierte Plugins zu erweitern und anzupassen.

Gemeinsame Spiel-Fakten (Engine, Versionsgeschichte, Quellen) stehen im Skill
`rising-world-sandbox-game`.

## Wann verwenden

- Ein Rising-World-Plugin (Java) erstellen, erweitern oder debuggen.
- Die Plugin-API, ihre Events oder Chat-Befehle nutzen bzw. lernen.
- Ein Plugin bauen, im Spiel testen und mit der Community teilen.

## Nicht verwenden für

- Spiel-Fakten / Versionsgeschichte → `rising-world-sandbox-game`.
- Wiki-Dokumentation von Plugins → `rising-world-community-wiki`.
- Themen der alten Java-Version des Spiels (jMonkeyEngine) — außerhalb des Scopes.

## Toolchain-Fakten

- Die Plugin-API wurde mit **Update 0.6.5 (12. April 2023)** eingeführt.
- Ziel-Engine: **Unity 6000.3.22**; die Plugin-API nutzt **JDK 25 LTS**
  (rückwärtskompatibel zu JDK 20+). Für die Plugin-Programmierung ist die
  gleiche Unity-Version wie im Spiel ratsam.
- IDE: Eclipse („IDE for Java Developers“), NetBeans oder IntelliJ IDEA;
  optional **Gradle** als Build-Automatisierung (mit allen drei IDEs
  kompatibel, mit jeweiligen Plugins/Integrationen).

## Die API aus dem Spielverzeichnis einbinden

Das Spiel wird bereits mit der API-Bibliothek ausgeliefert: `PluginAPI.jar`
und das zugehörige Javadoc liegen im Spielverzeichnis unter
`RisingWorld\data\SDK\`. Wer die API aus dem Spielverzeichnis in den
Build-Pfad einbindet, greift immer automatisch auf die neueste API der
installierten Spiel-Version zu. Online-Javadoc:
https://javadoc.rising-world.net/latest/net/risingworld/api/package-summary.html

Die bei diesem Skill abgelegte Referenz `references/javadoc.md` ist der
**vollständige Index aller 25 Java-Pakete und 477 Klassen** der Plugin-API —
je Klasse mit Typ, Beschreibung und Online-Link. Wer schnell nachschlagen
will, welche Klasse existiert und in welchem Paket sie liegt, schlägt hier
nach (ohne das Javadoc lokal entpacken zu müssen).

Eclipse-Schritte (Beispiel-IDE):

1. JDK aus dem Spielverzeichnis einbinden (`...\RisingWorld_Data\Java\JDK`
   bzw. `/Data/Java/JDK`; Alternative: jdk.java.net/archive): in Eclipse
   `Window > Preferences > Java > Installed JREs > Add... > Standard VM >
   Next > Directory...` → JDK-Ordner wählen > `Finish`; Haken setzen >
   `Apply and Close`.
2. Neues Java-Projekt anlegen (`File > New > Java Project`), Name ohne
   Leerzeichen.
3. API in den Build-Pfad: Rechtsklick auf das Projekt > `Properties > Java
   Build Path > Libraries > Add External JARs...` → `PluginAPI.jar` aus
   `data\SDK\`; bei Bedarf auf den classpath verschieben > `Apply and Close`
   („Referenced Libraries“ erscheint im Projektbaum).
4. **Pitfall — rote Schlangenlinie über `import net.risingworld.api`**: alle
   Einträge unter `Properties > Java Build Path > Libraries` auf den
   classpath setzen, `module-info.java` löschen, speichern und Eclipse neu
   starten.

## Plugin-Klasse: Kommunikation über die Plugin-API

Muster: die Klasse `extends Plugin implements Listener`; in `onEnable()`
`registerEventListener(this)`; Event-Handler mit `@EventMethod` und passendem
Event-Typ (`PlayerConnectEvent`, `PlayerSpawnEvent`, `PlayerCommandEvent`, …).
`event.getPlayer()` liefert das `Player`-Objekt, über das mit dem Spiel
kommuniziert wird (`sendTextMessage`, `kill` u. a. — Details in der
API-Javadoc). Paketname klein schreiben (Domain-Konvention, z. B.
`net.mypackage.mainerstesplugin`).

```java
package net.mypackage.mainerstesplugin;

import net.risingworld.api.Plugin;
import net.risingworld.api.events.EventMethod;
import net.risingworld.api.events.Listener;
import net.risingworld.api.objects.Player;
import net.risingworld.api.events.player.PlayerConnectEvent;
import net.risingworld.api.events.player.PlayerSpawnEvent;
import net.risingworld.api.events.player.PlayerCommandEvent;

public class MyPluginClass extends Plugin implements Listener
{
    @Override
    public void onEnable()
    {
        registerEventListener(this);
        System.out.println(this.getName() + ":  ist geladen");
    }

    @Override
    public void onDisable()
    {
        System.out.println("Mein Plugin wurde entladen!");
    }

    @EventMethod
    public void onPlayerConnectEvent(PlayerConnectEvent event)
    {
        Player player = event.getPlayer();
        player.sendTextMessage("Player "+player.getName()+" Connect");
    }

    @EventMethod
    public void onPlayerSpawn(PlayerSpawnEvent event)
    {
        Player player = event.getPlayer();
        player.sendTextMessage("Player "+player.getName()+" Spawn");
    }

    @EventMethod
    public void onPlayerCommand(PlayerCommandEvent event)
    {
        // wird aufgerufen, wenn ein Spieler einen Befehl in den Chat eingibt
        String[] cmd = event.getCommand().split(" ");
        Player player = event.getPlayer();
        if (cmd[0].equalsIgnoreCase("/kill"))
        {
            player.kill();
        }
    }
}
```

## AssetBundles: Assets aus Unity in die Welt bringen

Unity-Seite — AssetBundles erstellen (Wiki:
https://wiki.rising-world.net/Plugin-Erstellung/Unity/AssetBundles_Erstellung):

- **Exakt die gleiche Unity-Version wie das Spiel** verwenden (aktuell
  Unity 6000.3.22); Projekt-Template **High Definition 3D (HDRP)** — die
  Render-Pipeline des Spiels ist HDRP, alle Materialien/Shader müssen
  HDRP-kompatibel sein.
- `PluginSDK.unitypackage` aus dem Spielverzeichnis `Data/SDK/` importieren
  (`Assets > Import Package > Custom Package...`, alle Einträge auswählen,
  im Dialog „Fix Layers“ mit „Fix now“ bestätigen).
- Jeder Unterordner unter `Assets/AssetBundles/` ergibt beim Build ein eigenes
  AssetBundle; das Menü `PluginSDK > Build Asset Bundles` erzeugt sie im
  Projekt-Ordner `Build/`.
- Skripte sind in Bundles **nicht** unterstützt (das Spiel nutzt IL2CPP und
  kann zur Laufzeit keine neuen Assemblies laden); Modelle und Texturen kann
  die API auch direkt von der Festplatte laden. Große AssetBundles vermeiden
  (Server-Datenmenge).

Java-Seite — Arbeiten mit AssetBundle (Wiki:
https://wiki.rising-world.net/Plugin-Erstellung/Java/Arbeiten_mit_AssetBundle):

```java
// AssetBundle aus dem Plugin-Ordner laden (Plugin.getPath() = Plugin-Verzeichnis)
AssetBundle bundle = AssetBundle.loadFromFile(getPath() + "/assets/MyBundle.bundle");

// Alle Asset-Namen aus dem Bundle auflisten
String[] names = bundle.getAllAssetNames();

// Prefab aus dem Bundle laden, in der Welt platzieren und an den Spieler hängen
PrefabAsset asset = PrefabAsset.loadFromAssetBundle(bundle, "MyPrefab.prefab");
Prefab prefab = new Prefab(asset);
prefab.setLayer(Layer.DEFAULT);                 // bestimmt die Kollision mit dem Spieler
prefab.setLocalPosition(player.getPosition());
player.addGameObject(prefab);                   // für diesen Spieler sichtbar
```

Die Asset-Klassen (`AssetBundle`, `PrefabAsset`, `ModelAsset`, `TextureAsset`,
`SoundAsset`, …) sind im Paket `net.risingworld.api.assets` dokumentiert:
https://javadoc.rising-world.net/latest/net/risingworld/api/assets/package-summary.html
— die vollständige Package-/Klassen-Übersicht der gesamten API liegt in
`references/javadoc.md` dieses Skills (alle 25 Pakete, 477 Klassen).

### AssetBundles mit KI-Agenten erstellen

KI-Agenten können Unity steuern, um AssetBundles zu bauen. Wichtigste
Werkzeuge:

- [Unity-Technologies/unity-agent-plugin](https://github.com/Unity-Technologies/unity-agent-plugin): offizielle Unity-Agent-Skills, inkl. `unity-cli`/`unity-pipeline` (Unity per Kommandozeile/Editor steuern).
- [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp): MCP-Server zwischen KI und Unity-Editor (Assets, Scenes, Builds); braucht Unity 2021.3+ und Python 3.10+ (`uv`).
- [m4bwav/unity-agent](https://github.com/m4bwav/unity-agent): Unity per CLI, Batchmode oder MCP-Brücke steuern.
- [hatayama/unity-cli-loop](https://github.com/hatayama/unity-cli-loop): KI steuert den Unity-Editor (Batch/Play Mode, windowless).
- [dyCuong03/unity-agent-team](https://github.com/dyCuong03/unity-agent-team): YooAsset-Bundle-Automation — andere Framework-Route, nicht das Rising-World-PluginSDK.

Alle brauchen eine laufende Unity-Instanz mit importiertem
`PluginSDK.unitypackage`; sie automatisieren den Rising-World-Build
(`PluginSDK > Build Asset Bundles` / Batchmode), ersetzen ihn aber nicht.

## plugin.yml — Pflicht-Definitionsdatei

- Ort: **`src/resources/plugin.yml`** — der resources-Ordner wird beim
  Kompilieren automatisch in das resultierende JAR übernommen.
- `main` = Pfad zur Hauptklasse des Plugins **inklusive des Pakets**.

```yaml
name: MyPluginName
main: net.mypackage.mainerstesplugin.MyPluginClass
version: 0.0.1
author: <AuthorName>
team: <your team, optional>
description: "RW Plugin description ..."
loadorder: 0
license: MIT
website: http://www.optional_homepage_url.com
```

Felder: `name`, `main`, `version`, `author` als Kernfelder; `team`,
`loadorder`, `license`, `website` optional. `loadorder` gibt an, ob das
Plugin früher oder später als andere Plugins geladen wird.

## Bauen, testen, dynamisch kompilieren

- Eclipse: Rechtsklick auf das Projekt > `Export > Java > JAR file`; die
  generierte `.jar` in das Plugins-Verzeichnis des Spiels legen:
  `RisingWorld\Plugins\<PluginName>\`.
- **Dynamisch kompilieren** (Code-Änderungen bei laufendem Spiel): alle
  JAR-Dateien aus dem Plugin-Ordner im Spiel entfernen und stattdessen eine
  `projectinfo.txt` ablegen —

```
name: TestPlugin
path: C:\Users\Name\Projects\Rising World\TestPlugin\src
libs: C:\Users\Name\Projects\Rising World\ToolsAPI
loadorder: -100
```

  Felder: `name`, `path` (src-Ordner des Plugin-Projekts), optional `libs`
  (wird beim Kompilieren in den Projekt-Ordner rüberkopiert), optional
  `loadorder`, optional Asset-Ordner/Pfade.

## Debugging

Remote-Debugging der Spiel-JVM mit der IDE ist möglich (Eclipse-Anleitung im
Wiki; RW-Forum-Thread „Plugin Remote debuggen“, 13433).

## Ressourcen und Quellen

- Wiki-Hauptseite: https://wiki.rising-world.net/Plugin-Erstellung
- Eclipse-Tutorial: https://wiki.rising-world.net/Plugin-Erstellung/Java/Eclipse_Entwicklungsumgebung
- Gradle-Seite: https://wiki.rising-world.net/Plugin-Erstellung/Java/Gradle
- Wiki-Kategorien: „Plugin-API“, „Plugin-Erstellung“
- API-Changelog / -Requests: Forum-Threads „API Requests“ und API-Changelog
- Forum: „Create a Plugin“ (4757), „Plugin-Template mit Gradle“ (12511),
  „Plugin Remote-Debuggen“ (13433), API-Changelog 0.9.3 (15504)
- Beispiel-Plugin der Community: QuickCopyPaste (Foxnyu)
- Referenzen dieses Skills: `references/javadoc.md` — **vollständige Liste
  aller 25 Java-Pakete und 477 Klassen** der Plugin-API (je Klasse: Typ,
  Beschreibung, Online-Link) zum schnellen Nachschlagen „welche Klasse
  existiert und in welchem Paket liegt“; mit „Siehe auch“-Links am Ende

Hinweis zur Lizenz: Wiki-Texte und Code-Beispiele stammen von
rising-world.net und stehen dort unter „Creative Commons
Attribution-ShareAlike“, sofern nicht anders angegeben.