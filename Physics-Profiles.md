Projectile and block-material catalogs are supplied by the mod using Axiomata. That mod chooses their directories, IDs, format version and reload validation. Keep its documented namespace and path when overriding a profile: `axiomata:example` does not replace `siegeworks:example`.

Axiomata also loads shared [structure damage](#structure-damage), [armour impact](#armour-impacts) and [impact rules](#impact-rules) profiles itself. These are separate from a consuming mod's projectile catalog.

## Projectile profiles

```json
{
  "mass": 0.5,
  "dragCoefficient": 1.5,
  "diameter": 0.03,
  "hardness": 3,
  "material": {
    "density": 7800,
    "strength": 300000000,
    "drag": 7800,
    "fractureEnergy": 5000000,
    "surfaceEnergy": 20000,
    "fragmentSize": 0.005,
    "ejectionFraction": 0.15
  },
  "fragmentBlock": "minecraft:iron_block",
  "directHit": {
    "armorPiercing": 0.75,
    "damageType": "axiomata:bolt"
  }
}
```

| Field | Meaning |
| --- | --- |
| `mass` | Total mass in kg; positive. Default `1`. |
| `diameter` | Diameter in metres; positive. Defaults to the projectile entity's width. |
| `dragCoefficient` | Dimensionless aerodynamic drag coefficient, non-negative. Default `0.47`. |
| `hardness` | Maximum block projectile resistance it can penetrate, non-negative. Default `6`. |
| `motor.thrust`, `motor.burnTime` | Thrust in newtons and motor burn time in seconds. Both must be positive when a motor is supplied. |
| `material` | Physical impact and fragmentation coefficients; defaults to iron. See below. |
| `fragmentBlock` | Block ID used for the appearance of projectile fragments. Default `minecraft:iron_block`. |
| `casingMass` | Explosive casing mass in kg, between zero and total `mass`. Default `0`. |
| `directHit.damage` | Optional direct-hit HP at the reference speed. Otherwise the launcher supplies it. |
| `directHit.referenceSpeed` | Optional reference speed in m/s; positive. Otherwise the launcher's reference speed is used. |
| `directHit.armorPiercing` | Armour mitigation bypass, 0–1. Default `0`. |
| `directHit.damageType` | Registered damage type ID. Default `minecraft:thrown`. |
| `blast.energy` | Explosive energy in joules; default `0`. |
| `blast.radius`, `blast.damage` | Area HP damage radius in blocks and damage in HP. Both must be positive together, or both zero. |
| `fire.radius`, `fire.chance` | Fire-placement radius in blocks and probability near the centre (0–1). |
| `fire.burnSeconds` | Creature burn duration in seconds, a non-negative integer. |

All numerical values must be finite. Unless stated otherwise, effect values default to zero and cannot be negative. Omit `motor`, `blast` or `fire` to disable that effect.

Direct HP damage scales as `damage × (impact speed / reference speed)²`. It is independent of the energy used for penetration and fragmentation.

### Impact materials

Every supplied `material` or `impactMaterial` object contains all seven coefficients:

| Field | Meaning |
| --- | --- |
| `density` | Density, kg/m³. |
| `strength` | Penetration strength, Pa. |
| `drag` | Inertial penetration resistance, kg/m³; separate from aerodynamic drag. |
| `fractureEnergy` | Fracture energy per solid volume, J/m³. |
| `surfaceEnergy` | Fragmentation surface energy, J/m². |
| `fragmentSize` | Representative fragment size, metres. |
| `ejectionFraction` | Share of available energy used to eject fragments, 0–1. |

All coefficients except `ejectionFraction` must be positive; every value must be finite. The bundled values are gameplay approximations.

## Block materials

Each rule selects either one `block` or one `tag`, never both, and supplies at least one material value.

```json
{
  "block": "minecraft:stone_bricks",
  "strength": 16700000,
  "drag": 625,
  "fractureEnergy": 80000,
  "projectileResistance": 6
}
```

| Field | Meaning |
| --- | --- |
| `strength` | Penetration strength, Pa; positive. |
| `drag` | Inertial penetration resistance, kg/m³; positive. |
| `fractureEnergy` | Energy to fracture a cubic metre of solid material, J/m³; positive. Overrides the consuming mod's default. |
| `projectileResistance` | Resistance compared with projectile `hardness`, non-negative. Defaults to vanilla blast resistance. |
| `priority` | Integer rule priority, default `0`. A consuming mod may require it explicitly for tag rules. |
| `impactMaterial` | Optional complete material object for physical impacts and secondary fragments. |

A tag selector can use `"tag": "#minecraft:stone_bricks"` or the bare tag ID. Exact block rules take precedence over tag rules. Within each group, higher priority wins; equal priorities are ordered by rule ID. Only the first matching rule is used. Omitted fields use the default calculation, rather than another rule's values.

Collision volume and porosity still affect the calculation. Material profiles do not bypass block protection.

## Structure damage

Path: `data/<namespace>/definitions/structure_damage/<entity_id>.json`. The profile ID normally matches the receiving entity type; a variant can choose another ID through `StructureDamageTarget`.

```json
{
  "multipliers": {
    "bolt": 0.3,
    "solid_projectile": 0.5,
    "light_projectile": 0.1,
    "fragment": 0.03
  }
}
```

Accepted categories are `bolt`, `solid_projectile`, `light_projectile`, `fragment`, `explosion`, `melee`, `impact`, `fire` and `other`. Values must be finite and non-negative; omitted categories use `1`. There is no `formatVersion` field.

Only the most specific category applies, once per hit. Classification uses Axiomata damage-type tags alongside vanilla explosion, fire and projectile tags. A solid projectile is not multiplied again as a generic projectile.

The receiving entity must call `StructureDamage.amount(target, source, incoming)` in its damage handler, after permission checks and before subtracting HP. Loading a profile alone does not change an arbitrary entity's damage handling. These coefficients do not change physical penetration resistance.

## Armour impacts

Path: `data/<namespace>/definitions/armor_impacts/<item_id>.json`. The profile ID matches the armour item, for example `minecraft:iron_chestplate`.

```json
{
  "material": {
    "density": 7800,
    "strength": 300000000,
    "drag": 7800,
    "fractureEnergy": 5000000,
    "surfaceEnergy": 20000,
    "fragmentSize": 0.025,
    "ejectionFraction": 0.15
  },
  "areaM2": 0.25,
  "thicknessM": 0.002
}
```

`areaM2` is the effective panel area in m² and `thicknessM` its thickness along the surface normal in metres. Both must be positive and finite. Together with the material they describe physical resistance for projectile and fragment impacts. Axiomata includes profiles for vanilla armour. There is no `formatVersion` field.

## Impact rules

Override `data/axiomata/definitions/impact_rules/default.json` to change shared secondary-damage and fallback body approximations:

```json
{
  "secondaryReferenceEnergyJ": 400,
  "secondaryReferenceDamageHp": 20,
  "secondaryDamageExponent": 0.5,
  "bodyReferenceMassKg": 70,
  "bodyReferenceBoxVolumeM3": 0.648,
  "fallbackArmorThicknessPerPointM": 0.0003,
  "bodyMaterial": {
    "density": 1000,
    "strength": 300000,
    "drag": 1000,
    "fractureEnergy": 300000,
    "surfaceEnergy": 10000,
    "fragmentSize": 0.05,
    "ejectionFraction": 0
  }
}
```

Secondary damage uses the reference HP multiplied by `(energy / reference energy)^exponent`. Body mass is estimated from the entity's box volume relative to the reference volume and mass. Armour without an authored profile uses the thickness-per-armour-point approximation. These are fallback gameplay models. All six scalar settings must be positive and finite. `bodyMaterial` may be omitted to use the bundled flesh material. There is no `formatVersion` field.

## Updating custom profiles

The former projectile `entity` and `shock` objects have been removed. `directHit.damage` is absolute HP at a reference speed, not the old `entity.damage` multiplier. Move structure HP coefficients to receiving-side `structure_damage` profiles. Configure material properties for impact fragments rather than copying the old shock radius into an explosion.

Check the consuming mod's required format version as well. For Siegeworks paths and format 3 examples, see [Data Pack Reference](https://github.com/mess1re/siegeworks/wiki/Data-Pack-Reference).
