## File location and ID

Place one definition in:

```text
data/<namespace>/blueprints/<path>.json
```

Its ID is `<namespace>:<path>`. Subdirectories are preserved. `index.json` is ignored.

The format does not depend on the game version or the mod loader: the same file works on every Axiomata build.

## Complete example

```json
{
  "formatVersion": 3,
  "result": { "item": "example:machine_spawner", "entity": "example:machine" },
  "stages": [
    { "section": "frame", "hits": 8,
      "materials": { "#minecraft:planks": 4, "minecraft:oak_log": 2 } },
    { "section": "mechanism", "hits": 4,
      "materials": { "minecraft:iron_ingot": 2 } }
  ]
}
```

Each stage lists its own materials. The blueprint's total cost is the sum of its stages.

## Fields

| Field | Required | Meaning |
| --- | --- | --- |
| `formatVersion` | no | `3`. Recommended so that a later format can recognise the file. |
| `result` | yes | What the blueprint makes. See below. |
| `stages` | yes | Construction stages in building order; at least one. |
| `minStages` | no | Stages that must stand before the builder may end the build early. Omit it when every stage must be built. |
| `starter` | no | An item that starts this build in place of a drawn blueprint. |
| `outline` | no | Outline ID used at the drawing table. Defaults to the blueprint's own ID. |

Field names are case-sensitive. An unknown field is an error, so a misspelt name is reported instead of being ignored.

## `result`

| Field | Required | Meaning |
| --- | --- | --- |
| `item` | yes | Registered result item ID |
| `count` | no | Result stack size; defaults to `1` |
| `data` | no | Integer custom-data entries written to the result, e.g. `{ "Sections": 4 }` |
| `entity` | no | Entity placed in the world and built stage by stage |
| `placement` | no | `"ground"` or `"water"`; defaults to `"ground"` when `entity` is set |

Without `entity` or `placement`, the blueprint directly crafts the result from the total materials.

Water placement requires `entity`. Ground placement with `"placement": "ground"` and no `entity` infers the entity from the result item, but naming it is safer and required when the names do not match.

The current staged-construction runtime deploys entities. A deployed entity should implement `UnderConstruction`; otherwise it is placed already finished.

## `stages`

| Field | Required | Meaning |
| --- | --- | --- |
| `section` | yes | Model section raised by this stage. The mod that adds the entity names its sections. |
| `materials` | no | `{ "<item or #tag>": count }`. Omit it for a stage that costs only work. |
| `hits` | no | Base hammer work. Omit it to derive work from the material count and the server config. |
| `adds` | no | Integers added to `result.data` once this stage stands. |

A material key is an item ID, or a tag ID with `#` in front. A tag accepts any item in it; screens show it as "any of" the tag. Counts must be at least `1`. A stage paid with a tag and refunded, by dismantling or by ending the build during that stage, gives back the first item of the tag.

Within one stage each item pays for one material only. Materials named by an item are paid first, so `{ "minecraft:oak_log": 6, "#minecraft:logs": 4 }` needs ten logs, six of them oak.

Drawing quality scales the materials and hits of every stage. Values in the file are for a plain build. See [Field Construction](Field-Construction) for the work formula.

## Ending a build early

`minStages` together with `adds` describes a build that can stop partway, such as a ladder with fewer sections:

```json
{
  "formatVersion": 3,
  "result": { "item": "example:ladder", "entity": "example:ladder", "data": { "Sections": 2 } },
  "minStages": 1,
  "starter": { "item": "example:ladder" },
  "stages": [
    { "section": "base", "hits": 8, "materials": { "minecraft:oak_log": 6 } },
    { "section": "section_1", "hits": 12, "materials": { "minecraft:oak_log": 4 }, "adds": { "Sections": 1 } },
    { "section": "section_2", "hits": 12, "materials": { "minecraft:oak_log": 4 }, "adds": { "Sections": 1 } }
  ]
}
```

Once `minStages` stand, sneak-attack with the hammer to finish the build where it is. The entity receives the sum of `adds` from the stages that were built, through `UnderConstruction.applyBuiltData`: a ladder ended after `section_1` gets `Sections: 1`. `result.data` describes the fully built result.

## `starter`

| Field | Required | Meaning |
| --- | --- | --- |
| `item` | yes | Item that opens this build when held in the off hand with a hammer |
| `builtStages` | no | Leading stages the starter item already is; defaults to `1` |

A starter build has no drawing quality: it costs exactly what the file says. If the starter item carries data that already includes later stages' `adds`, those stages count as built too, so a finished result picked up again continues where it stopped.

## Overriding a blueprint

A data pack file at the same path replaces the original completely; fields are not merged. Copy the original from the mod jar and edit the copy. Keep the `section` names: they belong to the entity's model.

A data pack always ranks above the blueprints inside mod jars, on every loader, even where the loader puts mod data above world data packs.

For example, a frame that accepts any planks and takes longer:

```json
{ "section": "frame", "hits": 20, "materials": { "#minecraft:planks": 12 } }
```

A different file name adds a new blueprint instead of replacing one. A new blueprint is obtained in one of two ways:

- drawn at the drawing table, which needs an outline. `outline` can borrow an existing one, e.g. `"outline": "example:machine"`; a drawing of your own is described in [Drawing Outlines](Drawing-Outlines);
- started from an item set as its `starter`. Any item can be one, and no drawing is involved.

If several blueprints name the same starter item, the item starts the first of them by ID.

## Errors

A file with mistakes is skipped and every mistake is logged with the pack and the field:

```text
Skipping blueprint example:machine from pack 'file/my_pack': stages[0].materials.minecraft:oak_lgo: there is no item 'minecraft:oak_lgo' (a tag needs # in front)
```

The blueprint then comes from the next pack below that has a valid file. If none has, the blueprint loaded before the reload is kept.

## Old format

Files using lettered ingredients under `key` and stages under `construction` still load. The log notes that they use the old format.

| Old | Current |
| --- | --- |
| `key` entries spent by letter in each stage | Item IDs in each stage's `materials` |
| `construction` | `stages` |
| `result.custom_data` | `result.data` |
| `result.deployment.preview_entity` | `result.entity` |
| `result.deployment.mode` | `result.placement` |
| `min_stages` | `minStages` |
| `starter.built_stages` | `starter.builtStages` |
| one-element array root | object root |

## Reloading

Definitions are server data. Run `/reload` after changing a data pack. The loaded catalog is synchronized to clients.
