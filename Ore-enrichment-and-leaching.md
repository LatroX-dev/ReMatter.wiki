# Ore enrichment and chemical leaching

Both the compact [Decomposer](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#decomposer) and the industrial [Decomposer Reactor](https://github.com/LatroX-dev/ReMatter/wiki/Chemical-Reactor#industrial-decomposer-and-industrial-synthesizer) can multiply substance yields from non-synthesizable raw ores, raw ore blocks, metal ore blocks, **47 mineral, chemistry, and gem ore blocks**, and **Ancient Debris** without adding intermediate ore-cluster inventory items.

Only the **single highest active tier** applies per batch — mechanical enrichment and leaching reagents never stack together. Chemical leaching (`O₂`, `HCl`, and `H₂SO₄`) runs exclusively in the **Industrial Decomposer** and starts **Off** by default.

| Tier | Requirement | Raw / mineral / gem / debris ore | Metal ore block | FE multiplier |
| --- | --- | ---: | ---: | ---: |
| Base | None (Decomposer & Industrial Decomposer) | 1× | 1× | 100% FE |
| **Enrichment Upgrade** | Upgrade slot (chemistry-free, Decomposer & Industrial Decomposer) | **1.5×** | **2.5×** | +50% FE |
| **Oxygen Oxidation** | `250 u O₂` gas in Matter Network (Industrial Decomposer) | **2×** | **3×** | +50% FE |
| **HCl Leaching** | `250 u HCl` gas, Industrial Decomposer Field ≥ 4 | **2.5×** | **4×** | +100% FE |
| **Sulfuric Acid Leaching** | `250 u H₂SO₄` gas, Industrial Decomposer Field ≥ 8 | **3×** | **5×** | +150% FE |

## Enrichment Upgrade (chemistry-free)

Install one [Enrichment Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#enrichment-upgrade) in a compact Decomposer or Industrial Decomposer (`Upgrades` tab, or Sneak + Right-Click with the upgrade item). It boosts mechanical decomposition to **1.5×** on raw ores, mineral/gem/debris ores, and Ancient Debris, and **2.5×** on metal ore blocks at **+50% FE**, with no gas reagent required. The compact Decomposer runs strictly chemistry-free (base or Enrichment Upgrade only), while Speed and Efficiency Upgrades work alongside it in their own separate slots.

## Chemical leaching and byproducts

When connected to a Matter Drive storing gaseous **`O₂` (Oxygen)**, **`HCl` (Hydrogen Chloride)**, or **`H₂SO₄` (Sulfuric Acid)**, an **Industrial Decomposer** with leaching enabled can consume `250 u` of reagent per ore item (`2,250 u` for a 9-item raw storage block):

- **`O₂` Oxidation** requires an **Industrial Decomposer**. Collect Oxygen with an [Atmospheric Collector](https://github.com/LatroX-dev/ReMatter/wiki/Chemical-processes#atmospheric-collection) or via **Water electrolysis** in a Chemical Processor.
- **`HCl` Leaching** requires an **Industrial Decomposer** with **Field ≥ 4**. Along with `4×` primary metal (`2.5×` on raw/mineral ores), metal ores yield trace metal and silica byproducts. Produce Hydrogen Chloride via **Hydrogen chloride synthesis** from Hydrogen and Chlorine (**Salt electrolysis**).
- **`H₂SO₄` Leaching** requires an **Industrial Decomposer** with **Field ≥ 8**. It yields `5×` primary metal (`3×` on raw/mineral ores) plus richer trace metal and silica byproducts. Produce Sulfuric Acid from Sulfur and Oxygen (**Sulfur dioxide synthesis** → **Sulfur trioxide synthesis** → **Sulfuric acid synthesis**).

Every byproduct and multiplied primary output requires free storage room in your Matter Network; a full cell pauses the batch cleanly without partial consumption.

## Leaching mode control and 9× raw blocks

Use the **Leaching** toggle button in the **Industrial Decomposer** screen (starts **Off** by default and cycles `Off` → `Auto` → `O₂` → `HCl` → `H₂SO₄`) to choose how batches run:

- **Off (default):** Disables reagent consumption so you preserve chemical stocks and run at base `1×` or on the installed **Enrichment Upgrade** (`1.5×` / `2.5×`).
- **Auto:** Uses the highest eligible reagent tier currently stocked in the connected Matter Network (falling back cleanly to the installed Enrichment Upgrade, or `1×` base decomposition).
- **Oxygen / HCl / Sulfuric Acid:** Locks batches to that specific reagent and waits safely until reagent stock, Industrial Field, and storage room are ready.

Jade shows installed Enrichment Upgrades on Decomposers and the active Leaching mode on Industrial Decomposers, and Configuration Cards store and show active leaching modes when copying setups between Industrial Decomposers.

Nine-item raw metal storage blocks (e.g. `Block of Raw Iron`) scale both reagent cost (`2,250 u`) and yields (`9×`) identically to decomposing nine individual raw ores. Because **Enrichment Upgrades** do not stack with leaching, raw storage blocks with Enrichment alone yield `9 × 1.5× = 13.5×` one raw ore's base matter without spending gas.

See [Machine upgrades](https://github.com/LatroX-dev/ReMatter/wiki/Machine-upgrades) for upgrade interactions and [Chemical processes](https://github.com/LatroX-dev/ReMatter/wiki/Chemical-processes) for acid synthesis details.
