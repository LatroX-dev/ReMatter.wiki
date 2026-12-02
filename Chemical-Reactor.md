# Build a working reactor

A **Chemical Reactor**, **Industrial Decomposer (Decomposer Reactor)**, or **Industrial Synthesizer (Synthesizer Reactor)** joins its interior crystal fittings into one shared reaction field. Fit at least one **Field Stabilizer** and one **Reaction Focus**.

![The working chamber of a Chemical Reactor.](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/chemical-reactor-detail.jpg)

## Fit the floor and crown

Both types can mount on either the inside floor or under the roof. Click the top face of a floor block or the underside of a roof block to turn the socket and point its crystal into the chamber. Sideways and unsupported placement are rejected.

Stabilizers use a crystal ring. Foci use one large focusing crystal. The same fitting looks mirrored at the ceiling. The field holds and transfers working material, so neither function relies on gravity. Keep the middle clear.

Recipes for [Chemical Reactor Controller](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#chemical-reactor-controller), [Industrial Decomposer Controller](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#decomposer-reactor-controller), [Industrial Synthesizer Controller](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#synthesizer-reactor-controller), [Field Stabilizer](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#field-stabilizer), [Reaction Focus](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#reaction-focus).

## Complete the shell and Connected Glass

Outer width and depth are **3–9 blocks**. Height is **4–9**, including floor and roof. Build edges and corners from **Reactor Casing**, fill walls with seamless borderless **Reactor Glass** or Casing (glass and casing also mix freely on floors and roofs wherever no interior hardware anchors directly against them), and place at least two **Machine Ports** in those panels. The front controller sits one block above the base.

Recipes for [Reactor Casing](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#reactor-casing), [Reactor Glass](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#reactor-glass), [Machine Port](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#machine-port).

<details>
<summary>View a compact 5 wide × 3 deep × 6 high example layer by layer</summary>

Read from the floor up. The first row of each layer is the front wall. Dots mark empty spaces. Uses **46 Casings, 29 Glass, 2 Ports, 1 controller, 1 Stabilizer and 1 Focus**.

**@** Chemical Reactor Controller · **C** Reactor Casing · **F** Reaction Focus · **G** Reactor Glass · **P** Machine Port · **S** Field Stabilizer

~~~text
Layer 1 (floor)
C C C C C
C C C C C
C C C C C

Layer 2
C G @ G C
P S . . G
C G G G C

Layer 3
C G P G C
G . . . G
C G G G C

Layer 4
C G G G C
G . . . G
C G G G C

Layer 5
C G G G C
G . . F G
C G G G C

Layer 6 (roof)
C C C C C
C C C C C
C C C C C
~~~

</details>

After formation, sneak-use the outside face of each Machine Port with an empty hand (or use a Matter Wrench in **Ports** mode) to set its mode. Supply FE at the **Power** Port and connect the **Matter** Port to a Matter Drive network. Keep at least one readable Cell in the Drive.

## Expand the working field

Each **Reaction Focus adds 16,000 u of simultaneous input room**. Each **Field Stabilizer adds Field**; advanced procedures require **Field 4 or 8**. Neither fitting adds a global speed bonus or an FE discount. See [Reactor hardware](https://github.com/LatroX-dev/ReMatter/wiki/Reactor-hardware).

Inputs and outputs stay exact. Each controller runs one batch, or up to four concurrent lanes with Parallel Upgrades. Empty chamber space adds no throughput. Pause before moving parts; breaking the shell restarts the unfinished batch when the chamber forms again.

The formed chamber's Casing, Glass, Ports, and fittings can only be broken by players permitted to use its controller. A chamber never takes over a Machine Port inside another owner's chamber.

## Interactive Blueprint Planner, 3D Hologram, Auto-Build and Dismantle

![In-world 3D Blueprint Hologram guiding completion of a 5×5×5 Energy Reactor](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/blueprint-hologram-preview.jpg)

Open any industrial controller's **Settings → Structure** panel (across standard, Preparation, Energy, Transmutation, Primal, and Energy Matrix multiblocks) to configure dimensions up to **9×9×9**, port count, interior module counts, and **Shell Style** (**Sides Glass**, **All Glass**, or **Full Casing**):

![Multiblock Blueprint Planner showing live bill of materials and Shell Style options](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/blueprint-settings-ui.jpg)

- **3D Blueprint Hologram:** Toggle the in-world wireframe hologram to inspect missing, misplaced, or obstructing blocks and see a live Bill of Materials.
- **Partial-Build Detection & Ground Lift:** Placing a controller against a partially built shell proposes completion automatically, and pressing **Auto-Build** from solid floor lifts the controller cleanly (`+1` block) when space permits.
- **Claim-Compatible Auto-Build:** Verifies the entire chamber volume and NeoForge block placement permissions beforehand with full transactional rollback — if any foreign block, fluid, entity, or claim blocks placement, zero blocks are placed and the hologram highlights the obstruction.
- **Atomic Dismantle:** Hold the **Matter Wrench** in **Dismantle** mode on a formed controller to atomically pick up interior modules, shell, and controller together while saving the exact layout (including mixed glass, ports, and Energy Matrix tiers) onto the controller item.

## Industrial Decomposer and Industrial Synthesizer

Swap the front controller for an **Industrial Decomposer Controller** (Copper crystal) or **Industrial Synthesizer Controller** (Leaf crystal) using the same `3×4×3`–`9×9×9` shell with at least one Field Stabilizer and one Reaction Focus. Both run at **2× base speed** and accept up to **4× Speed**, **4× Efficiency**, and **3× Parallel** upgrades (up to **80×** total throughput across 4 concurrent lanes).

- **Industrial Decomposer:** Also provides a dedicated **Enrichment Upgrade** slot and supports optional **`O₂`**, **Field ≥ 4 `HCl`**, and **Field ≥ 8 `H₂SO₄`** leaching (**Off** by default) up to **5×** yield plus trace byproducts ([Ore enrichment and leaching](https://github.com/LatroX-dev/ReMatter/wiki/Ore-enrichment-and-leaching)).
- **Industrial Synthesizer:** Includes Tier 2 crystallization pressure built in (making diamonds and diamond blocks across parallel lanes without using an upgrade slot) and routes **items, fluids, FE, and matter** through configured Machine Ports.

All lanes share [one controller transfer budget](https://github.com/LatroX-dev/ReMatter/wiki/Cable-throughput); extra cables and ports do not add rates. For Energy, Transmutation, and Primal Reactors, see [Endgame Reactors](https://github.com/LatroX-dev/ReMatter/wiki/Endgame-Reactors).
