# Chemical processes, atmospheric capture and deep extraction

Connect a **Chemical Processor** to your Matter Drive, install a readable Cell, and provide external FE. Choose electrolysis, reactions, separation, heating, cooling, or Air Separation across **62 chemical, crystallization, bio-organic, refining, and transmutation processes**. The **Chemical Reactor** and other industrial multiblocks scale these processes in an expandable chamber; inspect every input, output, Field requirement, FE cost, and duration directly in the recipe picker.

![The Atmospheric Collector with an open intake.](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/atmospheric-collector.jpg)

| Left | Middle | Right |
| --- | --- | --- |
| Chemical Processor | Matter Drive | Material Synthesizer |

## Recover useful byproducts and scale into late-game loops

- **Soil and Water:** **Soil separation** supplies Carbon, Silica, and Water. **Water electrolysis** yields Hydrogen and Oxygen; **Water synthesis** recombines them.
- **Standalone Acid & Leaching Chemistry:** Produce Hydrogen Chloride via **Salt electrolysis** and **Hydrogen chloride synthesis**, and Sulfuric Acid via **Sulfur dioxide synthesis** → **Sulfur trioxide synthesis** → **Sulfuric acid synthesis** to supply [Ore enrichment and leaching](https://github.com/LatroX-dev/ReMatter/wiki/Ore-enrichment-and-leaching).
- **Industrial Growth & Late-Game Synthesis:** Higher-Field **Chemical Reactors** (`Field ≥ 4`, often requiring `requires_known_outputs`) unlock crystal and mineral growth routes (`quartz_growth`, `emerald_growth`, `lapis_growth`, `peridot_growth`, `fluorite_growth`, `prismarine_shard_growth`, `prismarine_crystal_growth`, `echo_synthesis`, `sky_stone_synthesis`), Field-4 `clay_synthesis` (`192,000 FE`), `coal_synthesis`, `charcoal_pyrolysis`, `graphite_synthesis`, `uraninite_oxidation`, `lime_electrolysis`, bio/organic chemistry (`starch`, `sucrose`, `beeswax`, `amber`, `pigment`, `protein`, `calcium_phosphate`, `seashell`), and deep-filtrate refining.
- **20 Transmutation Routes:** Dedicated endgame element transmutations run exclusively in a formed [Transmutation Reactor](https://github.com/LatroX-dev/ReMatter/wiki/Endgame-Reactors#transmutation-reactor).

Every byproduct requires free storage room in your Matter Network. A full store pauses the whole batch cleanly before partial consumption.

## Heat and cool

Choose evaporation, condensation, mineral melting, or solidification in the same reactor. The displayed phases distinguish heating from cooling. Both directions require FE. Follow [Production routes](https://github.com/LatroX-dev/ReMatter/wiki/Production-routes) through the Material Synthesizer or Industrial Synthesizer to export the melted material into its fluid tank.

Recipe for [Chemical Processor](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#chemical-processor).

## Crystal outputs

Use the **Material Synthesizer** or **Industrial Synthesizer** for explicitly approved crystal-family products. Install **one Pressure Module** in the compact Synthesizer's dedicated **Pressure** slot for Tier 2 crystallization, required for **every diamond form**, including native AE2/RS crafting patterns. Speed and Efficiency Upgrades stay available in their own dedicated slots at the same time, and a formed **Industrial Synthesizer** includes Tier 2 crystallization pressure built in.

Recipe for [Pressure Module](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#pressure-module).

## Atmospheric collection

Choose an environmental source on a Chemical Processor or Chemical Reactor. The **Atmospheric Collector** runs the same sources at twice the speed and half the base FE. Connect a Matter Drive with room in a Cell for every output. For a source marked **Open sky**, keep the intake above the machine clear and exposed to the sky.

### Default collection sources

| Source | Dimension | Intake | Gas units per batch |
| --- | --- | --- | --- |
| Air Separation | `minecraft:overworld` | Open sky | 200 Oxygen |
| Atmospheric CO2 capture | `minecraft:overworld` | Open sky | 150 Oxygen, 50 Carbon Dioxide |
| Atmospheric nitrogen capture | `minecraft:overworld` | Open sky | 400 Nitrogen |
| Subterranean vapor condensation | `minecraft:overworld` | Covered or open | 250 Water Vapor, 50 Carbon Dioxide |
| Void atmosphere intake | `minecraft:the_end` | Open sky | 150 Hydrogen, 50 Oxygen |
| Nether fume extraction | `minecraft:the_nether` | Covered or open | 150 Sulfur Dioxide, 100 Carbon Dioxide |

### Using the collected gas and Deep-Core Extraction

Recipe for [Atmospheric Collector](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#atmospheric-collector).

Oxygen, Nitrogen (for Energy Reactor Cryo Overdrive), Hydrogen, Chlorine, and other non-reserved gases can feed Mekanism machines through a Drive with Automation enabled and a Pressurized Tube, or travel via a **Pressurized Canister**. Renewable atmosphere collection remains an explicit environmental source with power and storage costs.

Gas venting starts off. An owner may explicitly discard selected **new** gas outputs in Production settings. Existing stored gas remains untouched, and a stock target cannot count a gas that the device is venting.

For liquid and gaseous subsurface extraction (**Mineral Slurry**, **Saline Brine**, **Magmatic Filtrate**, and **Void Condensate**), see the **Deep-Core Extractor** section in [Endgame Reactors](https://github.com/LatroX-dev/ReMatter/wiki/Endgame-Reactors#deep-core-extractor).
