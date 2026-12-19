Axiomata supplies flight, penetration and block-impact calculations for mods that use its ballistics API. The consuming mod supplies the weapons, ammunition, launch speeds, damage settings and terrain permissions.

## Flight

One block is treated as one metre. Launch speeds are in m/s; entity movement uses blocks per tick, at 20 ticks per second.

Gravity is 9.81 m/s². Air resistance depends on mass, diameter and drag coefficient, and increases with speed. A rocket motor adds thrust for its configured burn time; after that, the projectile continues under drag and gravity.

## Penetration and impacts

Penetration depends on projectile mass, diameter and impact speed, the material's strength and resistance, and the thickness of its collision shape. The projectile loses speed while passing through material. Its `hardness` also limits which blocks it can penetrate.

Blocks that stop a projectile can still take damage. Energy lost at the impact produces a crater and cracks around it. A hard projectile and a brittle stone payload do not leave the same crater, even at the same kinetic energy. An explosive payload adds chemical energy separately; a solid projectile does not need an explosive charge to break blocks.

Unbreakable blocks remain protected. The consuming mod can also protect blocks through its own tags, permissions and claim checks.

## Contact impacts

A blunt strike uses a contact footprint and kinetic energy, calculated as `0.5 × mass × speed²`. That energy is shared between the blocks touched by the footprint and connected surface blocks within the configured spread. Nearby blocks receive less than those struck directly.

The spread does not jump across air gaps or apply the same damage to every block in a square. Increasing it distributes the available energy over a wider area; it does not add energy. This is a contact-damage model, not a simulation of structural stress throughout a wall.

## Direct damage and protection

The launcher supplies direct-hit HP and a reference speed. A projectile profile can override these with `directHit.damage` and `directHit.referenceSpeed`. Direct damage scales with the square of the impact-to-reference speed ratio. Penetration and block destruction use physical energy separately, so changing direct HP damage does not make a wall easier to penetrate.

Living targets use body and armour impact approximations. Authored armour profiles describe effective material, area and thickness; otherwise fallback settings are used. Structures implementing `StructuralImpactTarget` supply their physical material, volume and mass instead of being treated as creatures.

A receiving structure can separately scale HP loss by damage category through `StructureDamage`. A bolt, fragment and explosion can therefore have different effects on the same machine without changing its penetration material.

## Shields and ricochets

In beta.11, Minecraft or the loader must first accept the shield block. Axiomata then calculates how much energy the shield absorbs. A shot that passes through meets the armour and body at its remaining speed. A stopped shot can embed or deflect, depending on the projectile and the surface.

`directHit.disablesShield` ends blocking after contact. It does not force the projectile through the shield. For example, a bolt can stop in the shield and still put it on cooldown.

A projectile must opt into deflection. After a bounce it can hit another surface in the same tick using the time left in its flight. See [entity materials](Physics-Profiles#entity-materials) to give a machine's wooden and metal parts different responses.

## Secondary fragments

Impacts can release fragments from the projectile and struck material. Explosive projectiles can also fragment a configured portion of their casing. Fragment mass and kinetic energy come from a bounded budget; the same energy is not spent again for every fragment.

Fragments travel through the world and check cover and targets along their paths. Their damage depends on the remaining energy and target resistance. The chips drawn by the client are visual effects. Only the server simulates damaging fragments.

## Cracks and debris

Block damage accumulates at each position. In beta.11, [structural cracks](Commands-and-Configuration#structural-cracks) can be hidden independently of the mining animation. It is saved with the world and does not heal over time. Removing the block or changing its state clears its damage.

Destroyed blocks may produce flying debris. Limiting debris does not change block destruction or projectile damage.

## Profiles

[Physics Profiles](Physics-Profiles) describes projectile and material fields and their units. Projectile and block-material profile locations and IDs belong to the consuming mod; installing Axiomata does not move them into the `axiomata` namespace. Shared armour, structure damage and impact rules have their own catalogs documented on that page.

For Siegeworks ammunition, terrain settings and datapack paths, see its [Ballistics](https://github.com/mess1re/siegeworks/wiki/Ballistics) and [Data Pack Reference](https://github.com/mess1re/siegeworks/wiki/Data-Pack-Reference).
