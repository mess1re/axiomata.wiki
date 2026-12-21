## Draw a blueprint

When placing the table, leave one free block to your left for its other half.

In the standard menu, choose a plan on the left. The right panel lists what you will need to build it. To draw it, you only need one paper and one [ink block](Items-and-Recipes#ink).

1. Right-click the paper and ink slots to fill them from your inventory. Left-click a filled slot to take its item back.
2. Hold the left mouse button and follow the outline in the middle. Release it between strokes.
3. Click the result slot to collect the blueprint. Take the empty inkwell from the ink slot.

<details>
<summary>Drawing table layout</summary>

![Drawing table layout with numbered slots and progress bars](images/drawing-table.png?v=b0792bdd0f6a)

| Marker | Area |
| ---: | --- |
| **1** | Available blueprints |
| **2** | Drawing sheet |
| **3** | Materials required by the selected blueprint |
| **4** | Paper slot |
| **5** | Ink slot |
| **6** | Finished blueprint |
| **7** | Outline coverage |
| **8** | Mistake budget used |

</details>

## Drawing with Diegesis

In beta.11, installing Diegesis lets you work directly on the table.

1. Click the book on the left. Scroll to turn pages, then click the plan you want.
2. Right-click the scroll spot on the right to put down a sheet of paper. Drag the scroll to the middle with the left mouse button and release it to unroll the sheet.
3. Click the inkwell spot to place ink, then click the inkwell to take the quill.
4. Hold the left mouse button to trace. Scroll over the sheet or press **Z** to zoom. When the tip runs dry, click the inkwell to dip it again.
5. Click the finished plan to collect it. Right-click while holding the quill to put it back.

![Tracing a Siegeworks blueprint with the table zoomed in](images/diegesis-drawing.png)

If you spoil the sheet, put the quill back and right-click the scroll spot to start again. You can reuse the ink.

## Finishing a drawing

The sheet is accepted at 99.75% coverage. Small gaps left between strokes fill in when the pen is lifted, and from 90% coverage the parts still to ink pulse on the sheet. Drawing away from the guide uses the mistake budget; exceeding it destroys the paper. A completed blueprint records its author and drawing quality.

Closing the table leaves its paper, ink and drawing in place. Reopen the same table to continue. Ruining or removing the paper clears the drawing; a new sheet starts blank.

## Drawing quality

Quality changes field-construction material and work costs.

| Quality | Mistake budget used | Materials | Hammer work |
| --- | ---: | ---: | ---: |
| Clean | up to 10% | 100% | 85% |
| Plain | up to 40% | 115% | 100% |
| Hasty | up to 70% | 135% | 145% |
| Sloppy | over 70% | 160% | 180% |

Rounding is applied per material total across all stages. Server minimum and maximum stage-hit settings still apply.

Items in `axiomata:quality_cost_exempt` keep their listed material counts at every quality. The work multiplier still applies. See [Blueprint Data](Blueprint-Data#quality-cost-exemptions) to extend the tag.

## Use a blueprint

**Item assembly:** hold the blueprint in either hand and use it to open the assembly screen. A construction hammer is not required. The screen shows its result and the material costs for the drawing's quality. Keep the materials in your inventory and confirm assembly to receive the item. The blueprint being used cannot also pay for a material requirement.

**Field construction:** put the blueprint in the off hand and a construction hammer in the main hand. Use either item to open the blueprint screen, look at a valid location in the placement preview, then select **Start Construction**. The placed result is built with hammer blows as described below.

The blueprint is consumed when use succeeds, except in creative mode.

## Build a placed result

1. Carry every material requested for the current stage.
2. Right-click the highlighted section with the construction hammer.
3. Repeat after the hammer cooldown until the next stage appears.

The full material kit for a stage is removed on its first accepted hit. A hit counts only on the highlighted section, when the model has [construction markup](Developer-Integration#construction-markup).

Sneak-right-click with the hammer to undo work. Partial current-stage work is cleared first; repeated use dismantles completed stages and refunds their materials. Using it before the first stage is built removes the unfinished machine.
