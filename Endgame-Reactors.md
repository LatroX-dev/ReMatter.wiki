# Endgame Reactors and Deep-Core Extraction

Beyond the compact workshop and standard [Chemical Reactors](https://github.com/LatroX-dev/ReMatter/wiki/Chemical-Reactor), endgame progression spans dedicated **5×5×5 to 9×9×9** multiblock generators and converters alongside bedrock- and dimension-probing **Deep-Core Extractors**. Every multiblock shell renders seamless **Connected Reactor Glass**, supports mixed Glass/Casing panels, and can be previewed and built using **3D Blueprint Holograms**, **Auto-Build**, and **Atomic Dismantle** with the **Matter Wrench**.

![Active Transmutation Reactor, Deep-Core Extractor and Primal Reactor linked by energized Resonant Matter Cables](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/endgame-reactors.jpg)

## Energy Reactor

Build an **Energy Reactor** (`5×5×5` up to `9×9×9`, active `lightLevel = 12` on controllers and Fuel Cores) using **Energy Reactor Casing**, **Energy Reactor Glass**, and **Energy Reactor Ports**, with an **Energy Reactor Controller** on the front wall one block above the floor. Fit the hollow interior floor and ceiling with:

- [Reactor Fuel Cores](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#reactor-fuel-core): `+512M FE` internal buffer and `+1×` base generation per core.
- [Reactor Induction Coils](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#reactor-induction-coil): `+1,048,576 FE/t` output bandwidth and `+5%` fuel efficiency per coil (capped at `+25%`).

![Energy Reactor controls showing fuel modes, flux ramp-up and Coolant Overdrive](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/energy-reactor-ui.jpg)

Select one of three fuel modes directly in the controller:

- **Crystal (`16,384 FE/t` per Fuel Core):** Burns permitted loose Matrix Crystals from the left fuel slot or an Item Input port across multiple cores simultaneously.
- **Matter (`24,576–98,304 FE/t` per Fuel Core):** Draws high-energy fuels from a connected Matter Network — **Uranium** (`98,304 FE/t`), **Void Condensate** (`49,152 FE/t`, harvested in The End over void), or **Lithium + Hydrogen** (`24,576 FE/t`, from Overworld Ocean brine + water electrolysis). Flux ramps up continuously (`0–100%`).
- **Primal (`196,608 FE/t` per Fuel Core):** Draws `320 u/t` Primal Matter per core from the right Primal Cell bay or connected Matter Network.

Supply liquid **Water** (`+20%` FE output, `-15%` fuel) or gaseous **Nitrogen** (`+30%` Cryo Overdrive FE output, `-20%` fuel) via the Matter Network to boost yield. The Energy Reactor verifies remaining FE buffer room (`waiting_buffer_room`) before debiting fuel or coolant, throttles cleanly when full, never explodes, and preserves stored FE overhang safely if reshaped smaller. Pipe output directly into a 64-bit [Energy Matrix](https://github.com/LatroX-dev/ReMatter/wiki/Energy-Cubes#energy-matrix) via dedicated `POWER_OUTPUT` ports.

Recipes for [Energy Reactor Controller](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-reactor-controller), [Energy Reactor Casing](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-reactor-casing), [Energy Reactor Glass](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-reactor-glass), [Energy Reactor Port](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#energy-reactor-port).

## Transmutation Reactor

The **Transmutation Reactor** (`3×4×3` up to `9×9×9`) uses **Transmutation Reactor Casing**, **Transmutation Reactor Glass**, **Transmutation Machine Ports**, interior **Field Stabilizers**, and **Particle Emitters** to run **20 balanced transmutation routes** (from base elements and deep-refined feedstocks to rare tech metals, Astrion, Beryllium, Fluorine, Magnesium, Phosphorus, Quantium, and Vitalium — with zero waste byproducts).

Install an optional catalyst core — a [Particle Resonator](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#particle-resonator) or [Primal Matrix Core](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#primal-matrix-core) — when required or to accelerate supported chains. The **Matter Terminal** `Request Batch` planner automatically routes transmutation steps exclusively to formed Transmutation Reactors and checks Field strength and catalyst availability beforehand.

Recipes for [Transmutation Reactor Controller](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#transmutation-reactor-controller), [Transmutation Reactor Casing](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#transmutation-reactor-casing), [Transmutation Reactor Glass](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#transmutation-reactor-glass), [Transmutation Machine Port](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#transmutation-machine-port), [Particle Emitter](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#particle-emitter).

## Primal Reactor

The **Primal Reactor** (`5×5×5` up to `9×9×9`) requires **Primal Reactor Casing**, **Primal Reactor Glass**, **Primal Machine Ports**, **Particle Emitters**, **Primal Condenser Cores**, and an installed **Singularity Seed** (Primal Matrix Core):

- **Primal Condensation:** Collapses dense three-phase feedstocks and heavy FE budgets directly into stored **Primal Matter**. Install a [Mass Compression Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#mass-compression-upgrade) in the controller's dedicated slot to reduce condensation matter and FE costs by **30%**.
- **Primal Manifestation:** Manifests known solid elements in bulk from stored Primal Matter, scaling with interior hardware capacity and Stability.

Recipes for [Primal Reactor Controller](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#primal-reactor-controller), [Primal Reactor Casing](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#primal-reactor-casing), [Primal Reactor Glass](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#primal-reactor-glass), [Primal Machine Port](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#primal-machine-port), [Primal Condenser Core](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#primal-condenser-core).

## Deep-Core Extractor

Built around a diamond-tipped helical [Bore Core](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#bore-core), the **Deep-Core Extractor** is a single-block geological and dimensional extraction unit. Once placed over a qualifying stratum, it runs maintenance-free on FE and a Matter Network connection (no consumable drill heads or fluids):

| Source | Dimension | Stratum directly below extractor | Output per batch |
| --- | --- | --- | --- |
| **Deep Mineral Extraction** | Overworld | **Deepslate / Tuff / Bedrock** at `y ≤ 0` | `250 u` Mineral Slurry |
| **Saline Brine Pumping** | Overworld | **Water source** at least 2 blocks deep | `250 u` Saline Brine |
| **Magmatic Siphoning** | The Nether | **Lava source** | `200 u` Magmatic Filtrate |
| **Void Condensation** | The End | **Open Void** (air all the way to world bottom) | `150 u` Void Condensate (gas) |

Refine extracted filtrates in a **Chemical Reactor** or **Industrial Reactor** into metals, salts, trace feedstocks, or Energy Reactor `Void Condensate` / `Lithium` fuels. Install one [Extraction Focus Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#extraction-focus-upgrade) alongside Speed and Efficiency Upgrades to double extraction speed and halve FE per batch. Both liquid and gas Deep-Core sources can be planned and dispatched directly through the **Matter Terminal** `Request Batch` workflow as long as an extractor sits over a matching active probe site.

Recipes for [Deep-Core Extractor](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#deep-core-extractor), [Bore Core](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#bore-core), [Extraction Focus Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#extraction-focus-upgrade).
