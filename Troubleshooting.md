# When a machine waits

Read the status and the displayed storage source before changing ingredients.

## Prepare the matrix first

For a single extraction, put the raw material in the left input and leave the other ingredient slots empty. For Matrix Blend, put Silith on the left and Argil in the middle. Alloy and ceramic mixtures use the [three-slot order](https://github.com/LatroX-dev/ReMatter/wiki/Powders-alloys-and-ceramic). Keep room for the entire output.

The Hand Preparator needs repeated **Crank** presses instead of FE. Rhedon, Virel and Lumin require the powered Material Preparator. No preparation machine needs a Cell or matter network. The Preparation Reactor also needs its complete casing structure.

## Choose a source

Insert a readable Cell in a Matter Drive and connect the Drive to the processors. A touching row is enough. Use Matter Cables to bridge gaps. Each Drive accepts up to six Cells.

## After changing a Cell

Changing a Drive's Cell, a Drive or the cables that connect your devices restarts an unfinished batch. The status explains the reason, for example **Storage changed · batch restarts**, and work continues by itself once the network is valid. Uncommitted inputs and FE are kept.

Press **Start** on the Decomposer. On the Synthesizer, open **Choose recipe** or **Recipe**, choose the product, confirm with **Use recipe** and press **Make 1**. For continuous production, enable **Loop**. Press it again to turn it off. If a pending job is paused, **Resume** continues the same order.

## Supply power

The Material Preparator, Sinter Furnace, and chemistry processors need FE from a Crystal Generator or another power source. Matter Cables forward FE that a generator, energy store, or external mod cable pushes into them; nothing can pull FE out through a Matter Cable. Hover the lightning symbol on a powered machine for its stored FE and buffer capacity (`up to 512,000 FE` compact with four Efficiency Upgrades, `up to 2,048,000 FE` industrial). Energy Reactors hold a `waiting_buffer_room` pause automatically if remaining buffer headroom is smaller than one tick's yield before debiting fuel or coolant.

## Add missing material

Compare needed and available quantities and phases. For a nine-nugget recipe, the machine waits until all nine nuggets are available.

For fluids, empty the Decomposer's item input and supply a complete fluid batch. The optional Analyzer needs a supported, unmodified sample and FE, but no storage.

## Inspect stored substances

Hover a substance badge or stock row for its full name, exact quantity, phase, type and stable ID. **Right-click** opens a read-only, scrollable view of its formula, defined phases and element counts. Mixtures show their defined simplified composition. Primal Matter remains separate and stays exclusively in Primal Cells.

With **JEI** (including JEI++), **SEMI (Seasonal EMI)**, or **EMI - Port Forward (PF-EMI)** installed, use their **Show recipes** / **Show uses** keys over any substance row or badge, or click the link icons inside substance details. Move focus out of a search field before pressing viewer hotkeys; left-click still toggles a stock favourite or Cell filter, and recipe viewing never unlocks research.

## Unknown substances

A row named **Unknown substance** with an ID and phase belongs to a substance whose definition is missing on this server, for example after a data pack was removed. The stock stays in its Cell but cannot be processed or sent to AE2 or Refined Storage until the definition returns.

## Make room

Cells have both a total capacity and a limit of 512 substance/phase pairs. Use or export stock to free space. Swapping to an empty Cell does not move the old Cell's contents into it.

Collect the Synthesizer's output, make room in its output chest, or drain its tank. Enable Automation for hoppers and pipes. A complete batch must fit. Different fluids cannot share a tank.

## Check a network or reactor

A network obeys **Public / Trusted / Private** security boundaries (`Private` or mismatched `Trusted` networks never bridge across foreign devices, cables, or Entangled Links — see [Chunkloading and Security](https://github.com/LatroX-dev/ReMatter/wiki/Chunkloading-and-Security)). Keep its route loaded using a **Spatial Anchor** or **Anchor Upgrade** (checking your server's chunk quota if an anchor reports **Chunk Limit Reached**), and check any inline **Matter Cable Relay** for Redstone gating, **Power Only** / **Matter Only** channel isolation, **One-Way Diode** orientation, or whitelist/blacklist filters.

A network supports up to `64` Drives; check [Cable throughput](https://github.com/LatroX-dev/ReMatter/wiki/Cable-throughput) for per-tier node caps (`256 / 384 / 512`). For Terminal **Request Batch** errors:
- **Requires Field / Requires Catalyst (Transmutation):** Ensure a formed **Transmutation Reactor** meets the process's Field requirement and holds a **Particle Resonator** or **Primal Matrix Core** catalyst if required.
- **Requires Probe Target (Deep-Core):** Place a **Deep-Core Extractor** directly over the matching stratum (deepslate/tuff/bedrock at `y ≤ 0`, 2+ deep water, nether lava, or End open void) in the required dimension.

Industrial chambers have width and depth 3–9. The Preparation Reactor needs at least a **3×4 or 4×3** footprint and a height of **5–9**. Reactors need a height of **4–9**. Use Casing for the edges and corners, and across the entire Reactor floor and roof. The front controller sits one block above the base, away from the edge columns. Use at least two Ports and connect their outward faces.

Once the chamber forms, a Port can connect from its outward face. Check its configured role if a Matter Cable or other connection fails.

Match the controller message to the fix.

- **Too short.** Raise the Preparator to at least five blocks, or Reactor to four.
- **Frame, wall or Port fault.** Complete the shell and provide two separate Ports away from its edges.
- **Missing or incomplete modules.** Fit at least one of every required module type.
- **Wrong module or position.** Each matching type can mount on the inside floor or directly under the roof. Click a support's top or bottom face. Keep the middle clear.
- **Blocked interior.** Remove unrelated blocks. Space between the installed floor and ceiling parts must be air.
- **Unloaded structure.** Keep the chamber loaded.
- **Chambers share a port.** Give each chamber its own Machine Ports. A port inside another player's chamber cannot be used.
- **Overlaps another player's chamber.** Build outside the space that another player's chamber already claims.

A larger shell without additional working parts does not work faster. Pause before rebuilding.

## Preserve unreadable contents

A Cell or machine that reports protected or unsupported data holds saved data that ReMatter cannot verify. ReMatter keeps that data unchanged and does not process it. Mine the machine to carry its data along, keep the item, and report it to the server maintainer. Do not discard it or craft with it.

An Analyzer may need a new scan after its sample or material profile changes. An old result cannot supply ingredients or grant a new recipe.
