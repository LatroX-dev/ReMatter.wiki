# A deliberately separate reserve

Primal Matter is a rare resource, never silently pulled into ordinary manufacturing. Ordinary Matter Cells reject it; **Primal Cells hold only Primal Matter**. A Matter Drive can hold both ordinary Matter Cells and Primal Cells at the same time with separate totals. Ordinary compact processors see only ordinary stock.

| Source | Where it appears |
| --- | --- |
| Deepslate Primal Ore | New Overworld terrain, Deepslate at `y −60 to −24` |
| Nether Primal Ore | New Nether terrain, Netherrack at `y 16 to 96` |
| End Primal Ore | New outer End islands; the central island is excluded |

Mine with iron tools or better. One ore drops **one Shard** (Fortune adds none); Silk Touch keeps one ore block. Either source loads exactly **1,000 u**, with no ore-processing bonus. Existing chunks are not refilled, and search yields vary across terrain and dimensions.

A Primal Cell displays a moving Primal rail on its cartridge and mounted faceplate beside its status lamp. The `16k` and `64k` recipes show a static Violet crystal window, the `256k` and `1M` cells use **Primal Crystals**, and the **4M Primal Cell** uses a **Primal Matrix Core**.

## Load and transfer

Recipes for [Primal Cell 16k](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#primal-cell-16k), [Primal Cell 64k](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#primal-cell-64k), [Primal Cell 256k](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#primal-cell-256k), [1M Primal Cell](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#1m-primal-cell), [4M Primal Cell](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#4m-primal-cell).

The cells hold `16,000`, `64,000`, `256,000`, `1,000,000`, or `4,000,000 u`. In your inventory, **right-click a Primal Cell with Shards, Silk-Touch ore, or another Primal Cell**, or dock two Primal Cells in a **Cell Transfer Station** (`Transfer` / `Swap`). Whole source items load only when they fit; cell transfer preserves exact quantities and keeps the empty source cell.

Analyzer and Primal Converter pay only from their own payment slot; nearby Drive reserves are never spent automatically. In the late-game, the **[Primal Reactor](https://github.com/LatroX-dev/ReMatter/wiki/Endgame-Reactors#primal-reactor)** can condense bulk three-phase matter and extreme FE into new Primal Matter (and [Energy Reactors](https://github.com/LatroX-dev/ReMatter/wiki/Endgame-Reactors#energy-reactor) can burn Primal Matter at `196,608 FE/t` per Fuel Core).

## Explicit conversion

Recipe for [Primal Converter](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#primal-converter).

Open the target picker and search by **name, symbol, or stable ID**. Each allowed solid element shows its Primal-to-output ratio, and locked targets explain missing research. Select a known target, choose a finite quantity, and press Start. Output transfers directly to an eligible ordinary Cell in your connected Matter Drive network; hover the destination readout to inspect the receiving **Drive position, Cell bay, and free space**.

One complete output batch must fit inside a single readable ordinary Cell whose substance and phase partition accepts it. Missing destination room leaves the payment Cell untouched.

| Target class | Primal for `1,000 u` result | Base FE / duration |
| --- | ---: | ---: |
| Common | `1,000 u` | `64,000 FE` / `40 seconds` |
| Scarce | `2,000 u` | `96,000 FE` / `50 seconds` |
| Invented | `4,000 u` | `128,000 FE` / `60 seconds` |

Choose multiples of `250 u`. Read exact output and cost in the UI; splitting never improves the rate. Ordinary matter can only become Primal inside a formed **Primal Reactor**, never in compact machines.

## Making Primal Crystals

A Preparation Reactor with **Precision 4** stabilizes `4` Primal Shards and `1` Matrix Crystal into `1` Primal Crystal (`256,000 FE`, `960 s`). Primal Crystals build the **Discovery Lens**, larger Primal Cells, **Dimensional Entangled Links**, and **Primal Matrix Cores**. They are never generator fuel.
