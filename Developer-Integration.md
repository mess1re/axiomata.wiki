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

`minecraftVersion` and `loader` select the matching build. Set `axiomataVersion` to a release tag or commit hash. ForgeGradle projects should pass the coordinate through `fg.deobf(...)`.

Declare both `axiomata` and Architectury API in the loader metadata.

On Fabric also declare Fabric API and Forge Config API Port. Match the Minecraft version and loader of your development and released Axiomata dependency.

## Updating from beta.10

These changes apply to the [beta.11 development build](https://github.com/mess1re/axiomata/tree/491a21daa1b40d3910a45346b975e02290d279c5). For that revision, use `491a21daa1b40d3910a45346b975e02290d279c5` as the JitPack version. Keep the mod version in loader metadata separate from the Git revision.

- Remove your `ParticleSet`, provider registration and `ImpactResolver.Environment.particles()`. Axiomata registers the [particle types and sprites](#shot-and-impact-effects) on all loaders.
- Replace `MuzzleProfile` with a visual scale and a viewing range in blocks. The client chooses the particle count.
- Move the manual loading sequence out of `LoadingController.Host` and into the weapon or machine. At the end of a stage, call `requirement.tryConsume(player, hand)` once. It checks the held item, applies the cost or tool wear and returns whether the stage can advance. Creative players still need the right item. For inventory-based crews, use `AutomatedLoadingSession`.
- If you provide a profile loader, use `MaterialProfileLoader` to support [named materials](Physics-Profiles#impact-materials). The raw codec expects expanded objects.

## Ballistics integration

A `BallisticProjectile` subclass supplies `profileCatalog()` and `impacts()`. Share one `ImpactResolver` across shots with the same block materials, fracture settings, protection and debris rules.

`BallisticProjectile` uses a `ProjectilePhysicsProfile` selected by `setPhysicsProfile(id)`. At launch, set direct-hit HP with `setBaseDamage(damage)` and the reference speed in m/s with `setReferenceSpeed(speed)`. Projectile `directHit` settings can override the launch defaults. The damage scales with the squared impact-to-reference speed ratio; physical penetration and fragmentation use their own energy budgets.

For a structure to use physical material and mass instead of the creature fallback, implement `StructuralImpactTarget`: supply `impactMaterial(worldContact)` and `impactSolidVolumeM3()`. Its default mass is volume times density; override `impactMassKg(worldContact)` if the object needs another mass estimate.

Apply `StructureDamage.amount(this, source, incoming)` exactly once in the receiving entity's damage handler, after access checks and before applying HP damage. The catalog normally selects the profile by entity type. Implement `StructureDamageTarget.structureDamageProfileId()` when variants need different receiving-side coefficients. Avoid multiplying the same category again in projectile code.

Projectile and block-material catalogs remain the consuming mod's responsibility. Axiomata loads the shared materials, entity assignments, structure damage, armour and impact rules. See [Physics Profiles](Physics-Profiles) for paths, coefficients and migration from the removed `entity` and `shock` fields.

### Deflection and part hits

Deflection is opt-in. Override `canDeflect()` and `deflection(material, normal)` for entity hits. Return `Vec3.ZERO` to resolve a normal hit. For block hits, call `redirectAt(hit, outgoing)` and skip the ordinary impact only when it returns `true`. Axiomata handles the remaining movement in the tick.

`ProjectilePhysics.ricochet(movement, normal, grazing, slide, rebound)` takes movement in blocks per tick and an outward unit normal. `grazing` limits the inward fraction of the incoming speed. `slide` and `rebound` scale the tangential and reflected normal components respectively.

When an `EntityHitResult` is a `ProjectileSweep.PartHit`, read `part.face.group()`, `part.face.normal()` and `part.material` from that hit. Repeating the raycast without the projectile's padding can miss a part that the projectile touched. Handle ordinary entity hits too.

### Block protection

Register a rule once during common initialization. This example prevents impacts from breaking chests.

```java
import me.mss1r.axiomata.ballistics.api.BlockDamagePolicy;
import net.minecraft.world.level.block.Blocks;

// In your initializer
BlockDamagePolicy.register(hit -> hit.state().is(Blocks.CHEST)
        ? BlockDamagePolicy.Decision.DENY
        : BlockDamagePolicy.Decision.DEFAULT);
```

`DEFAULT` keeps the configured policy. `DENY` wins over every `ALLOW`. An explicit `ALLOW` skips the hand-break check, but cannot override `NEVER` or a placement veto. One hit can query the same block more than once. Keep the rule free of side effects.

For claim checks, use `hit.level()`, `hit.pos()` and `hit.player()`. The player may be absent or represented by an offline profile. A direct strike can have a `machine()` without a projectile.

### Impact reactions

Use `ImpactReactions.register(id, handler)` for animation or custom movement after a direct hit, fragment, surface impact or blast. The server supplies `impact.velocityChangeMps()` in metres per second. Do not apply damage again.

| Return value | What happens next |
| --- | --- |
| `PASS` | Try the next handler. |
| `POSE` | Stop dispatch and apply the normal impulse. Use this for an animation. |
| `MOTION` | Stop dispatch and let your handler take over motion. |

The first result other than `PASS` wins. Axiomata skips handlers for `StructuralImpactTarget` and impulses below [the reaction threshold](Physics-Profiles#knockback-in-beta11).

### Shot and impact effects

Call the static methods on `me.mss1r.axiomata.ballistics.particle.ParticleEffects` from the server. For example, a shot at the default visual scale with a 160-block viewing range uses this call.

```java
ParticleEffects.muzzleBlast(level, muzzle, direction, 1.0, 160.0);
```

Use `rocketLaunch(level, origin, direction)` for each rocket in a volley. For `impactDust(level, point, axis, state, size, bounce)`, save the struck block state before the hit destroys it. Use the face normal for a direct impact and the outgoing direction for a ricochet. Air, liquids and non-positive sizes produce no dust.

For dynamic lights, subscribe to `FlashEvents.SHOT` and `FlashEvents.BURST` on the client. A shot fires its callback before nearby clouds merge. Each rocket explosion or incendiary burst emits one flash at its centre, regardless of how many smoke sprites it draws.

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

Axiomata saves progress with the entity and syncs it to tracking players. Clients can read `isFullyBuilt()` and `constructionStatus()`.

During construction the entity stays in place and only accepts hammer interactions. Players can climb and collide with finished sections of a `CollidableStructure`. Hammer hits must land on the current section.

Players cannot mount an unfinished entity. Starting dismantling dismounts any riders. If the entity is killed mid-build, it drops a quarter of the materials spent on finished stages and half of those spent on the current stage.

Check `isFullyBuilt()` before enabling actions specific to your entity, such as firing.

| Hook | Purpose |
| --- | --- |
| `orientForPlacement(yaw)` | Apply the same authored orientation to preview and result |
| `onDeployed(yaw)` | Initialize the placed result |
| `onBuildProgressChanged()` | React to a stage built or taken down on the server |
| `mayWork(player)` | Who may build or take apart the result, e.g. only its owner's side |
| `acceptsBlowOnStage(player, section)` | Which blows count; by default the aim must land on the section in the markup |
| `acceptsSupport(pos, state)` | Which sturdy blocks may carry the result while it is built on the ground |
| `constructionModel()` | Markup ID when it differs from the entity type ID |

`ConstructionGeometry.isBoneBuilt(this, bone)` tells whether a bone stands, e.g. to draw a rope only once both its ends are built.

A build can be placed on the solid surface of another finished machine or structure using Axiomata collision geometry; the support then carries it, through construction and reloads. A result that stands on something other than its solid geometry, e.g. the wheel box of a machine whose mechanism is raised, returns that footing from `CollidableStructure.supportContactGroups()`: it is used to place and carry the result, never as an obstacle.

### Rendering

A GeckoLib entity renderer extends `ConstructionGeoRenderer` instead of `GeoEntityRenderer`. While the result is unfinished it draws the built cubes, the section being worked on pulsing, and the sections still to come as a pale plan with a sign over the build. The plan and the sign are shown only to a player holding a construction hammer nearby; others see what stands. Override `stageSignHeight` when the model stands above its hitbox. Axiomata compiles against GeckoLib but does not ship or require it.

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

The [Blockbench Tool](Blockbench-Tool) assigns the sections in the model and exports this file with **File → Export → Construction Markup**, next to the geo file.

A bone without cubes, such as a rope anchor, can be assigned to a section in the plugin; the markup then lists it with no cubes.

## Public blueprint API

| API | Use |
| --- | --- |
| `BlueprintDefinitions` | Read the synchronized definition catalog; `canonicalId` gives the current id for one saved before a blueprint was renamed |
| `BlueprintStacks` | Identify or create blueprint/result stacks |
| `BlueprintPermissions` | Run recipe-use permission checks |
| `ConstructionDeployer` | Place a blueprint result programmatically, on a block or on another structure's solid geometry |
| `ConstructionTarget` | Find what a player aims a placement at: the nearest block or the surface of a finished structure. Pick it again on the server |
| `ConstructionWork` | Apply or undo one unit of work from any `Container` |
| `BuildProgress` | A result's stage, hits and `workDone()`, the share of the hammer work done |
| `MaterialAllocation` | Check and take several materials from one inventory, as stages pay for themselves |
| `BlueprintConstructionVisuals` | Read construction markup and translated stage names |

`axiomata:construction_hammers` controls which main-hand items open a blueprint and strike a build. Any item in the tag builds; nothing else needs to be implemented for it.

## Events

Events use Architectury's loader-neutral event API.

| Event | Timing | Can deny |
| --- | --- | --- |
| `BlueprintEvents.CREATION_CHECK` | Before a traced blueprint is taken | yes, `deny()` |
| `BlueprintEvents.CREATED` | After a traced blueprint is taken | no |
| `BlueprintEvents.RECIPE_CHECK` | Before a blueprint is used | yes, `deny()` |
| `BlueprintEvents.USED` | After direct crafting or successful placement | no |
| `BlueprintEvents.BUILT` | After the blow that finishes a build | no |
| `BlueprintEvents.WORK` | Before each hammer blow's work is applied | no; `multiplyWork(...)` changes it |
| `BlueprintEvents.STAGE_BUILT` | After the blow that finishes a stage | no |
| `BlueprintEvents.PLACEMENT_CHECK` | Before a build is placed in the world, at its final pose | yes, `deny()` |

```java
BlueprintEvents.RECIPE_CHECK.register(event -> {
    if (event.recipeId.startsWith("example:restricted/")) {
        event.deny();
    }
});
```

`USED` reports successful blueprint use, not completion of later construction stages. `BUILT` reports that completion: the finished result, its blueprint id and the worker who struck the last blow, which is null when the caller of `ConstructionWork.strike` does not name one.

`WORK` quotes the work of one blow on the server, one unit by default. `multiplyWork` makes building faster or slower, for a skilled worker or a bad tool, without changing what a stage costs; the multiplier must be finite and positive. Fractional progress is saved, and work stops at the stage boundary, so surplus never builds the next stage before its materials are paid.

`STAGE_BUILT` names the result, its blueprint, the worker, the zero-based stage and `finished` for the last one. The furthest stage ever built is saved, even after the build is taken apart, so `firstCompletion` is false when a dismantled stage is rebuilt. An integration that rewards progress should check it, or players could farm the reward by taking a stage apart and building it again.

`PLACEMENT_CHECK` sees the result at its final pose, after support offsets, before the entity is added and before the blueprint is used up, so a denial costs nothing. `ConstructionDeployer.deploy` has an overload taking the worker who places the build; player placement always passes the player.

`BlueprintUsedEvent.placed()` returns the entity placed by field construction. It is `null` for a result given to the player's inventory. Use it when an integration needs the new construction site, for example to assign its owner.
