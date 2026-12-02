# Upgrades

Upgrade slots live in the dedicated **Upgrades** tab on the left rail of every powered processor, specialist extractor, and industrial controller, alongside live effect readouts. You can also **Sneak + Right-Click** a machine in the world with an upgrade item to install it directly.

![The Machine Upgrades tab showing installed Speed Upgrades and live speed, FE and buffer readouts.](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/machine-upgrades-tab.jpg)

Compact processors have separate **Speed** (up to 4) and **Efficiency** (up to 4) slots. The compact **Material Synthesizer** adds a dedicated **Pressure Module** slot for Tier 2 crystallization (such as diamond). Industrial controllers (**Chemical Reactor**, **Preparation Reactor**, **Industrial Decomposer**, and **Industrial Synthesizer**) have separate **Speed** (up to 4), **Efficiency** (up to 4), and **Parallel** (up to 3) slots; a formed Industrial Synthesizer includes Tier 2 crystallization pressure built in.

## Speed

Compact and industrial processors scale across 0–4 Speed Upgrades at **1× / 2× / 4× / 7× / 10×** speed (industrial controllers also run at **2× base speed**, up to **80× total throughput** with four parallel lanes). Each Speed Upgrade adds **+25% FE** per operation unless offset by Efficiency Upgrades. A very short recipe cannot finish faster than one operation per tick.

Recipe for [Speed Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#speed-upgrade).

## Efficiency

Each Efficiency Upgrade **doubles the machine's internal FE buffer** (up to **×16** — `512,000 FE` compact, `2,048,000 FE` industrial), cancels one Speed Upgrade's **+25% FE** surcharge **1:1**, and reduces FE per operation by **5%** for each extra Efficiency Upgrade beyond the Speed count (up to **20%** saved). It does not increase speed. Integer rounding may slightly reduce the saving for small custom costs.

Recipe for [Efficiency Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#efficiency-upgrade).

Industrial hardware provides Field, Precision, process room, or step capacity. It does not add another global speed multiplier or FE discount, and upgrades never replace formed-shell, hardware, or research requirements.

Changing upgrade type or count restarts an unfinished process, and removing Efficiency Upgrades clamps stored FE to the lower buffer capacity. Inputs and energy are consumed only when the entire result can be committed. Matter Drives, Matter Terminals, Network Interfaces, Crystal Generators, and the Primal Converter do not accept Speed/Efficiency upgrades.

## Parallel industrial batches

Each Parallel Upgrade permits another concurrent lane on industrial processing controllers, up to four. Height, input room, and step capacity may limit useful lanes. Every batch needs complete inputs, output room, and its full FE price. All active jobs share one transfer budget; extra lanes do not create extra cable throughput.

Recipe for [Parallel Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Preparation-recipes#parallel-upgrade).

## Specialist upgrades

- **[Enrichment Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#enrichment-upgrade)** *(Decomposer / Industrial Decomposer, 1 slot)*: Chemistry-free ore multiplication yielding **1.5×** on raw ores, 47 mineral/gem/debris ores, and Ancient Debris, and **2.5×** on metal ore blocks (`+50% FE`; overtaken cleanly when chemical leaching is enabled in the Industrial Decomposer — see [Ore enrichment and leaching](https://github.com/LatroX-dev/ReMatter/wiki/Ore-enrichment-and-leaching)).
- **[Extraction Focus Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#extraction-focus-upgrade)** *(Deep-Core Extractor, 1 slot)*: Doubles extraction speed and halves FE consumption per batch alongside Speed and Efficiency Upgrades.
- **[Mass Compression Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#mass-compression-upgrade)** *(Primal Reactor, 1 slot)*: Reduces Primal condensation matter and FE costs by **30%**.
- **[Anchor Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#anchor-upgrade)** *(Machines, Dimensional Entangled Links, Wireless Access Points, 1 slot)*: Native chunkloading for the host device or formed multiblock (`+16 FE/t` upkeep; respects server chunk quotas — see [Chunkloading and Security](https://github.com/LatroX-dev/ReMatter/wiki/Chunkloading-and-Security)).
