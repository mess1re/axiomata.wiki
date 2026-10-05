`tools/blockbench/axiomata_sections.js` assigns model cubes to construction sections.

> The developer API is being reworked. The Blockbench plugin will export the section file itself, and Axiomata will provide a ready construction component and renderers for GeckoLib and Java entity models. The path below works today, but needs your own exporter and renderer.


## Install

1. Open **File → Plugins** in Blockbench.
2. Choose **Load Plugin from File**.
3. Select `axiomata_sections.js` from the Axiomata repository.

## Assign sections

Open the **Build Sections** panel in Edit mode. Create the sections used by the blueprint, select cubes in the outliner and assign them with the `+` button. `Alt+1` through `Alt+8` assign the current selection to the corresponding section.

The plugin stores `axiomata_sections` on the model and `axiomata_section` on assigned cubes. Marker colors are only a visual aid and can be disabled.

The plugin does not export runtime JSON. An integrating mod's exporter must read those properties and produce the server bounds and client section resources described in [Developer Integration](Developer-Integration#construction-section-resources).
