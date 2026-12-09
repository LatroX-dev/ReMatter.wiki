# Grow the shared material network

Your [sand-to-glass starter line](https://github.com/LatroX-dev/ReMatter/wiki/Your-first-glass) already uses a **Matter Drive**. Add item transport for continuous production, then more Drives when you need capacity. Each Drive holds up to six individually removable Cells in two columns of three. Its populated front bays match the Contents slots, and connected machines share all readable Cells.

![The Matter Terminal lists solid, liquid, and gaseous stock with Global Network Reserves and batch planning.](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/matter-terminal-stock.jpg)

Attach transport to the sides, back or bottom. Device fronts and open machine tops never connect. A sealed device's top starts **Disabled**. Enable it in **Settings → Sides** when needed. Disabled faces are plain casing, with no socket. The side diagram labels each face and shows its role. Left-click cycles forward. Right-click or Shift-click cycles backward. Energy Cubes are the exception with six configurable faces. A Matter Terminal connects only at its back. Industrial controllers use separate Machine Ports.

Recipe for [Matter Drive](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#matter-drive).

## 1. Keep the Cell in storage

Place Decomposer, Drive and Synthesizer in a touching row. Put the Cell in any of the Drive's six **Contents** slots. Check the connected stock in **Settings** before starting work.

The Drive needs no FE. Both processors still need their own FE connections.

| Left | Middle | Right |
| --- | --- | --- |
| Decomposer | Matter Drive | Material Synthesizer |

## 2. Add hoppers and chests

Enable **Automation** on the Decomposer and configure its sealed top for item input in **Settings → Sides**. Place a hopper pointing down into that face with a chest above it. Put another downward hopper below the Synthesizer and an output chest below it.

| Level | Decomposer side | Center | Synthesizer side |
| --- | --- | --- | --- |
| Top | Input chest | | |
| Above machines | Hopper pointing down | | |
| Machine level | Decomposer | Matter Drive with Cell | Material Synthesizer |
| Below machines | | | Hopper pointing down |
| Bottom | | | Output chest |

You can dig space below the Synthesizer for its hopper and chest.

## 3. Start continuous production

Enable **Automation** in both processors' **Settings** tabs. Hover its symbol to read the explanation; the small On/Off label shows the setting. Compact processors with physical outputs also provide an optional **Auto-Eject** toggle in **Settings → Access** (off by default): when enabled alongside Automation, finished items and fluids push automatically into adjacent inventories or tanks on faces explicitly set to **Item Output** or **Fluid Output** — and the **Configuration Card** copies this setting together with side modes. Press **Start** on the Decomposer if it is paused.

On the Synthesizer, open **Choose recipe** or **Recipe**, filter by the six category tabs (**All**, **Metals**, **Crystals**, **Stone**, **Organic**, **Fluids**) or toggle **`In stock only`**, select **Glass**, and confirm with **Use recipe**. Then enable **Loop** beside **Make 1** on the main view. Put sand in the input chest. The line now produces glass while input, power, and space remain available.

Hoppers do not select recipes or request synthesis jobs. **Loop** supplies the continuing requests. Toggle it off to stop continuous production. **Pause** keeps the current order and **Resume** continues it. Changing the product cancels the old request.

## Sort and transfer Cells

The **Cell Transfer Station** holds **one Source Cell on the left and one Target Cell on the right**. Place both Cells in the dock (either in the menu or by right-clicking the left/right bay in the world) and press **Transfer** to move contents, or **Swap** to exchange both bays in one click.

By default, **Transfer** moves every compatible substance (including Primal Matter between Primal Cells). If you only want to transfer specific substances from a mixed Source Cell, click their badges in the Source Contents box below the dock. Click **All** to return to transferring everything. Hover the status line for exact ordinary and Primal amounts and the last transfer. Only what fits moves, and the Source Cell keeps every remainder.

Recipe for [Cell Transfer Station](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#cell-transfer-station).

## Configure what a Cell stores

Open the **Cell Filter** tab on the left rail and choose **Source Cell** or **Target Cell** to edit any Matter Cell or Void Cell in place. Search the catalogue and click badges to whitelist the desired substance/phase pairs. These are ghost filters, so you do not need an inventory item for the substance and no resources are consumed. **Contents** copies exactly the types currently stored in that Cell. **All** removes the restriction. **Clear** empties the whitelist so nothing is accepted.

The partition is saved on the Cell and works after moving it into a **Matter Drive**, including connected processor outputs and Primal Converter credits. Filters affect future insertion. Existing quantities remain safe and extractable even if their types no longer match the whitelist. Unknown stored substances keep their IDs and quantities. Primal Cells have a fixed resource and need no substance whitelist.

Primal Cells also retain their inventory gesture for loading Shards or ore and moving their separate reserve. Ordinary substance transfers use the Station.

## Larger Cells

Ordinary Matter Cells hold **64× more matter** to match AE2 (`1k`/`4k`/`16k`/`64k`) and Refined Storage (`4k`/`16k`/`64k`/`256k`) storage ratios while keeping `1,000 u = 1 ingot / 1 bucket`:

- **4M Matter Cell** (`4,000,000 u` = 4,000 ingots/buckets): Matrix Crystal, Control Circuit and Cell Housing.
- **16M Matter Cell** (`16,000,000 u` = 16,000 ingots/buckets): Matrix Cluster, Control Circuit, two Rhevon Ingots and Cell Housing.
- **64M Matter Cell** (`64,000,000 u` = 64,000 ingots/buckets): two Matrix Clusters, Optical Circuit, Diamond Lattice, Ender Conductor and Cell Housing.
- **256M Matter Cell** (`256,000,000 u` = 256,000 ingots/buckets; `1,536,000,000 u` per 6-bay Drive): Mint Matrix Crystal, four Matrix Clusters, two Optical Circuits, two Ender Conductors, Diamond Lattice, Netherite Sheath and Cell Housing.
- **Void Matter Cell**: accepts whitelisted substance overflow and safely discards excess amounts once full.

*(Existing `64k`/`256k`/`1M` Matter Cells from earlier worlds migrate automatically to `4M`/`16M`/`64M` via NeoForge item aliases without losing contents or partitions.)*

A Cluster combines four Crystals with Rhedon, Virel, Structural Bars and Matrix Blend. An Optical Circuit uses Lumivex, glass, a Control Circuit and Diamond Lattices. Each Cell also needs a separately crafted Cell Housing.

Recipes for [Matrix Cluster](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#matrix-cluster), [Optical Circuit](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#optical-circuit), [4M Matter Cell](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#4m-matter-cell), [16M Matter Cell](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#16m-matter-cell), [64M Matter Cell](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#64m-matter-cell), [256M Matter Cell](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#256m-matter-cell), [Void Matter Cell](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#void-matter-cell).

Every Cell supports up to **512 substance/phase pairs**. Solids, liquids and gases share its space. Water and water vapor are different types.

Crafting a new Cell gives you an empty Cell. Installed Cells keep their own contents, and the Drive pools their available stock. Connect a powered **Wireless Access Point** (upgradable with up to `16` **Wireless Boosters** for `128–512` blocks at up to `104 FE/t`, a **Dimensional Card** for unlimited cross-dimension access at `256 FE/t`, and an **Anchor Upgrade** at `+16 FE/t` to keep the Access Point chunk loaded) and sneak-use a charged **Wireless Matter Terminal** on it to link your network. Bind **Controls → ReMatter → Open Wireless Matter Terminal** to open a carried or **Curios**-equipped terminal directly without switching hotbar slots.

Recipes for [Wireless Access Point](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#wireless-access-point), [Wireless Booster](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#wireless-booster), [Dimensional Card](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#dimensional-card), [Wireless Matter Terminal](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#wireless-matter-terminal).

## Extend the network

Matter Cables carry matter-network traffic and forward FE that an external generator or energy store pushes into them. They store no FE, and nothing can pull FE out through a cable. The network supports up to **64 Drives** in loaded chunks. The lowest cable tier in the network sets its total node limit, counting machines and the cables on the routes between them. The limit is **256** for Matter Cable, **384** for Reinforced and **512** for Resonant. Cable branches that reach none of your machines do not count. If the network grows past that limit, cables of the weakest tier and the devices only they reach are left out. The stronger part keeps working. A cable system larger than 4,096 connected blocks is too large.

A network includes only your own machines. Other players' machines on the same cables stay separate. Cables belong to their placer. Only the owner or an operator may remove them. Cable traversal and pushed FE remain within that owner's devices. On a shared server, protect your base with a claim mod.

Connect Matter Cables to eligible rear, side, or bottom ports. The Matter Terminal connects at the rear. In the Terminal's **Devices** view, search devices by custom name or dimension, open connected device menus, queue a single recipe on a compatible worker, or open **Request Batch** to plan and dispatch multi-step reaction, atmospheric collection, transmutation (**Transmutation Reactor** with Field and Catalyst checks), liquid/gas **Deep-Core Extractor** probing, and approved synthesis chains across online workers with one-click cancellation. Choose **Pin lab goal** in the request screen to keep a target and quantity for this play session, open the target tab on a Drive or Chemical Processor to check next steps and leftovers, and click **Unpin goal** when finished. On any **Matter Drive**, click **Consolidate Cells** to pack scattered substances into partitioned Cells first and coalesce split stacks across all six bays. Use separate transport for physical items and ordinary fluids.

In **Request Batch**, open **Jobs** to see each order's number and completed batches. Scroll to the order and use the eject button on its row to cancel outstanding work. Batches already produced stay in storage or in the machine's output. A batch requested directly at a machine takes priority there. Terminal orders end when the server stops. After restarting, check your stock before placing the remaining order.

Open the **Synthesis Route Finder** from **Request Batch**, the Material Synthesizer recipe picker, the Analyzer's research families view, **Substance Details**, or an optional keybind (**Controls → ReMatter → Open Synthesis Route Finder**, unbound by default, supporting hover lookup over inventory slots and JEI/EMI). It excludes circular family and exact-multiple feedstocks, groups identical decomposition profiles, compares inventory-ready materials, single-item synergies, bulk/early feedstocks, Primal shortcuts, and automated/renewable chains (**Fastest**, **Auto**, and **Sources** tabs), and explains how to unlock locked targets without already holding the target item. Every item, fluid, machine, and substance row links directly to JEI or EMI (left-click for recipes, right-click for uses, middle-click to jump to a material's route, or `R` / `U` / `A` on hover). When opened from a networked machine or while carrying a linked **Wireless Matter Terminal**, **Start Job**, **Feed & Start**, and **Feed Sample** can start verified network jobs and atomically move clean, un-enchanted, undamaged allowlisted feedstocks from your main inventory into connected Decomposers.

![The Synthesis Route Finder planning Slimeball from inventory White Wool while excluding circular Slimeball and Slime Block feedstocks](https://raw.githubusercontent.com/LatroX-dev/ReMatter/9964621b6ec88b76bfbe885d8e3b5544a0304f01/artwork/listing/screenshots/synthesis-route-finder.jpg)

Stock views in the Terminal, Drive and Network Interface have a search field and **Solids**, **Liquids**, **Gases** and **Favorites** filters. Click a substance row to toggle its world-saved favorite mark (or Shift-click a badge in the Cell Filter and Level Emitter pickers to pin it to the top across all menus). Hover for exact quantities and details. Open the Terminal's **Monitor** tab to inspect live rolling net substance rates (`u/min`), machine target stock caps, **Matter Level Emitter** states and **Void Matter Cell** overflow coverage. A view lists up to 512 types, matches and favorites first. See [Cable and controller budgets](https://github.com/LatroX-dev/ReMatter/wiki/Cable-throughput) for the rate of each tier.

A **Pressurized Canister** holds up to **16,000 units** of a single liquid or gas substance (or `16` buckets of an ordinary fluid) without mixing both modes. Shift-click a liquid or gas row in the Terminal to fill a canister in your inventory, click the drain button next to the filters to return stored canisters to the network, click directly into **AE2 ME Terminals** and **Refined Storage Grids** to insert or extract stored matter, or right-click / sneak-right-click ReMatter machines, multiblock **Machine Ports**, fluid tanks, and **Mekanism** chemical tanks (and vice versa with Mekanism Gauge Droppers or Chemical Tanks on ReMatter machines). EMI and JEI also inspect the substance or fluid stored inside a filled canister. A **Configuration Card** can copy and stamp Cell Filter whitelists across Cells held in your offhand, docked in a Cell Transfer Station, or mounted in a Matter Drive's front bays. Holding a **Matter Wrench**, **Configuration Card**, or third-party `#c:wrenches` tool shows diagnostics or passes Shift+Right-Click cleanly through on non-ReMatter blocks so external mod wrenches work untouched.

See also [Matter Cable Relays and Reserves](https://github.com/LatroX-dev/ReMatter/wiki/Matter-Cable-Relays-and-Reserves) and [Chunkloading and Security](https://github.com/LatroX-dev/ReMatter/wiki/Chunkloading-and-Security).

Recipes for [Matter Cable](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#matter-cable), [Reinforced Matter Cable](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#reinforced-matter-cable), [Resonant Matter Cable](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#resonant-matter-cable), [Matter Cable Relay](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#matter-cable-relay), [Matter Terminal](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#matter-terminal).

Item and fluid automation cannot move Cells or upgrades. Owners can use buckets manually. Enable Automation only for trusted external connections. It does not share private menu access.

## AE2 and Refined Storage requests

Connect a **ReMatter Network Interface** to the material network and to the chosen external system. In its **Settings**, select the backend and turn **Automation** on. Then enable **Network jobs** on the powered workers that should accept requests. Hover each network symbol for its full label. Use a separate Interface for AE2 and Refined Storage when both share the same ReMatter installation.

The connected systems can request supported recipes from available workers. They still need the complete ingredients, power and output space. Substance transfers through it are limited to its owner. Every player who can use the connected AE2 or Refined Storage network can request its recipes, so keep that network private. AE2 and Refined Storage cables connect only to its **Automatic** and **Matter Network** faces, and AE2 cables placed against it by another player do not connect. The automatic alloy catalogue offers powder manufacture and ingot production. It omits reverse alloy grinding so that a request for powder does not depend on first making its own ingot. Reverse grinding remains usable in physical machines and manually encoded processing patterns.

If a recipe changes, outdated jobs return their inputs to the external network. If the external network does not confirm a delivery, the Interface stops it and keeps its resources. Press **Release** in **Settings** to receive them and confirm. Matter arrives as Recovered Matter, which you use on your Drive to store it again. Fluids go into the Interface's tank.

Recipe for [Network Interface](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#network-interface).

## Ownership, Security Modes and FTB Teams

Devices and Matter Cables default to **`Public`** so co-op players can share machines and networks immediately (including unowned or command-placed cables). Only the device owner (or a server operator) can change security between **`Public`**, **`Trusted`** (owner, live **FTB Teams** teammates, and `/rematter trust` friends), and **`Private`** (owner-only isolation from other players' networks). Configure your personal placement default with `/rematter security default public|trusted|private`, or use a **[Security Card](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#security-card)** on a single block or Sneak+Right-Click across an entire connected network.

Full details live in [Chunkloading and Security](https://github.com/LatroX-dev/ReMatter/wiki/Chunkloading-and-Security).

Use **Production settings** (or **Global Network Reserves** in the Matter Terminal) for stock targets and minimum floors: Matter processes count connected network stock across drives, while physical outputs count only the local output buffer. Set targets to a multiple of the complete batch yield; AE2 and RS stock remain outside this count.
