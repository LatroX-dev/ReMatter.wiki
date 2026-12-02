# Store power in Energy Cubes and 64-bit Energy Matrices

An **Energy Core** is the shared Ember capacitor building block behind every Energy Cube tier, the Portable Energy Cell, the Wireless Matter Terminal, the Energy Matrix, and the Energy Reactor.

## Energy Cubes

An Energy Cube keeps FE available between generation and use. Its recessed core and segmented charge display show its reserve. The four tiers build directly on each other (**Energy Cube** → **Reinforced Energy Cube** → **Resonant Energy Cube** → **Primal Energy Cube**), sharing the same Ember crystal identity while copper, turquoise, mauve, and animated Primal bands match their progression tiers. Four identical horizontal ports accept the same centered cable connector on every side.

| Cube | Stored energy | Shared transfer limit | Charge + Discharge bays |
| --- | ---: | ---: | ---: |
| Energy Cube | `8,000,000 FE` | `8,192 FE/t` | 1 + 1 |
| Reinforced Energy Cube | `64,000,000 FE` | `65,536 FE/t` | 2 + 2 |
| Resonant Energy Cube | `512,000,000 FE` | `524,288 FE/t` | 4 + 4 |
| Primal Energy Cube | `4,096,000,000 FE` | `4,194,304 FE/t` | 4 + 4 |

Recipes for [Energy Cube](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-cube), [Reinforced Energy Cube](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#reinforced-energy-cube), [Resonant Energy Cube](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#resonant-energy-cube), [Primal Energy Cube](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#primal-energy-cube).

Connect a source to an **Input** face and a machine or Matter Cable to an **Output** face, or cycle a face to **Input/Output** for bidirectional transfer. The front starts as Output, with all other faces as Input. Open **Sides** to configure each face: left-click steps forward, right-click or Shift-click steps backward. Directions rotate with the cube. A **Disabled** face has plain casing and refuses transport, including vanilla hoppers. Input faces accept FE items into **Charge** or **Discharge** bays; Output faces release charged items from Charge bays and drained items from Discharge bays.

The core's pulses move **up while charging** and **down while discharging**, then settle when the stored energy stops changing. Enabled horizontal faces have the same appearance; a Disabled face hides its socket and core window behind plain casing.

Insert a compatible FE item into a **Charge** slot to fill it from the cube, or into a **Discharge** slot to drain stored FE from the item into the cube. All outputs and Charge slots share the tier's output allowance, while external inputs and Discharge slots share its input limit.

Moving **or upgrading** an Energy Cube to the next tier preserves its stored FE, side configuration, and docked Charge/Discharge items safely. Cubes with unreadable or unknown-schema data are refused by upgrade recipes so protected contents are never lost.

## Energy Matrix

For silent multi-billion-FE reserves, build a standalone **Energy Matrix** (**3×3×3** up to **9×9×9**, with an interior cavity of at least 2 blocks) using **Energy Matrix Casing**, **Energy Matrix Glass**, and **Energy Matrix Ports**, with an **Energy Matrix Controller** in the front wall. Energy Matrix Ports can be placed on any wall, floor, or roof panel and configured as `POWER`, `POWER_OUTPUT` (supporting Auto-Output into external cables and Matter Cable Relays), or `REDSTONE`.

![64-bit Energy Matrix UI showing mixed Cell and Provider capacity and live In/Out telemetry](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/energy-matrix-ui.jpg)

Pack the hollow 3D cavity with any mix of **Energy Matrix Cells** (capacity) and **Energy Matrix Providers** (shared I/O transfer rate) across four tiers:

| Tier | Matrix Cell Capacity | Matrix Provider Transfer |
| --- | ---: | ---: |
| **Basic** | `64,000,000 FE` | `262,144 FE/t` |
| **Reinforced** | `512,000,000 FE` | `1,048,576 FE/t` |
| **Resonant** | `4,096,000,000 FE` | `4,194,304 FE/t` |
| **Primal** | `32,768,000,000 FE` | `16,777,216 FE/t` |

The Energy Matrix operates completely silently, displays live 64-bit storage and In/Out telemetry, supports **Auto-Build** and **Atomic Dismantle** via **Matter Wrench** (preserving every internal Cell/Provider tier and mixed Glass layout), and provides built-in Charge (`+`) and Discharge (`-`) item bays.

Recipes for [Energy Matrix Controller](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-matrix-controller), [Energy Matrix Casing](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-matrix-casing), [Energy Matrix Glass](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-matrix-glass), [Energy Matrix Port](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-matrix-port), [Energy Matrix Cell](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-matrix-cell), [Energy Matrix Provider](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-matrix-provider).

## Portable Energy Cell and Energy Core

Craft a [Portable Energy Cell](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#portable-energy-cell) (`16,000,000 FE`, `65,536 FE/t`) from two [Energy Cores](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-core) to power a Wireless Matter Terminal or continuously recharge FE tools in your inventory and equipped **Curios** (`belt`/`curio`) slots when toggled with **Sneak + Right-Click**.
