# Rising World Plugin-API — JavaDoc-Vollindex

Vollständige Liste aller **Java-Pakete und -Klassen** der Rising-World-Plugin-API.
Ziel: ein KI-Agent ( oder Mensch ) schnell erkennt, **welche Klasse in welchem Paket liegt**
und welche Klassen überhaupt existieren — ohne jede Seite einzeln zu durchsuchen.

Die Skill-Hauptdatei `SKILL.md` verlinkt hierher, wenn API-Details nötig sind.

## Quellen und aktueller Stand

- **Online-Javadoc (immer aktuell):** https://javadoc.rising-world.net/
- **Community-Wiki (Plugin-Erstellung):** https://wiki.rising-world.net/Plugin-Erstellung
- **Das Spiel liefert die API mit:** im Spielverzeichnis unter
  `RisingWorld\data\SDK\` (Windows) bzw.
  `RisingWorld/_New Version/Data/SDK/` (Linux) liegen `javadoc.zip` und `PluginAPI.jar`.
  **Das Spielverzeichnis ist die maßgebliche Quelle** — dort ist die API immer auf dem
  Stand der installierten Spielversion. Die hier indexierten Klassen entsprechen dem
  mitgelieferten `references/javadoc.zip` (dieses Repo).

**Wichtig zu `references/javadoc/`:** Der entpackte Javadoc-Ordner ist per `.gitignore`
**nicht** in GitHub eingecheckt. Wer die vollständige browsbare Javadoc lokal braucht,
entpackt `references/javadoc.zip` frisch nach `references/javadoc/`:

```bash
unzip -o references/javadoc.zip -d references/javadoc/
```

Die Klassen-Links unten zeigen auf das **Online-Javadoc** (funktioniert ohne lokales
Entpacken). Die package-summary-Links jedes Pakets zeigen ebenfalls darauf.

## Alle Pakete (Schnellübersicht)

| Paket | Klassen/Typen | Online-Paket-Übersicht |
|---|---|---|
| `net.risingworld.api` | 6 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/package-summary.html) |
| `net.risingworld.api.assets` | 22 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/package-summary.html) |
| `net.risingworld.api.callbacks` | 2 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/callbacks/package-summary.html) |
| `net.risingworld.api.collider` | 6 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/collider/package-summary.html) |
| `net.risingworld.api.database` | 4 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/database/package-summary.html) |
| `net.risingworld.api.definitions` | 95 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/package-summary.html) |
| `net.risingworld.api.events` | 5 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/events/package-summary.html) |
| `net.risingworld.api.events.general` | 10 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/events/general/package-summary.html) |
| `net.risingworld.api.events.npc` | 18 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/package-summary.html) |
| `net.risingworld.api.events.player` | 84 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/package-summary.html) |
| `net.risingworld.api.events.player.inventory` | 8 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/inventory/package-summary.html) |
| `net.risingworld.api.events.player.ui` | 15 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/package-summary.html) |
| `net.risingworld.api.events.player.world` | 40 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/package-summary.html) |
| `net.risingworld.api.events.world` | 15 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/package-summary.html) |
| `net.risingworld.api.objects` | 30 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/package-summary.html) |
| `net.risingworld.api.objects.visuals` | 17 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/package-summary.html) |
| `net.risingworld.api.objects.world` | 6 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/world/package-summary.html) |
| `net.risingworld.api.sounds` | 2 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/sounds/package-summary.html) |
| `net.risingworld.api.ui` | 18 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/package-summary.html) |
| `net.risingworld.api.ui.style` | 26 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/package-summary.html) |
| `net.risingworld.api.utils` | 33 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/package-summary.html) |
| `net.risingworld.api.world` | 1 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/world/package-summary.html) |
| `net.risingworld.api.world.batch` | 3 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/world/batch/package-summary.html) |
| `net.risingworld.api.world.generator` | 1 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/world/generator/package-summary.html) |
| `net.risingworld.api.worldelements` | 10 | [package-summary](https://javadoc.rising-world.net/latest/net/risingworld/api/worldelements/package-summary.html) |

## Paket-Details

### `net.risingworld.api`

Kern der Plugin-API: Plugin-Basisklasse, Server, World, Timer und Internals. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`Internals`](https://javadoc.rising-world.net/latest/net/risingworld/api/Internals.html) | Klasse | Class which provides access to the internal API. |
| [`Plugin`](https://javadoc.rising-world.net/latest/net/risingworld/api/Plugin.html) | Klasse | Base class of all plugins. |
| [`Server`](https://javadoc.rising-world.net/latest/net/risingworld/api/Server.html) | Klasse | Represents the server object. |
| [`Server.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/Server.Type.html) | Enum | Server type |
| [`Timer`](https://javadoc.rising-world.net/latest/net/risingworld/api/Timer.html) | Klasse | A timer which executes at specified intervals. |
| [`World`](https://javadoc.rising-world.net/latest/net/risingworld/api/World.html) | Klasse | Represents the current server world. |

### `net.risingworld.api.assets`

Assets laden und verwalten: AssetBundles, Modelle, Texturen, Sounds, Prefabs, Materialien, Animationen und Videos. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`AnimationAsset`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/AnimationAsset.html) | Klasse | Represents an animation clip. |
| [`Asset`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/Asset.html) | Klasse | Abstract base class representing a reference to an asset. |
| [`Asset.Source`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/Asset.Source.html) | Enum | The asset source, i.e where it is loaded from |
| [`Asset.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/Asset.Type.html) | Enum | The asset type |
| [`AssetBundle`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/AssetBundle.html) | Klasse | An AssetBundle which was created in Unity. |
| [`MaterialAsset`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/MaterialAsset.html) | Klasse | Represents a material, which descibes the visual appearance of a game object. |
| [`MaterialAsset.Flags`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/MaterialAsset.Flags.html) | Enum | Represents a Mesh which can be populated programmatically. |
| [`MaterialAsset.MaterialType`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/MaterialAsset.MaterialType.html) | Enum | Represents a Mesh which can be populated programmatically. |
| [`MeshAsset`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/MeshAsset.html) | Klasse | Represents a Mesh which can be populated programmatically. |
| [`ModelAsset`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/ModelAsset.html) | Klasse | Represents a 3D model file. |
| [`ModelImportSettings`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/ModelImportSettings.html) | Klasse | You can use this object to get more control over the import settings for models. |
| [`ModelImportSettings.AnimationImportFlags`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/ModelImportSettings.AnimationImportFlags.html) | Enum | Represents a prefab. |
| [`ModelImportSettings.AnimationType`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/ModelImportSettings.AnimationType.html) | Enum | Represents a prefab. |
| [`ModelImportSettings.AnimationWrapMode`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/ModelImportSettings.AnimationWrapMode.html) | Enum | Represents a prefab. |
| [`ModelImportSettings.MaterialImportFlags`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/ModelImportSettings.MaterialImportFlags.html) | Enum | Represents a prefab. |
| [`ModelImportSettings.MeshImportFlags`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/ModelImportSettings.MeshImportFlags.html) | Enum | Represents a prefab. |
| [`ModelImportSettings.ModelPivot`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/ModelImportSettings.ModelPivot.html) | Enum | Represents a prefab. |
| [`PrefabAsset`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/PrefabAsset.html) | Klasse | Represents a prefab. |
| [`SoundAsset`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/SoundAsset.html) | Klasse | Represents a custom audio file (this could either be a sound effect or a music track). |
| [`StyleSheetAsset`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/StyleSheetAsset.html) | Klasse | Represents a UI Style Sheet (USS). |
| [`TextureAsset`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/TextureAsset.html) | Klasse | Represents a texture / image asset. |
| [`VideoAsset`](https://javadoc.rising-world.net/latest/net/risingworld/api/assets/VideoAsset.html) | Klasse | Represents a video which can be played on a UIVideo element. |

### `net.risingworld.api.callbacks`

Callbacks/Handler, z. B. für Webserver-Interaktion. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/callbacks/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`Callback`](https://javadoc.rising-world.net/latest/net/risingworld/api/callbacks/Callback.html) | Interface | A callback. |
| [`WebserverHandler`](https://javadoc.rising-world.net/latest/net/risingworld/api/callbacks/WebserverHandler.html) | Interface | Handler for HTTP requests targeting a route which was registered via Plugin.registerWebserverHandler(String, WebserverHandler). |

### `net.risingworld.api.collider`

Kollider für Physik und Kollision (Box-, Hull- und weitere Kollider-Typen). — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/collider/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`BoxCollider`](https://javadoc.rising-world.net/latest/net/risingworld/api/collider/BoxCollider.html) | Klasse | Represents a box collider, which has an (optional) offset and a size |
| [`Collider`](https://javadoc.rising-world.net/latest/net/risingworld/api/collider/Collider.html) | Klasse | Represents a collision shape. |
| [`Collider.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/collider/Collider.Type.html) | Enum | Determines the type of the collision shape. |
| [`HullCollider`](https://javadoc.rising-world.net/latest/net/risingworld/api/collider/HullCollider.html) | Klasse | Represents a hull collider, i.e a rough representation of a mesh collider |
| [`MeshCollider`](https://javadoc.rising-world.net/latest/net/risingworld/api/collider/MeshCollider.html) | Klasse | Represents a mesh-accurate collision shape |
| [`SphereCollider`](https://javadoc.rising-world.net/latest/net/risingworld/api/collider/SphereCollider.html) | Klasse | Represents a sphere collider, which has an (optional) offset and a radius |

### `net.risingworld.api.database`

Datenbank-Zugriff zum Persistieren von Spieler- und Welt-Daten. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/database/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`Database`](https://javadoc.rising-world.net/latest/net/risingworld/api/database/Database.html) | Interface | Database interface which represents a connection to an SQLite or MySQL database. |
| [`DatabaseType`](https://javadoc.rising-world.net/latest/net/risingworld/api/database/DatabaseType.html) | Enum | An enum to determine the database type (SQLite, MySQL etc). |
| [`WorldDatabase`](https://javadoc.rising-world.net/latest/net/risingworld/api/database/WorldDatabase.html) | Interface | Provides access to the current world database. |
| [`WorldDatabase.Target`](https://javadoc.rising-world.net/latest/net/risingworld/api/database/WorldDatabase.Target.html) | Enum | Represents a particular world database. |

### `net.risingworld.api.definitions`

API-Definitionen und Konstanten (viele Aufzählungen und Definitions-Klassen). — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`Biomes`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Biomes.html) | Klasse | Use the Definitions class to get a definition. |
| [`Biomes.Climate`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Biomes.Climate.html) | Enum | Climate region |
| [`Biomes.IslandType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Biomes.IslandType.html) | Enum | Terrain steepness/flatness setting |
| [`Biomes.Steepness`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Biomes.Steepness.html) | Enum | Terrain steepness/flatness setting |
| [`Biomes.Terrain`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Biomes.Terrain.html) | Enum | Use the Definitions class to get a definition. |
| [`Clothing`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Clothing.html) | Klasse | Use the Definitions class to get a definition. |
| [`Clothing.Function`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Clothing.Function.html) | Enum | Optional special functions of a clothing piece |
| [`Clothing.Gender`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Clothing.Gender.html) | Enum | Gender |
| [`Clothing.Race`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Clothing.Race.html) | Enum | Target race for a clothing piece (i.e which races can wear the garment?) |
| [`Clothing.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Clothing.Type.html) | Enum | Determines which area of the body is covered by a clothing piece |
| [`Constructions`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Constructions.html) | Klasse | Use the Definitions class to get a definition. |
| [`Constructions.Axis`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Constructions.Axis.html) | Enum | Local texture alignment of the special (white) surface of slope and cylinder elements |
| [`Constructions.BlockType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Constructions.BlockType.html) | Enum | Local texture alignment of the special (white) surface of slope and cylinder elements |
| [`Constructions.Category`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Constructions.Category.html) | Enum | Local texture alignment of the special (white) surface of slope and cylinder elements |
| [`Constructions.Face`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Constructions.Face.html) | Enum | Local texture alignment of the special (white) surface of slope and cylinder elements |
| [`Constructions.LocalUVSurface`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Constructions.LocalUVSurface.html) | Enum | Local texture alignment of the special (white) surface of slope and cylinder elements |
| [`Constructions.ShapeType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Constructions.ShapeType.html) | Enum | Construction type |
| [`Constructions.Size`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Constructions.Size.html) | Enum | Construction type |
| [`Constructions.TilingMode`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Constructions.TilingMode.html) | Enum | Construction type |
| [`Constructions.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Constructions.Type.html) | Enum | Construction type |
| [`Crafting`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Crafting.html) | Klasse | Use the Definitions class to get a definition. |
| [`Crafting.Category`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Crafting.Category.html) | Enum | General recipes category, ordered (ordinal) |
| [`Crafting.CraftingStationType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Crafting.CraftingStationType.html) | Enum | All subcategories, ordered (ordinal) |
| [`Crafting.RecipeType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Crafting.RecipeType.html) | Enum | All subcategories, ordered (ordinal) |
| [`Crafting.SubCategory`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Crafting.SubCategory.html) | Enum | All subcategories, ordered (ordinal) |
| [`Definitions`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Definitions.html) | Klasse | A static class which provides access to various game definitions. |
| [`Era`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Era.html) | Enum | Time epoch |
| [`Fishing`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Fishing.html) | Klasse | Use the Definitions class to get a definition. |
| [`Fishing.Location`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Fishing.Location.html) | Enum | Use the Definitions class to get a definition. |
| [`Fishing.Size`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Fishing.Size.html) | Enum | Use the Definitions class to get a definition. |
| [`Fishing.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Fishing.Type.html) | Enum | Use the Definitions class to get a definition. |
| [`Fishing.WaterType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Fishing.WaterType.html) | Enum | Use the Definitions class to get a definition. |
| [`Items`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.html) | Klasse | Use the Definitions class to get a definition. |
| [`Items.Axis`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.Axis.html) | Enum | General item category. |
| [`Items.Category`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.Category.html) | Enum | General item category. |
| [`Items.ConsumeType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.ConsumeType.html) | Enum | Determines which hands are required to control a vehicle or mount (per seat) |
| [`Items.ControlHands`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.ControlHands.html) | Enum | Determines which hands are required to control a vehicle or mount (per seat) |
| [`Items.Durability`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.Durability.html) | Enum | Determines in which hand an item is being held |
| [`Items.FoodCondition`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.FoodCondition.html) | Enum | Determines in which hand an item is being held |
| [`Items.FoodState`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.FoodState.html) | Enum | Determines in which hand an item is being held |
| [`Items.Group`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.Group.html) | Enum | Determines in which hand an item is being held |
| [`Items.Hand`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.Hand.html) | Enum | Determines in which hand an item is being held |
| [`Items.ItemInfoType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.ItemInfoType.html) | Enum | Item material (i.e material item consists of, e.g stone, wood, metal etc) |
| [`Items.ItemType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.ItemType.html) | Enum | Item material (i.e material item consists of, e.g stone, wood, metal etc) |
| [`Items.Material`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.Material.html) | Enum | Item material (i.e material item consists of, e.g stone, wood, metal etc) |
| [`Items.Modifier`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.Modifier.html) | Enum | Item modifiers. |
| [`Items.NpcCondition`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.NpcCondition.html) | Enum | The general item type |
| [`Items.PickingType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.PickingType.html) | Enum | The general item type |
| [`Items.ProjectileType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.ProjectileType.html) | Enum | The general item type |
| [`Items.Size`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.Size.html) | Enum | The general item type |
| [`Items.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.Type.html) | Enum | The general item type |
| [`Items.WeaponType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Items.WeaponType.html) | Enum | General weapon type |
| [`Npcs`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Npcs.html) | Klasse | Use the Definitions class to get a definition. |
| [`Npcs.AttackReaction`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Npcs.AttackReaction.html) | Enum | Determines how the npc reacts when being attacked |
| [`Npcs.Behaviour`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Npcs.Behaviour.html) | Enum | Describes the default npc behaviour |
| [`Npcs.CorpseType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Npcs.CorpseType.html) | Enum | Enum containing all corpse types, i.e what the game will do or spawn when the npc dies |
| [`Npcs.Gender`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Npcs.Gender.html) | Enum | Optional gender of the npc |
| [`Npcs.InteractionType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Npcs.InteractionType.html) | Enum | Determines the locomotion model of the npc (how it physically moves through the world) |
| [`Npcs.Locomotion`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Npcs.Locomotion.html) | Enum | Determines the locomotion model of the npc (how it physically moves through the world) |
| [`Npcs.LootType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Npcs.LootType.html) | Enum | Enum containing the loot types of the npc, i.e how it can be looted specifically or how the loot spawns |
| [`Npcs.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Npcs.Type.html) | Enum | Npc type, i.e whether it's an animal, human etc. |
| [`Objects`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Objects.html) | Klasse | Use the Definitions class to get a definition. |
| [`Objects.Axis`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Objects.Axis.html) | Enum | Object type |
| [`Objects.Material`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Objects.Material.html) | Enum | Object type |
| [`Objects.Pedestal`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Objects.Pedestal.html) | Enum | Object type |
| [`Objects.PivotSnapping`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Objects.PivotSnapping.html) | Enum | Object type |
| [`Objects.SelectorHelperMode`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Objects.SelectorHelperMode.html) | Enum | Object type |
| [`Objects.Size`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Objects.Size.html) | Enum | Object type |
| [`Objects.StorageType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Objects.StorageType.html) | Enum | Object type |
| [`Objects.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Objects.Type.html) | Enum | Object type |
| [`Plants`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Plants.html) | Klasse | Use the Definitions class to get a definition. |
| [`Plants.Category`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Plants.Category.html) | Enum | Plant approximate size / extents |
| [`Plants.Extent`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Plants.Extent.html) | Enum | Plant approximate size / extents |
| [`Plants.Size`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Plants.Size.html) | Enum | Plant type |
| [`Plants.Stage`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Plants.Stage.html) | Enum | Plant type |
| [`Plants.TerrainMaterialType`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Plants.TerrainMaterialType.html) | Enum | Plant type |
| [`Plants.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Plants.Type.html) | Enum | Plant type |
| [`Seasons`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Seasons.html) | Klasse | Use the Definitions class to get a definition. |
| [`Seasons.Season`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Seasons.Season.html) | Enum | Use the Definitions class to get a definition. |
| [`Skins`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Skins.html) | Klasse | Use the Definitions class to get a definition. |
| [`Skins.Gender`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Skins.Gender.html) | Enum | Represents terrain materials |
| [`Skins.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Skins.Type.html) | Enum | Represents terrain materials |
| [`Terrain`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Terrain.html) | Enum | Represents terrain materials |
| [`Vehicles`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Vehicles.html) | Klasse | Use the Definitions class to get a definition. |
| [`Vehicles.Category`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Vehicles.Category.html) | Enum | General vehicle category. |
| [`Vehicles.Component`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Vehicles.Component.html) | Enum | Vehicle component type |
| [`Vehicles.Hand`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Vehicles.Hand.html) | Enum | Determines which hand is used to operate the vehicle |
| [`Vehicles.Material`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Vehicles.Material.html) | Enum | Vehicle stage |
| [`Vehicles.Size`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Vehicles.Size.html) | Enum | Vehicle stage |
| [`Vehicles.Stage`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Vehicles.Stage.html) | Enum | Vehicle stage |
| [`Vehicles.Transmission`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Vehicles.Transmission.html) | Enum | Transmission type |
| [`Vehicles.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/Vehicles.Type.html) | Enum | Vehicle type |
| [`WeatherDefs`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/WeatherDefs.html) | Klasse | Use the Definitions class to get a definition. |
| [`WeatherDefs.Preset`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/WeatherDefs.Preset.html) | Enum | — |
| [`WeatherDefs.Thunder`](https://javadoc.rising-world.net/latest/net/risingworld/api/definitions/WeatherDefs.Thunder.html) | Enum | — |

### `net.risingworld.api.events`

Basis des Event-Systems: Listener, @EventMethod und Basis-Events. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/events/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`Cancellable`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/Cancellable.html) | Interface | Events that implement this interface are cancellable, i.e they can be cancelled by a plugin. |
| [`Event`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/Event.html) | Klasse | Base class for all events. |
| [`EventMethod`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/EventMethod.html) | Annotation | Annotation to mark a method to be called by an event. |
| [`Listener`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/Listener.html) | Interface | Implement this interface if your class should listen for any events. |
| [`Threading`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/Threading.html) | Enum | Determines the call mode for events. |

### `net.risingworld.api.events.general`

Allgemeine Events (u. a. Welt-, Server- und Chat-Events). — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/events/general/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`AddAdminEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/general/AddAdminEvent.html) | Klasse | Called when a player is added to the admin list. |
| [`HttpRequestEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/general/HttpRequestEvent.html) | Klasse | Called when a HTTP request is received by the webserver, targeting a route which was registered by a plugin (see Plugin.registerWebserverHandler(String)). |
| [`HttpRequestEvent.HttpMethod`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/general/HttpRequestEvent.HttpMethod.html) | Enum | Triggered when an input command was received by the server process, or more precisely, an input command which was received from the System.in input stream. |
| [`InputEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/general/InputEvent.html) | Klasse | Triggered when an input command was received by the server process, or more precisely, an input command which was received from the System.in input stream. |
| [`LateUpdateEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/general/LateUpdateEvent.html) | Klasse | Called every tick after the UpdateEvent has been called. |
| [`ReadyEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/general/ReadyEvent.html) | Klasse | Triggered when the game or server is fully initialized. |
| [`RemoveAdminEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/general/RemoveAdminEvent.html) | Klasse | Called when a player is removed from the admin list. |
| [`ShutdownEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/general/ShutdownEvent.html) | Klasse | Called when the game/server shuts down. |
| [`SkipNightEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/general/SkipNightEvent.html) | Klasse | Called when the night will be skipped (this happens when all players are sleeping in a bed during night time). |
| [`UpdateEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/general/UpdateEvent.html) | Klasse | Called every tick. |

### `net.risingworld.api.events.npc`

Events rund um NPCs. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`NpcAddClothesEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcAddClothesEvent.html) | Klasse | Called when a garment was added to an npc. |
| [`NpcAddSaddleBagEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcAddSaddleBagEvent.html) | Klasse | Called when a saddle bag is attached to the saddle of an npc/mount. Please note: The NpcAddClothesEvent is also called when a saddle bag is added |
| [`NpcAddSaddleEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcAddSaddleEvent.html) | Klasse | Called when a saddle is added to an npc/mount. Please note: The NpcAddClothesEvent is also called when a saddle is added |
| [`NpcAlertChangeEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcAlertChangeEvent.html) | Klasse | Called when the alert state of an npc changes, e.g. when it spots a player and attacks or flees, or when it calms down again. |
| [`NpcDamageEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcDamageEvent.html) | Klasse | Called when an npc takes any kind of damage (e.g fall damage). |
| [`NpcDamageEvent.Cause`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcDamageEvent.Cause.html) | Enum | Determines why the NpcDamageEvent was triggered exactly (i.e what's causing the damage). |
| [`NpcDeathEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcDeathEvent.html) | Klasse | Called when an npc dies. |
| [`NpcDeathEvent.Cause`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcDeathEvent.Cause.html) | Enum | Determines why the NpcDeathEvent was triggered exactly (i.e why the npc actually died). |
| [`NpcEnterAreaEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcEnterAreaEvent.html) | Klasse | Called when an npc enters an Area. |
| [`NpcHitNpcEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcHitNpcEvent.html) | Klasse | Called when an npc attacks another npc. |
| [`NpcLeaveAreaEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcLeaveAreaEvent.html) | Klasse | Called when an npc leaves an Area. |
| [`NpcRemoveClothesEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcRemoveClothesEvent.html) | Klasse | Called when a garment was removed from an npc. |
| [`NpcRemoveSaddleBagEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcRemoveSaddleBagEvent.html) | Klasse | Called when a saddle bag is removed from an npc/mount. Please note: The NpcRemoveClothesEvent is also called when a saddle bag is removed |
| [`NpcRemoveSaddleEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcRemoveSaddleEvent.html) | Klasse | Called when a saddle is removed from an npc/mount. Please note: The NpcRemoveClothesEvent is also called when a saddle is removed |
| [`NpcSpawnEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcSpawnEvent.html) | Klasse | Called when an npc is about to spawn. |
| [`NpcSpawnEvent.Origin`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcSpawnEvent.Origin.html) | Enum | ///////////////////////////////////////////////////////////////////////// |
| [`NpcTransformEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcTransformEvent.html) | Klasse | Called when an npc transforms, i.e when the npc id changes. |
| [`NpcTransformEvent.Trigger`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/npc/NpcTransformEvent.Trigger.html) | Enum | Determines why the NpcTransformEvent was triggered exactly (i.e what caused the npc to transform). |

### `net.risingworld.api.events.player`

Spieler-Events (Verbindung, Spawn, Befehle, Bewegung u. v. m.) — das größte Event-Paket. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`PlayGameMusicEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayGameMusicEvent.html) | Klasse | Called when a new music track starts playing for a player. |
| [`PlayerBanEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerBanEvent.html) | Klasse | Called when a player gets banned. |
| [`PlayerChangeBlockPositionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerChangeBlockPositionEvent.html) | Klasse | Called when a player changes his block position (for example by moving). |
| [`PlayerChangeEquippedItemEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerChangeEquippedItemEvent.html) | Klasse | Called when a player changes the equipped item. |
| [`PlayerChangeGameModeEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerChangeGameModeEvent.html) | Klasse | Called when a player changes his local game mode (i.e by using the command "setgamemode" or "gm"). |
| [`PlayerChangePositionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerChangePositionEvent.html) | Klasse | Called when a player changes his position (for example by moving). |
| [`PlayerChangeStateEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerChangeStateEvent.html) | Klasse | Called when a player changes this state. |
| [`PlayerChatEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerChatEvent.html) | Klasse | Called when a player sends a chat message. |
| [`PlayerCommandEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerCommandEvent.html) | Klasse | Called when a player enters a command into chat. |
| [`PlayerConnectEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerConnectEvent.html) | Klasse | Called when a player connects to the server. |
| [`PlayerConsumeItemEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerConsumeItemEvent.html) | Klasse | Called when a player consumes an item, e.g eats an apple. |
| [`PlayerCraftItemEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerCraftItemEvent.html) | Klasse | Called when the player crafts an item. |
| [`PlayerCreateAreaEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerCreateAreaEvent.html) | Klasse | Called when a player creates a new area (create mode F9 tools). |
| [`PlayerCreateBlueprintEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerCreateBlueprintEvent.html) | Klasse | Called when a player wants to create a new blueprint (i.e when he has already selected an area and wants to finally create the blueprint). |
| [`PlayerDamageEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerDamageEvent.html) | Klasse | Called when a player takes damage (e.g fall damage). |
| [`PlayerDamageEvent.Cause`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerDamageEvent.Cause.html) | Enum | Determines why the PlayerDamageEvent was triggered exactly (i.e what's causing the damage). |
| [`PlayerDeathEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerDeathEvent.html) | Klasse | Called when a player dies. |
| [`PlayerDeathEvent.Cause`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerDeathEvent.Cause.html) | Enum | Determines why the PlayerDeathEvent was triggered exactly (i.e what killed this player). |
| [`PlayerDisconnectEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerDisconnectEvent.html) | Klasse | Called when a player disconnects. |
| [`PlayerDismountNpcEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerDismountNpcEvent.html) | Klasse | Called when a player dismounts an npc / animal (e.g a horse). |
| [`PlayerDrinkWaterEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerDrinkWaterEvent.html) | Klasse | Called when a player drinks water from a pond. |
| [`PlayerDropItemEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerDropItemEvent.html) | Klasse | Called when the player drops an item. |
| [`PlayerDropItemFromStorageEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerDropItemFromStorageEvent.html) | Klasse | Called when a player drops an item from a storage (e.g a chest). |
| [`PlayerElementCollisionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerElementCollisionEvent.html) | Klasse | Called when a player enters a new Area |
| [`PlayerElementHitEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerElementHitEvent.html) | Klasse | Called when a player enters a new Area |
| [`PlayerElementInteractionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerElementInteractionEvent.html) | Klasse | Called when a player enters a new Area |
| [`PlayerEnterAreaEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerEnterAreaEvent.html) | Klasse | Called when a player enters a new Area |
| [`PlayerEnterBiomeEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerEnterBiomeEvent.html) | Klasse | Called when a player enters a new biome (not to be confused with a region). |
| [`PlayerEnterChunkEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerEnterChunkEvent.html) | Klasse | Called when a player enters a new chunk. |
| [`PlayerEnterSectorEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerEnterSectorEvent.html) | Klasse | Called when a player enters a new sector (island sector). |
| [`PlayerEnterVehicleEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerEnterVehicleEvent.html) | Klasse | Called when a player enters a vehicle. |
| [`PlayerEnterWorldPartEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerEnterWorldPartEvent.html) | Klasse | Called when a player enters a new world part. |
| [`PlayerEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerEvent.html) | Klasse | Base class for all player events. |
| [`PlayerExitVehicleEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerExitVehicleEvent.html) | Klasse | Called when a player exits a vehicle. |
| [`PlayerFishingBiteEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerFishingBiteEvent.html) | Klasse | Called when the player is fishing and a fish bites. |
| [`PlayerFishingCatchEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerFishingCatchEvent.html) | Klasse | Called when the player catches a fish, i.e successfully pulls it out of water. |
| [`PlayerFishingStartEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerFishingStartEvent.html) | Klasse | Called when a player starts fishing. |
| [`PlayerFishingStopEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerFishingStopEvent.html) | Klasse | Called when a player stops fishing without catching anything. |
| [`PlayerGameObjectHitEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerGameObjectHitEvent.html) | Klasse | Called when a player hits a game object. |
| [`PlayerGameObjectInteractionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerGameObjectInteractionEvent.html) | Klasse | Called when a player interacts (i.e presses the interaction key) with a game object. |
| [`PlayerHitItemEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerHitItemEvent.html) | Klasse | Called when a player hits a world item |
| [`PlayerHitNpcEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerHitNpcEvent.html) | Klasse | Called when a player hits / attacks an npc. |
| [`PlayerHitPlayerEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerHitPlayerEvent.html) | Klasse | Called when a player hits / attacks another player. |
| [`PlayerIllegalStateEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerIllegalStateEvent.html) | Klasse | Triggered when an "illegal state" error occurs for a player. |
| [`PlayerKeyEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerKeyEvent.html) | Klasse | Called when a player presses or releases a key on his keyboard. |
| [`PlayerKickEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerKickEvent.html) | Klasse | Called when a player gets kicked. |
| [`PlayerLeaveAreaEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerLeaveAreaEvent.html) | Klasse | Called when a player leaves an Area |
| [`PlayerLocationTickerEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerLocationTickerEvent.html) | Klasse | Called when the location ticker text (lower left corner of the screen) of the player changes. |
| [`PlayerMountNpcEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerMountNpcEvent.html) | Klasse | Called when a player mounts an npc / animal (e.g a horse). |
| [`PlayerMouseButtonEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerMouseButtonEvent.html) | Klasse | Called when a player presses or releases a mouse button. |
| [`PlayerNpcEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerNpcEvent.html) | Klasse | Base class for all player - npc related events. |
| [`PlayerNpcFeedEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerNpcFeedEvent.html) | Klasse | Called when a player feeds an npc, i.e uses the interaction key on an animal while holding a food item the animal accepts (see npc feeding definitions). Cancelling this event prevents the feeding (no item is consumed). |
| [`PlayerNpcInteractionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerNpcInteractionEvent.html) | Klasse | Called when a player interacts (i.e presses the interaction key) with an npc. |
| [`PlayerNpcInventoryAccessEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerNpcInventoryAccessEvent.html) | Klasse | Called when a player accesses the inventory of an npc (when he accesses the saddle bags of a mount, for example). |
| [`PlayerNpcLeashEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerNpcLeashEvent.html) | Klasse | Called when a player leashes an npc. |
| [`PlayerNpcPickupEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerNpcPickupEvent.html) | Klasse | Called when a player tries to pick up an npc (typically a small or baby animal). |
| [`PlayerNpcShearEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerNpcShearEvent.html) | Klasse | Called when a player shears an npc. |
| [`PlayerNpcUnleashEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerNpcUnleashEvent.html) | Klasse | Called when a player unleashes an npc. |
| [`PlayerObjectInteractionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerObjectInteractionEvent.html) | Klasse | Called when a player interacts (i.e presses the interaction key) with a default game object (e.g furniture). |
| [`PlayerPermissionGroupChangeEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerPermissionGroupChangeEvent.html) | Klasse | Called when the permission group of a player changes. |
| [`PlayerPickupItemEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerPickupItemEvent.html) | Klasse | Called when the player picks up a world item. |
| [`PlayerPlayerInteractionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerPlayerInteractionEvent.html) | Klasse | Called when a player interacts (i.e presses the interaction key) with another player. |
| [`PlayerPrivateMessageEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerPrivateMessageEvent.html) | Klasse | Called when a player sends a private message to another player. |
| [`PlayerProcessItemEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerProcessItemEvent.html) | Klasse | Called when the player "processes" an item in his inventory. |
| [`PlayerRespawnEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerRespawnEvent.html) | Klasse | Called when a player respawns after death. |
| [`PlayerSetSignTextEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerSetSignTextEvent.html) | Klasse | Called when a player changes the text on a sign. |
| [`PlayerSetSpawnPointEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerSetSpawnPointEvent.html) | Klasse | Called when a player updates a spawn point. |
| [`PlayerSoundEndEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerSoundEndEvent.html) | Klasse | Called when a sound played by a plugin ended on the client of a player (see PlayerSoundEndEvent.getReason()). |
| [`PlayerSoundEndEvent.Reason`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerSoundEndEvent.Reason.html) | Enum | Why the sound ended |
| [`PlayerSoundStartEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerSoundStartEvent.html) | Klasse | Called when a sound played by a plugin actually starts playing on the client of a player, i.e. after the client has downloaded and loaded the sound file (see Player.playSound(net.risingworld.api.assets.SoundAsset)). |
| [`PlayerSpawnEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerSpawnEvent.html) | Klasse | Called when a player spawns after connecting. |
| [`PlayerStartFlyingEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerStartFlyingEvent.html) | Klasse | Called when a player starts flying (F2) |
| [`PlayerStopFlyingEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerStopFlyingEvent.html) | Klasse | Called when a player stops flying (F2) |
| [`PlayerStorageAccessEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerStorageAccessEvent.html) | Klasse | Called when a player accesses a storage object (e.g a chest). |
| [`PlayerTakeOffClothesEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerTakeOffClothesEvent.html) | Klasse | Called when a player takes off on a garment. |
| [`PlayerTeleportEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerTeleportEvent.html) | Klasse | Called when a player is teleported to another location. |
| [`PlayerTeleportEvent.Cause`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerTeleportEvent.Cause.html) | Enum | Determines what caused the teleportation |
| [`PlayerUpdateStatusEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerUpdateStatusEvent.html) | Klasse | Called when the player status updates (e.g hunger, thirst, temperature etc). |
| [`PlayerUpdateStatusEvent.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerUpdateStatusEvent.Type.html) | Enum | Status update type |
| [`PlayerVehicleEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerVehicleEvent.html) | Klasse | Base class for all player - vehicle related events. |
| [`PlayerVehicleStorageAccessEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerVehicleStorageAccessEvent.html) | Klasse | Called when a player accesses a storage which is attached to a vehicle (e.g the storage of a boat). |
| [`PlayerWeaponFireEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerWeaponFireEvent.html) | Klasse | Called when a player fires a weapon (includes firearms and other ranged weapons like bows, but also spears, grenades etc). |
| [`PlayerWeaponReloadEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerWeaponReloadEvent.html) | Klasse | Called when a player reloads a weapon. |
| [`PlayerWearClothesEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/PlayerWearClothesEvent.html) | Klasse | Called when a player puts on a garment. |

### `net.risingworld.api.events.player.inventory`

Inventar-Events eines Spielers. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/inventory/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`PlayerInventoryAddItemEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/inventory/PlayerInventoryAddItemEvent.html) | Klasse | Called when an item is added to the players inventory. |
| [`PlayerInventoryAddItemEvent.Origin`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/inventory/PlayerInventoryAddItemEvent.Origin.html) | Enum | ///////////////////////////////////////////////////////////////////////// |
| [`PlayerInventoryItemEditEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/inventory/PlayerInventoryItemEditEvent.html) | Klasse | Called when an item in inventory gets modified. |
| [`PlayerInventoryItemEditEvent.EditType`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/inventory/PlayerInventoryItemEditEvent.EditType.html) | Enum | ///////////////////////////////////////////////////////////////////////// |
| [`PlayerInventoryMoveItemEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/inventory/PlayerInventoryMoveItemEvent.html) | Klasse | Called when an item in the players inventory is moved to another slot in the inventory. |
| [`PlayerInventoryToStorageEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/inventory/PlayerInventoryToStorageEvent.html) | Klasse | Called when an item is moved from the player inventory to a storage (e.g a chest). |
| [`PlayerStorageMoveItemEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/inventory/PlayerStorageMoveItemEvent.html) | Klasse | Called when an item in a storage is moved to another slot in the storage. |
| [`PlayerStorageToInventoryEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/inventory/PlayerStorageToInventoryEvent.html) | Klasse | Called when an item is moved from a storage (e.g a chest) to the player inventory. |

### `net.risingworld.api.events.player.ui`

UI-Events (Oberfläche/Bedienung pro Spieler). — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`PlayerChangeCraftingAmountEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerChangeCraftingAmountEvent.html) | Klasse | Called when a player changes the amount of items to craft in the crafting menu (e.g. via the plus/minus buttons or the input field). |
| [`PlayerChangeScreenResolutionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerChangeScreenResolutionEvent.html) | Klasse | Called when a player changes his ingame screen resolution. |
| [`PlayerFileUploadEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerFileUploadEvent.html) | Klasse | Called when the upload of a ClientFile is finished (successful or not, see PlayerFileUploadEvent.getResult()). |
| [`PlayerFileUploadEvent.Result`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerFileUploadEvent.Result.html) | Enum | The result of an upload. |
| [`PlayerSelectCraftingRecipeEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerSelectCraftingRecipeEvent.html) | Klasse | Called when a player selects a recipe in the crafting menu, or a variant (e.g. a texture or shape) of the currently selected recipe. |
| [`PlayerSelectFileEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerSelectFileEvent.html) | Klasse | Called when a player selected a file in the file browser (or closed the file browser without selecting a file). |
| [`PlayerToggleChatEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerToggleChatEvent.html) | Klasse | Called when a player opens or closes the chat input, i.e when the player starts or stops typing a chat message. |
| [`PlayerToggleInventoryEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerToggleInventoryEvent.html) | Klasse | Called when a player opens or closes the inventory. |
| [`PlayerUIElementClickEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerUIElementClickEvent.html) | Klasse | Called when an item in inventory is dragged & dropped on a UIElement. |
| [`PlayerUIElementDropItemEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerUIElementDropItemEvent.html) | Klasse | Called when an item in inventory is dragged & dropped on a UIElement. |
| [`PlayerUIInputTextEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerUIInputTextEvent.html) | Klasse | Called when a player enters a text into a UITextField, or more precisely, once he either presses enter or once the textfield loses the focus (i.e the player clicks somewhere else) |
| [`PlayerUITextFieldChangeEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerUITextFieldChangeEvent.html) | Klasse | Called when a player changes a UITextField, i.e when he enters or removes any characters to/from the text field. |
| [`PlayerUIVideoEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerUIVideoEvent.html) | Klasse | Called when the playback state of a UIVideo element changes on the client of a player, e.g when the video is prepared (loaded), started, ended or when an error occurred (unsupported format or unreachable URL). |
| [`PlayerUIVideoEvent.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerUIVideoEvent.Type.html) | Enum | The event type |
| [`PlayerUIZoomViewChangeEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/ui/PlayerUIZoomViewChangeEvent.html) | Klasse | Called when the view of a UIZoomView element changes on a client, i.e. when the player pans or zooms (reported with a short delay), when the plugin changes the view (e.g. UIZoomView.fitContent()) or when the size of the zoom view changes. |

### `net.risingworld.api.events.player.world`

Welt-Events pro Spieler (Bauen, Abbau, Interaktion u. v. m.). — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`PlayerChangeConstructionColorEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerChangeConstructionColorEvent.html) | Klasse | Called when a player paints a construction element. |
| [`PlayerChangeObjectColorEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerChangeObjectColorEvent.html) | Klasse | Called when a player paints an object (i.e changes the color of an object element, e.g furniture, doors etc). |
| [`PlayerChangeObjectInfoEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerChangeObjectInfoEvent.html) | Klasse | Called when the info ID of an object changes. |
| [`PlayerChangeObjectStatusEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerChangeObjectStatusEvent.html) | Klasse | Called when the player changes the status of an object. |
| [`PlayerChangeVegetationColorEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerChangeVegetationColorEvent.html) | Klasse | Called when a player paints a plant (i.e changes the color of a plant). |
| [`PlayerConstructionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerConstructionEvent.html) | Klasse | Base class for any kind of interactions (destroy, pickup, use etc) with construction elements (planks, beams, windows, posters etc). |
| [`PlayerCreativePlaceVegetationEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerCreativePlaceVegetationEvent.html) | Klasse | Called when a player uses the creative placement tools (F6) to place vegetations. |
| [`PlayerCreativeRemoveConstructionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerCreativeRemoveConstructionEvent.html) | Klasse | Called when a player uses the creative removal tools (F7) to remove a construction element. |
| [`PlayerCreativeRemoveObjectEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerCreativeRemoveObjectEvent.html) | Klasse | Called when a player uses the creative removal tools (F7) to remove an object (e.g furniture). |
| [`PlayerCreativeRemoveVegetationEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerCreativeRemoveVegetationEvent.html) | Klasse | Called when a player uses the creative removal tools (F7) to remove a plant. |
| [`PlayerCreativeTerrainEditEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerCreativeTerrainEditEvent.html) | Klasse | Called when a player uses the creative terrain edit tools (F5) to edit the terrain (e.g remove, place, smooth etc). |
| [`PlayerCreativeTerrainEditEvent.EditMode`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerCreativeTerrainEditEvent.EditMode.html) | Enum | ///////////////////////////////////////////////////////////////////////// |
| [`PlayerDestroyConstructionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerDestroyConstructionEvent.html) | Klasse | Called when a player destroys a construction element. |
| [`PlayerDestroyObjectEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerDestroyObjectEvent.html) | Klasse | Called when a player destroys an object (furniture, doors, lamps etc). |
| [`PlayerDestroyTerrainEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerDestroyTerrainEvent.html) | Klasse | Called when a player digs a hole, i.e destroys terrain. |
| [`PlayerDestroyVegetationEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerDestroyVegetationEvent.html) | Klasse | Called when a player destroys a plant (e.g cuts a tree). |
| [`PlayerEditConstructionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerEditConstructionEvent.html) | Klasse | Called when a player edits a construction element (e.g changes texture, rotation, position etc). |
| [`PlayerGravitySnapObjectEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerGravitySnapObjectEvent.html) | Klasse | Called when a floating object "snaps down" to the ground instead of breaking after losing contact to the ground (gravity). |
| [`PlayerGravitySnapVegetationEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerGravitySnapVegetationEvent.html) | Klasse | Called when a floating plant "snaps down" to the ground instead of breaking after losing contact to the ground (gravity). |
| [`PlayerHitConstructionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerHitConstructionEvent.html) | Klasse | Called when a player hits a construction element (e.g planks, beams, posters etc). |
| [`PlayerHitObjectEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerHitObjectEvent.html) | Klasse | Called when a player hits an object (e.g furniture, doors, lamps etc). |
| [`PlayerHitTerrainEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerHitTerrainEvent.html) | Klasse | Called when a player hits terrain with a tool (e.g pickaxe). |
| [`PlayerHitVegetationEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerHitVegetationEvent.html) | Klasse | Called when a player hits a plant (e.g a tree, bush, flowers etc). |
| [`PlayerHitWaterEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerHitWaterEvent.html) | Klasse | Called when a player hits water with a tool (e.g pickaxe). |
| [`PlayerObjectEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerObjectEvent.html) | Klasse | Base class for any kind of interactions (destroy, pickup, use etc) with objects (like furniture, doors, lamps etc). |
| [`PlayerPlaceBlueprintEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerPlaceBlueprintEvent.html) | Klasse | Called when a player wants to place a blueprint, i.e a blueprint which was already created previously. |
| [`PlayerPlaceConstructionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerPlaceConstructionEvent.html) | Klasse | Called when a player places a construction element. |
| [`PlayerPlaceGrassEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerPlaceGrassEvent.html) | Klasse | Called when a player replants grass. |
| [`PlayerPlaceItemEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerPlaceItemEvent.html) | Klasse | Called when a player places an item in the world. |
| [`PlayerPlaceObjectEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerPlaceObjectEvent.html) | Klasse | Called when a player places an objects (furniture, doors, lamps, chests etc). |
| [`PlayerPlaceTerrainEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerPlaceTerrainEvent.html) | Klasse | Called when a player places terrain (i.e dirt, stone, gravel etc) in the world. |
| [`PlayerPlaceVegetationEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerPlaceVegetationEvent.html) | Klasse | Called when the player places a plant (saplings, seedlings etc). |
| [`PlayerPlaceWaterEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerPlaceWaterEvent.html) | Klasse | Called when a player places water in the world. |
| [`PlayerRemoveConstructionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerRemoveConstructionEvent.html) | Klasse | Called when a player removes a construction element without destroying it, i.e. by picking it up with a sledgehammer. |
| [`PlayerRemoveGrassEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerRemoveGrassEvent.html) | Klasse | Called when a player removes/cuts grass. |
| [`PlayerRemoveObjectEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerRemoveObjectEvent.html) | Klasse | Called when a player removes an object (furniture, doors, lamps etc) without destroying it (usually this is called when a player deconstructs an object, i.e. when he picks it up by holding his interaction key or by using a sledgehammer). |
| [`PlayerRemoveVegetationEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerRemoveVegetationEvent.html) | Klasse | Called when a player removes a plant without destroying it. |
| [`PlayerRemoveWaterEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerRemoveWaterEvent.html) | Klasse | Called when a player removes water. |
| [`PlayerVegetationEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerVegetationEvent.html) | Klasse | Base class for any kind of interactions (destroy, pickup, plant etc) with vegetations. |
| [`PlayerWorldEditEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/player/world/PlayerWorldEditEvent.html) | Klasse | Base class for all player world/terrain events. |

### `net.risingworld.api.events.world`

Welt-Events (allgemein, nicht spielerbezogen). — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`ExplosionEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/ExplosionEvent.html) | Klasse | Called when an explosion is triggered (e.g caused by tnt). |
| [`FireworkEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/FireworkEvent.html) | Klasse | Called when a firework is triggered (e.g caused by a firework rocket). |
| [`ItemTransformEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/ItemTransformEvent.html) | Klasse | Called when a world item transforms, i.e when the item id changes. |
| [`ItemTransformEvent.Trigger`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/ItemTransformEvent.Trigger.html) | Enum | Determines why the ItemTransformEvent was triggered exactly (i.e what caused the item to transform). |
| [`LightningStrikeEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/LightningStrikeEvent.html) | Klasse | Called when a lightning strikes a target. |
| [`MetaObjectEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/MetaObjectEvent.html) | Klasse | Abstract class representing all meta object events. |
| [`MetaObjectStatusChangeEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/MetaObjectStatusChangeEvent.html) | Klasse | Called when the status of a meta object changes, e.g if a furnace is turned on/off, runs out of fuel etc. |
| [`PlantGrowthEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/PlantGrowthEvent.html) | Klasse | Called when a plant grows (i.e transition to next growth stage). Note: Most growable plants have multiple "growth stages", so a sapling usually never turns into a fully grown plant directly. |
| [`ProjectileFireEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/ProjectileFireEvent.html) | Klasse | Called when a projectile was fired. |
| [`ProjectileHitEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/ProjectileHitEvent.html) | Klasse | Called when a projectile hits a target. |
| [`ProjectileHitEvent.Target`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/ProjectileHitEvent.Target.html) | Enum | Determines the hit target type. |
| [`SeasonChangeEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/SeasonChangeEvent.html) | Klasse | Called when the season changes, i.e when it switches to spring, summer, autumn or winter. |
| [`WeatherChangeEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/WeatherChangeEvent.html) | Klasse | Called when the weather changes. |
| [`WorldItemEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/WorldItemEvent.html) | Klasse | Abstract class representing all world item events. |
| [`WorldItemStatusChangeEvent`](https://javadoc.rising-world.net/latest/net/risingworld/api/events/world/WorldItemStatusChangeEvent.html) | Klasse | Called when the status of a world item changes etc. |

### `net.risingworld.api.objects`

Spiel-Objekte, z. B. Player und Items. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`Area`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Area.html) | Klasse | An Area describes an area in the game world. |
| [`ClientFile`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/ClientFile.html) | Klasse | Represents a file on the hard drive of a player, i.e. a file the player has selected in the file browser (see Player.showFileBrowser(java.lang.String, java.lang.String[], net.risingworld.api.callbacks.Callback)). |
| [`Clothes`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Clothes.html) | Klasse | An object representing the current clothes of players and certain npcs. |
| [`Clothes.Garment`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Clothes.Garment.html) | Klasse | Represents a single piece of clothing. |
| [`Corpse`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Corpse.html) | Klasse | Representing a dead body. |
| [`Corpse.CorpseType`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Corpse.CorpseType.html) | Enum | Represents a custom image (i.e a "poster"). |
| [`CustomImage`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/CustomImage.html) | Klasse | Represents a custom image (i.e a "poster"). |
| [`Inventory`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Inventory.html) | Klasse | Represents the inventory of a player (both online or offline players). |
| [`Inventory.SlotType`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Inventory.SlotType.html) | Enum | Determines the "inventory type" or "slot type", i.e the category in the inventory (regular inventory items, hotbar, equipment etc.) |
| [`Item`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Item.html) | Klasse | Represents an item that exists in the inventory of a player or in a storage box. Please note that this item does not really exists in the game world. |
| [`Item.BlueprintItem`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Item.BlueprintItem.html) | Klasse | Represents a blueprint item in the inventory of a player or in a storage box. A blueprint item is a ready-to-use blueprint (this does not apply to empty blueprints!), i.e a blueprint item representing an actual blueprint. |
| [`Item.ClothingItem`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Item.ClothingItem.html) | Klasse | Represents a clothing item in the inventory of a player or in a storage box. This is any type of clothes (or headgear or accessory). |
| [`Item.ConstructionItem`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Item.ConstructionItem.html) | Klasse | Represents a construction item in the inventory of a player or in a storage box. This is, for example, a block. |
| [`Item.ObjectItem`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Item.ObjectItem.html) | Klasse | Represents an object item in the inventory of a player or in a storage box. This is, for example, a furniture item. |
| [`MetaObject`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/MetaObject.html) | Klasse | Represents a meta object, which is typically any kind of processing station, e.g a furnace, grinders, cooking station etc. |
| [`Npc`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Npc.html) | Klasse | Represents an npc, i.e animals, humans, monsters etc. |
| [`Npc.AlertState`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Npc.AlertState.html) | Enum | The alert state of an npc. |
| [`Player`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Player.html) | Klasse | Represents a player. |
| [`Player.State`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Player.State.html) | Enum | Represents the player state. |
| [`Sign`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Sign.html) | Klasse | Represents a sign object. |
| [`Skin`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Skin.html) | Klasse | An object representing the current visual appearance of players and human npc. |
| [`Skin.Gender`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Skin.Gender.html) | Enum | Represents a storage. |
| [`Storage`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Storage.html) | Klasse | Represents a storage. |
| [`Storage.StorageType`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Storage.StorageType.html) | Enum | Determines the type of a storage, i.e what the storage belongs to. |
| [`Time`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Time.html) | Klasse | Represents a vehicle |
| [`Time.MoonPhase`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Time.MoonPhase.html) | Enum | Represents a vehicle |
| [`Time.Unit`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Time.Unit.html) | Enum | Represents a vehicle |
| [`Vehicle`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/Vehicle.html) | Klasse | Represents a vehicle |
| [`WorldItem`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/WorldItem.html) | Klasse | Represents an item that exists in the game world, for example an item that has been dropped by a player. |
| [`WorldItem.WorldItemType`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/WorldItem.WorldItemType.html) | Enum | — |

### `net.risingworld.api.objects.visuals`

Visuelle bzw. Render-Objekte. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`Blur`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/Blur.html) | Klasse | Post-processing effect: Screen-wide blur effect (gaussian blur). |
| [`ChromaticAberration`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/ChromaticAberration.html) | Klasse | Post-processing effect: Chromatic abberation effect (sometimes also called color/scene fringing). |
| [`ColorFilter`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/ColorFilter.html) | Klasse | Post-processing effect: Color filter applied to the screen. |
| [`Contrast`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/Contrast.html) | Klasse | Post-processing effect: Screen contrast adjustment. |
| [`DarkTones`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/DarkTones.html) | Klasse | Post-processing effect: Dark tone adjustment, i.e adjustment of dark areas / shadows on the screen. |
| [`Exposure`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/Exposure.html) | Klasse | Post-processing effect: Fixed exposure effect. |
| [`FilmGrain`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/FilmGrain.html) | Klasse | Post-processing effect: Film grain (noise) effect. |
| [`FilmGrain.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/FilmGrain.Type.html) | Enum | Determines the noise type (and size) of the film grain effect |
| [`Fog`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/Fog.html) | Klasse | Post-processing effect: Global fog. |
| [`Highlights`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/Highlights.html) | Klasse | Post-processing effect: Highlight adjustment, i.e adjustment of bright areas on the screen. |
| [`Hue`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/Hue.html) | Klasse | Post-processing effect: Screen hue shift. |
| [`LensDistortion`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/LensDistortion.html) | Klasse | Post-processing effect: Screen distortion effect. |
| [`Midtones`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/Midtones.html) | Klasse | Post-processing effect: Midtone adjustment, i.e adjustment of medium shades on the screen. |
| [`PostProcessing`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/PostProcessing.html) | Klasse | Handles various post processing effects. |
| [`Saturation`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/Saturation.html) | Klasse | Post-processing effect: Screen color saturation adjustment. |
| [`Vignette`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/Vignette.html) | Klasse | Post-processing effect: Vignette effect (color applied to the corners of the screen). |
| [`WhiteBalance`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/visuals/WhiteBalance.html) | Klasse | Post-processing effect: White balance effect. |

### `net.risingworld.api.objects.world`

Welt-Objekte. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/world/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`Chunk`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/world/Chunk.html) | Klasse | Represents an chunk. |
| [`ChunkPart`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/world/ChunkPart.html) | Klasse | Represents a chunk part. |
| [`ConstructionElement`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/world/ConstructionElement.html) | Klasse | Represents a "ConstructionElement" which was placed in the world (or spawned naturally). |
| [`ObjectElement`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/world/ObjectElement.html) | Klasse | Represents an "ObjectElement" which was placed in the world (or spawned naturally). |
| [`Plant`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/world/Plant.html) | Klasse | Represents a plant which was planted in the world (or spawned naturally). |
| [`Plant.Flags`](https://javadoc.rising-world.net/latest/net/risingworld/api/objects/world/Plant.Flags.html) | Enum | — |

### `net.risingworld.api.sounds`

Sound-System der API. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/sounds/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`GameSound`](https://javadoc.rising-world.net/latest/net/risingworld/api/sounds/GameSound.html) | Klasse | Represents a game sound instance, i.e a sound effect of the game which was played for a particular player (see Player.playGameSound(java.lang.String)). One-shot sounds are released automatically once they have finished playing. |
| [`Sound`](https://javadoc.rising-world.net/latest/net/risingworld/api/sounds/Sound.html) | Klasse | Represents a sound instance (typically bound to a particular player). |

### `net.risingworld.api.ui`

UI-Elemente (Oberfläche, Buttons, Labels u. v. m.). — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`ItemTooltip`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/ItemTooltip.html) | Klasse | Represents a custom tooltip for a particular item. |
| [`ItemTooltip.Mode`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/ItemTooltip.Mode.html) | Enum | Determines how the text of a section is combined with the original (vanilla) text |
| [`MessageBoxButtons`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/MessageBoxButtons.html) | Enum | Possible button combinations for built-in message boxes. |
| [`UIElement`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UIElement.html) | Klasse | Base UI element. |
| [`UILabel`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UILabel.html) | Klasse | Represents a label. |
| [`UIMesh`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UIMesh.html) | Klasse | Represents a UI mesh. |
| [`UIPainter2D`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UIPainter2D.html) | Klasse | A simplified version of the UIMesh element. |
| [`UIPainter2D.ArcDirection`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UIPainter2D.ArcDirection.html) | Enum | Represents a dynamic scroll view. |
| [`UIPainter2D.FillRule`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UIPainter2D.FillRule.html) | Enum | Represents a dynamic scroll view. |
| [`UIPainter2D.LineCap`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UIPainter2D.LineCap.html) | Enum | Represents a dynamic scroll view. |
| [`UIPainter2D.LineJoin`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UIPainter2D.LineJoin.html) | Enum | Represents a dynamic scroll view. |
| [`UIScrollView`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UIScrollView.html) | Klasse | Represents a dynamic scroll view. |
| [`UIScrollView.ScrollViewMode`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UIScrollView.ScrollViewMode.html) | Enum | When adding a root UI element to the player UI, this flag determines where the element will be attached to. |
| [`UIScrollView.ScrollerVisibility`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UIScrollView.ScrollerVisibility.html) | Enum | When adding a root UI element to the player UI, this flag determines where the element will be attached to. |
| [`UITarget`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UITarget.html) | Enum | When adding a root UI element to the player UI, this flag determines where the element will be attached to. |
| [`UITextField`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UITextField.html) | Klasse | Represents a text field, i.e an element where the player can enter text. |
| [`UIVideo`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UIVideo.html) | Klasse | Represents a UI element which plays a video (this can be considered a video player). |
| [`UIZoomView`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/UIZoomView.html) | Klasse | Represents a view which can be panned (dragged with the mouse) and zoomed (mouse wheel), similar to the ingame map. |

### `net.risingworld.api.ui.style`

UI-Stile und Stylesheet-Elemente. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`Align`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/Align.html) | Enum | Represents the style of an UIElement. |
| [`DisplayStyle`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/DisplayStyle.html) | Enum | Represents the style of an UIElement. |
| [`FlexDirection`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/FlexDirection.html) | Enum | Represents the style of an UIElement. |
| [`Font`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/Font.html) | Enum | Represents the style of an UIElement. |
| [`FontStyle`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/FontStyle.html) | Enum | Represents the style of an UIElement. |
| [`Justify`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/Justify.html) | Enum | Represents the style of an UIElement. |
| [`Overflow`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/Overflow.html) | Enum | Represents the style of an UIElement. |
| [`OverflowClipBox`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/OverflowClipBox.html) | Enum | Represents the style of an UIElement. |
| [`Pivot`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/Pivot.html) | Enum | Represents the style of an UIElement. |
| [`Position`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/Position.html) | Enum | Represents the style of an UIElement. |
| [`ScaleMode`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/ScaleMode.html) | Enum | Represents the style of an UIElement. |
| [`Style`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/Style.html) | Klasse | Represents the style of an UIElement. |
| [`StyleColor`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/StyleColor.html) | Klasse | — |
| [`StyleEnum`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/StyleEnum.html) | Klasse | — |
| [`StyleFloat`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/StyleFloat.html) | Klasse | — |
| [`StyleImage`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/StyleImage.html) | Klasse | — |
| [`StyleKeyword`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/StyleKeyword.html) | Enum | — |
| [`StyleLength`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/StyleLength.html) | Klasse | — |
| [`StyleScale`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/StyleScale.html) | Klasse | — |
| [`StyleTransformOrigin`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/StyleTransformOrigin.html) | Klasse | — |
| [`StyleTranslate`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/StyleTranslate.html) | Klasse | — |
| [`TextAnchor`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/TextAnchor.html) | Enum | — |
| [`Unit`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/Unit.html) | Enum | — |
| [`Visibility`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/Visibility.html) | Enum | — |
| [`WhiteSpace`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/WhiteSpace.html) | Enum | — |
| [`Wrap`](https://javadoc.rising-world.net/latest/net/risingworld/api/ui/style/Wrap.html) | Enum | — |

### `net.risingworld.api.utils`

Utilities: Vektoren, Farben, Utils-Klassen, Key, Layer und mehr. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`AreaSelectionResult`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/AreaSelectionResult.html) | Klasse | Represents the currently selected area when using the selection tool. |
| [`Bounds`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Bounds.html) | Klasse | Describes a bounding volume, represented as an axis-aligned bounding box (AABB), i.e the extends of the object along the x, y and z axis as well as the position of the center of the object. |
| [`ColorRGBA`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/ColorRGBA.html) | Klasse | Represents a color consisting of a red, green and blue component (linear color space) as well as an alpha component (for transparency/opacity). |
| [`Crosshair`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Crosshair.html) | Enum | Crosshairs (visible in the center of the screen). |
| [`GameDate`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/GameDate.html) | Klasse | Represents an ingame date and time of day. |
| [`GameMode`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/GameMode.html) | Enum | All game modes. |
| [`ItemData`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/ItemData.html) | Klasse | Holds information for an item. |
| [`Key`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Key.html) | Enum | Supported keys for player input. |
| [`Layer`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Layer.html) | Klasse | All layers the game currently uses. |
| [`MoonPhase`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/MoonPhase.html) | Enum | All moon phases. |
| [`MouseButton`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/MouseButton.html) | Enum | Mouse buttons. |
| [`OS`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/OS.html) | Enum | Operating system enumeration. |
| [`Platform`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Platform.html) | Enum | Gets the current platform, or more precisely, the type of the version (e.g whether it's a standalone version or a Steam version etc) |
| [`Quaternion`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Quaternion.html) | Klasse | A quaternion which describes a rotation. |
| [`RaycastResult`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/RaycastResult.html) | Klasse | Represents the result of a raycast. |
| [`SpawnPointType`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/SpawnPointType.html) | Enum | Spawn point types. |
| [`Utils`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Utils.html) | Klasse | Utils class which holds several static classes with various static helper functions. |
| [`Utils.ArrayUtils`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Utils.ArrayUtils.html) | Klasse | Contains various array-related helper methods. |
| [`Utils.ByteUtils`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Utils.ByteUtils.html) | Klasse | Contains various byte functions, i.e encryption and compression of byte arrays etc. |
| [`Utils.ChunkUtils`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Utils.ChunkUtils.html) | Klasse | Chunk related functions, including conversion of world positions to chunk/block positions and vice versa. |
| [`Utils.FileUtils`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Utils.FileUtils.html) | Klasse | Contains various file function, including file access, reading or writing to files, or getting the md5 checksum of a file. |
| [`Utils.GeneralUtils`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Utils.GeneralUtils.html) | Klasse | General game related functions. |
| [`Utils.ImageUtils`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Utils.ImageUtils.html) | Klasse | Image utils. |
| [`Utils.MathUtils`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Utils.MathUtils.html) | Klasse | Contains useful math functions. |
| [`Utils.StringUtils`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Utils.StringUtils.html) | Klasse | Various String functions, i.e functions to check if certain strings are numeric, getting checksums of strings, and conversion utils. |
| [`Utils.SystemUtils`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Utils.SystemUtils.html) | Klasse | Various system functions providing access to information about the underlying hardware and operating system. |
| [`Utils.VectorUtils`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Utils.VectorUtils.html) | Klasse | Vector functions. |
| [`Vector2f`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Vector2f.html) | Klasse | A Vector which holds two float values: X and Y It can be used to represent a two dimensional value, like a horizontal position or screen coordinates. |
| [`Vector2i`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Vector2i.html) | Klasse | A Vector which holds two int values: X and Y It can be used to represent a two dimensional value, like a horizontal integer position. |
| [`Vector3d`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Vector3d.html) | Klasse | A Vector which holds three double values: X, Y and Z It can be used to represent a three dimensional value, like a position or a direction. |
| [`Vector3f`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Vector3f.html) | Klasse | A Vector which holds three float values: X, Y and Z It can be used to represent a three dimensional value, like a position or a direction. |
| [`Vector3i`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Vector3i.html) | Klasse | A Vector which holds three int values: X, Y and Z It can be used to represent a three dimensional value, like an integer position (e.g a block position or a chunk offset). |
| [`Vector4f`](https://javadoc.rising-world.net/latest/net/risingworld/api/utils/Vector4f.html) | Klasse | A Vector which holds four float values: X, Y, Z and W It can be used to represent a four dimensional value. |

### `net.risingworld.api.world`

Welt-Zugriff (z. B. EditRestriction). — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/world/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`EditRestriction`](https://javadoc.rising-world.net/latest/net/risingworld/api/world/EditRestriction.html) | Enum | Optional restrictions when performing terrain modifications. |

### `net.risingworld.api.world.batch`

Batch-Operationen auf der Welt (WorldEditBatch u. a.). — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/world/batch/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`ConstructionPlaceBatch`](https://javadoc.rising-world.net/latest/net/risingworld/api/world/batch/ConstructionPlaceBatch.html) | Klasse | A batch to perform multiple construction place actions simultaneously. |
| [`PlantPlaceBatch`](https://javadoc.rising-world.net/latest/net/risingworld/api/world/batch/PlantPlaceBatch.html) | Klasse | A batch to perform multiple vegetation place actions simultaneously. |
| [`WorldEditBatch`](https://javadoc.rising-world.net/latest/net/risingworld/api/world/batch/WorldEditBatch.html) | Klasse | Perform multiple world/terrain edits at once. |

### `net.risingworld.api.world.generator`

Welt-Generator (z. B. PlantInfo). — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/world/generator/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`PlantInfo`](https://javadoc.rising-world.net/latest/net/risingworld/api/world/generator/PlantInfo.html) | Klasse | Holds data about a plant. |

### `net.risingworld.api.worldelements`

Weltobjekte: GameObject, Prefab, Model, Light, Text3D u. a. — [Paket-Übersicht](https://javadoc.rising-world.net/latest/net/risingworld/api/worldelements/package-summary.html).

| Klasse | Typ | Beschreibung |
|---|---|---|
| [`Area3D`](https://javadoc.rising-world.net/latest/net/risingworld/api/worldelements/Area3D.html) | Klasse | A visual representation of an Area. |
| [`GameObject`](https://javadoc.rising-world.net/latest/net/risingworld/api/worldelements/GameObject.html) | Klasse | "Empty" base class for all custom elements. |
| [`GameObject.AttachTarget`](https://javadoc.rising-world.net/latest/net/risingworld/api/worldelements/GameObject.AttachTarget.html) | Enum | Attach target used in conjunction with the attachTo() methods. |
| [`Light`](https://javadoc.rising-world.net/latest/net/risingworld/api/worldelements/Light.html) | Klasse | Represents a light source. |
| [`Light.Type`](https://javadoc.rising-world.net/latest/net/risingworld/api/worldelements/Light.Type.html) | Enum | Represents a custom 3d model or mesh. |
| [`Model`](https://javadoc.rising-world.net/latest/net/risingworld/api/worldelements/Model.html) | Klasse | Represents a custom 3d model or mesh. |
| [`PostProcessingVolume`](https://javadoc.rising-world.net/latest/net/risingworld/api/worldelements/PostProcessingVolume.html) | Klasse | Represents a local (or global) post-processing volume in the scene. |
| [`Prefab`](https://javadoc.rising-world.net/latest/net/risingworld/api/worldelements/Prefab.html) | Klasse | Represents a custom prefab. |
| [`Text3D`](https://javadoc.rising-world.net/latest/net/risingworld/api/worldelements/Text3D.html) | Klasse | Represents a 3d world text |
| [`Text3D.TextWrappingMode`](https://javadoc.rising-world.net/latest/net/risingworld/api/worldelements/Text3D.TextWrappingMode.html) | Enum | — |

## Hinweise

- Die **Klassen-Beschreibungen** stammen unverändert aus dem englischsprachigen
  Original-Javadoc der API (Quelle: `javadoc.rising-world.net` / mitgelieferte
  `javadoc.zip`). Sie sind absichtlich nicht übersetzt, damit sie 1:1 der API
  entsprechen. Paket-Beschreibungen und dieser Index-Text sind deutsch.
- Das mitgelieferte `javadoc.zip` enthält zusätzlich ein `power`-Paket
  (`Cable`, `Cable.Kind`, `Plc`, `PowerNetwork`, `PowerNode`), dass **nicht** in der
  mitgelieferten `PluginAPI.jar`, nicht im Online-Javadoc und nicht im Javadoc-
  Index (`element-list`) gelistet ist — vermutlich experimentell/zukünftig. Es ist
  hier **nicht** enthalten, da es nicht zur (baubaren) API gehört.
- Nested-Klassen/Enums (z. B. `Asset.Source`, `Server.Type`, `Light.Type`) sind als
  eigene Zeilen mit `Outer.Inner`-Name aufgeführt.

## Siehe auch

- Wiki Hauptseite (Rising World): https://wiki.rising-world.net/
- Wiki Plugin-Erstellung: https://wiki.rising-world.net/Plugin-Erstellung
- Wiki Eclipse-Entwicklungsumgebung: https://wiki.rising-world.net/Plugin-Erstellung/Java/Eclipse_Entwicklungsumgebung
- Wiki Gradle: https://wiki.rising-world.net/Plugin-Erstellung/Java/Gradle
- Wiki Arbeiten mit AssetBundle (Java): https://wiki.rising-world.net/Plugin-Erstellung/Java/Arbeiten_mit_AssetBundle
- Wiki AssetBundles erstellen (Unity): https://wiki.rising-world.net/Plugin-Erstellung/Unity/AssetBundles_Erstellung
- Online-Javadoc (Kern-Paket): https://javadoc.rising-world.net/latest/net/risingworld/api/package-summary.html
- Online-Javadoc (gesamt, mit Tree/Deprecated/Index): https://javadoc.rising-world.net/
- Forum: Create a Plugin (4757) — https://forum.rising-world.net/thread/4757-create-a-plugin/
- Forum: API-Changelog 0.9.3 (15504)
- Steam: Rising World (AppID 324080) — https://store.steampowered.com/app/324080/Rising_World/
