# Store power and charge items

An Energy Cube keeps FE available between generation and use. Its recessed core and segmented charge display show its reserve. The three tiers share the same Ember crystal identity. Copper, turquoise and mauve bands match their Matter Cable tiers. Four identical horizontal ports accept the same centered cable connector on every side.

| Cube | Stored energy | Shared transfer limit | Charge + Discharge bays |
| --- | --- | --- | --- |
| Energy Cube | 4,000,000 FE | 2,048 FE/t | 1 + 1 |
| Reinforced Energy Cube | 32,000,000 FE | 16,384 FE/t | 2 + 2 |
| Resonant Energy Cube | 256,000,000 FE | 131,072 FE/t | 4 + 4 |

Recipes for [Energy Cube](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-cube), [Reinforced Energy Cube](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#reinforced-energy-cube), [Resonant Energy Cube](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#resonant-energy-cube).

Connect a source to an **Input** face and a machine or Matter Cable to an **Output** face, or cycle a face to **Input/Output** for bidirectional transfer. The front starts as Output, with all other faces as Input. Open **Sides** to configure each face. Left-click steps forward, right-click or Shift-click steps backward. Directions rotate with the cube. A **Disabled** face has plain casing and refuses transport, including vanilla hoppers. Input faces accept FE items into **Charge** or **Discharge** bays. Output faces release charged items from Charge bays and drained items from Discharge bays.

The core's pulses move **up while charging** and **down while discharging**, then settle when the stored energy stops changing. The charge level still shows the stored reserve. Enabled horizontal faces have the same appearance. A Disabled face hides its socket and core window behind plain casing.

Insert a compatible FE item into a **Charge** slot to fill it from the cube, or into a **Discharge** slot to drain stored FE from the item into the cube. All outputs and Charge slots share the tier's output allowance, while external inputs and Discharge slots share its input limit.

Craft a **Portable Energy Cell** (8,000,000 FE, 16,384 FE/t) to power a Wireless Matter Terminal or charge FE tools in your inventory when toggled with **Sneak + Right-Click**.

Recipe for [Portable Energy Cell](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#portable-energy-cell).

All three Energy Cubes, the Portable Energy Cell and the Wireless Matter Terminal share the **Energy Core** building block. Higher Energy Cube tiers upgrade the previous tier directly (`Energy Cube` → `Reinforced Energy Cube` → `Resonant Energy Cube`), transferring exact stored FE, configured side modes and docked Charge/Discharge items safely.

Recipe for [Energy Core](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-core).

Moving or upgrading a cube preserves its stored energy, side settings and docked items. Unreadable contents remain protected.
