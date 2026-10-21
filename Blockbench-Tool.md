`tools/blockbench/axiomata_sections.js` assigns model cubes to construction sections.

## Install

1. Open **File → Plugins** in Blockbench.
2. Choose **Load Plugin from File**.
3. Select `axiomata_sections.js` from the Axiomata repository.

## Assign sections

Open the **Build Sections** panel in Edit mode. Create the sections used by the blueprint, select cubes in the outliner and assign them with the `+` button. `Alt+1` through `Alt+8` assign the current selection to the corresponding section.

The plugin stores `axiomata_sections` on the model and `axiomata_section` on assigned cubes. Marker colors are only a visual aid and can be disabled.

With no cubes selected, the selected group is assigned instead: a bone without cubes, such as a rope anchor, then stands once its section is built.

**File → Export → Construction Markup** writes the construction markup file described in [Developer Integration](Developer-Integration#construction-markup). Export it again whenever the model or its sections change, as with the geo file.
