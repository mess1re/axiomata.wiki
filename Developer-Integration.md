## Dependency

```kotlin
repositories {
    maven("https://jitpack.io")
    maven("https://maven.architectury.dev/")
}

dependencies {
    implementation("com.github.mess1re.axiomata:${minecraftVersion}-${loader}:${axiomataVersion}")
}
```

`minecraftVersion` and `loader` select the matching build; `axiomataVersion` is the release tag. ForgeGradle projects should pass the coordinate through `fg.deobf(...)`.

Declare both `axiomata` and Architectury API in the loader metadata.

## Add a drawable blueprint

A complete drawable blueprint needs:

```text
data/<namespace>/blueprints/<id>.json
data/<namespace>/blueprint_outlines/<id>.json
assets/<namespace>/textures/blueprint/<id>.png
```

See [Blueprint Data](Blueprint-Data) and [Drawing Outlines](Drawing-Outlines). Registration code and a blueprint index are not required.

## Implement staged construction

The deployed entity implements `UnderConstruction` and owns one persistent `BuildProgress`.

```java
private final BuildProgress buildProgress = BuildProgress.finished();

@Override
public BuildProgress buildProgress() {
    return buildProgress;
}
```

Save and load `BuildProgress` with the entity NBT. Axiomata sends the progress to every player who sees the entity, so `isFullyBuilt()` and `constructionStatus()` answer on the client as well; the entity needs no synchronized fields of its own. Override these hooks only where needed:

| Hook | Purpose |
| --- | --- |
| `orientForPlacement(yaw)` | Apply the same authored orientation to preview and result |
| `onDeployed(yaw)` | Initialize the placed result |
| `onBuildProgressChanged()` | React to a stage built or taken down on the server |
| `acceptsBlowOnStage(player, section)` | Which blows count; by default the aim must land on the section in the markup |
| `acceptsSupport(pos, state)` | Which sturdy blocks may carry the result while it is built on the ground |
| `constructionModel()` | Markup ID when it differs from the entity type ID |

While `isFullyBuilt()` is false, the entity blocks its finished gameplay, such as riding, firing and animation. What already stands takes part in the world through `ConstructionGeometry`:

```java
@Override
public List<CollisionGroup> solidCollisionGroups() {
    return isFullyBuilt() ? CollidableStructure.super.solidCollisionGroups() : ConstructionGeometry.builtGroups(this);
}

@Override
public List<ClimbableGroup> climbableGroups() {
    return ConstructionGeometry.builtClimbables(this, CollidableStructure.super.climbableGroups());
}
```

Builders then walk on the built sections and climb the built ladders while the rest rises. `ConstructionGeometry.isBoneBuilt(this, bone)` tells whether a bone stands, e.g. to draw a rope only once both its ends are built.

### Rendering

A GeckoLib entity renderer extends `ConstructionGeoRenderer` instead of `GeoEntityRenderer`. While the result is unfinished it draws the built cubes, the section being worked on pulsing, and the sections still to come as a pale plan with a sign over the build. The plan and the sign are shown only to a player holding a construction hammer nearby; others see what stands. Axiomata compiles against GeckoLib but does not ship or require it.

## Construction markup

Each model has one markup file, loaded with the data packs and sent to clients by the server:

```text
data/<namespace>/construction/<model>.json
```

```json
{
  "boneCubes": { "frame": 4, "wheels": 8 },
  "sections": [
    {
      "name": "frame",
      "bones": { "frame": [0, 1, 2, 3] },
      "box": [-16, 0, -16, 16, 24, 16],
      "parts": [
        { "center": [0, 0.75, 0], "halfExtent": [1, 0.75, 1], "rotation": [1, 0, 0, 0, 1, 0, 0, 0, 1] }
      ]
    }
  ]
}
```

- `boneCubes`: cube count of every bone with cubes. If the loaded model differs, the client draws it finished instead of highlighting the wrong cubes.
- `bones`: which cubes of which bones belong to the section, by their index in the bone. The client draws the section from these.
- `parts`: the same cubes as placed in the model, in entity-local blocks (centre, half size, 3×3 rotation by rows). A hammer blow counts only when it lands on one of them.
- `box`: the section's envelope in model pixels, used for hits when `parts` is missing.

Section names must match the blueprint stages. Read the markup through `BlueprintConstructionVisuals.sections` and `bounds`.

The [Blockbench Tool](Blockbench-Tool) stores the section assignments in the model, and `tools/construction_markup.py` writes this file from it:

```text
python tools/construction_markup.py cart.bbmodel src/main/resources/data/example/construction/cart.json --model example:geo/cart.geo.json
```

A bone without cubes, such as a rope anchor, can be assigned to a section in the plugin; the markup then lists it with no cubes.

## Public blueprint API

| API | Use |
| --- | --- |
| `BlueprintDefinitions` | Read the synchronized definition catalog |
| `BlueprintStacks` | Identify or create blueprint/result stacks |
| `BlueprintPermissions` | Run recipe-use permission checks |
| `ConstructionDeployer` | Place a blueprint result programmatically |
| `ConstructionWork` | Apply or undo one unit of work from any `Container` |
| `BlueprintConstructionVisuals` | Read construction markup and translated stage names |

`axiomata:construction_hammers` controls which main-hand items can open a blueprint. Field-construction interaction currently uses Axiomata's construction hammer item; adding an unrelated item to the tag alone does not implement hammer strikes.

## Events

Events use Architectury's loader-neutral event API.

| Event | Timing | Can deny |
| --- | --- | --- |
| `BlueprintEvents.CREATION_CHECK` | Before a traced blueprint is taken | yes, `deny()` |
| `BlueprintEvents.CREATED` | After a traced blueprint is taken | no |
| `BlueprintEvents.RECIPE_CHECK` | Before a blueprint is used | yes, `deny()` |
| `BlueprintEvents.USED` | After direct crafting or successful placement | no |

```java
BlueprintEvents.RECIPE_CHECK.register(event -> {
    if (event.recipeId.startsWith("example:restricted/")) {
        event.deny();
    }
});
```

`USED` reports successful blueprint use, not completion of later construction stages.

`BlueprintUsedEvent.placed()` returns the entity placed by field construction. It is `null` for a result given to the player's inventory. Use it when an integration needs the new construction site, for example to assign its owner.
