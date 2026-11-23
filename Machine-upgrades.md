# Upgrades

Upgrade slots live in the dedicated **Upgrades** tab on the left rail of every powered processor and industrial controller, alongside live effect readouts. You can also **Sneak + Right-Click** a machine in the world with an upgrade item to install it directly.

![The Machine Upgrades tab showing installed Speed Upgrades and live speed, FE and buffer readouts.](https://raw.githubusercontent.com/LatroX-dev/ReMatter/1492388384494874d341a90705b4e450abac0c73/artwork/listing/screenshots/machine-upgrades-tab.jpg)

Compact processors have separate **Speed** (up to 4) and **Efficiency** (up to 4) slots. The compact **Material Synthesizer** also has a dedicated **Pressure Module** slot for Tier 2 crystallization (such as diamond). Industrial controllers (**Chemical Reactor**, **Preparation Reactor**, **Industrial Decomposer** and **Industrial Synthesizer**) have separate **Speed** (up to 4), **Efficiency** (up to 4) and **Parallel** (up to 3) slots; a formed Industrial Synthesizer includes Tier 2 crystallization pressure built in.

## Speed

Compact and industrial processors scale across 0–4 Speed Upgrades at **1× / 2× / 4× / 7× / 10×** speed (industrial controllers also run at **2× base speed**, up to **80× total throughput** with four parallel lanes). Each Speed Upgrade adds **+25% FE** per operation unless offset by Efficiency Upgrades. A very short recipe cannot finish faster than one operation per tick.

Recipe for [Speed Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#speed-upgrade).

## Efficiency

Each Efficiency Upgrade **doubles the machine's internal FE buffer** (up to **×16** with four), cancels one Speed Upgrade's **+25% FE** surcharge **1:1**, and reduces FE per operation by **5%** for each extra Efficiency Upgrade beyond the Speed count (up to **20%** saved). It does not increase speed. Integer rounding may slightly reduce the saving for small custom costs.

Recipe for [Efficiency Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#efficiency-upgrade).

Industrial hardware provides Field, Precision, process room or step capacity. It does not add another global speed multiplier or FE discount. Upgrades never replace the formed-shell, hardware or research requirements.

Changing upgrade type or count restarts an unfinished process. Inputs and energy are consumed only when the entire result can be committed. Drive, Terminal and Network Interface do not process recipes and do not benefit from these upgrades.

## Parallel industrial batches

Each Parallel Upgrade permits another concurrent lane, up to four. Height, input room and step capacity may limit useful lanes. Every batch needs complete inputs, output room and its full FE price. All active jobs share one transfer budget. Extra lanes do not create extra cable throughput.

Recipe for [Parallel Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Preparation-recipes#parallel-upgrade).
