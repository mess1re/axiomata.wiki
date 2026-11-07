<p align="center">
  <img src="https://raw.githubusercontent.com/mess1re/axiomata/main/src/main/resources/axiomata.png" alt="Axiomata" width="192">
</p>

# Axiomata

Axiomata provides blueprint drawing, staged construction, model-based collision, ballistics and loading sequences for other mods.

The geometry supports interaction, moving surfaces, climbing and pathfinding. Content, models and gameplay rules remain in the mods that use the library.

See [Ballistics](Ballistics) for flight and impact mechanics, and [Physics Profiles](Physics-Profiles) for projectile and material settings.

## Requirements

| Minecraft | Loaders | Java |
| --- | --- | --- |
| 1.20.1 | Forge, Fabric | 17 |
| 1.21.1 | NeoForge, Fabric | 21 |

All builds require Architectury API. Fabric also requires Fabric API and Forge Config API Port. GeckoLib is optional for Axiomata itself; a mod using the GeckoLib construction renderer supplies it as a dependency.

Blueprints can assemble inventory items or start staged construction in the world. See [Blueprint Construction](Blueprint-Construction) for the player workflow and [Developer Integration](Developer-Integration) for adding content.
