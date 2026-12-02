# Matter Cable Relays and Network Reserves

Inline **Matter Cable Relays** and **Global Network Reserves** give large facilities fine-grained routing control without sacrificing network performance or draining critical base stocks.

![Matter Cable Relays, Dimensional Entangled Link, Spatial Anchor, Wireless Access Point and energized vs unpowered split PCB Matter Cables](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/network-logistics-hub.jpg)

## Matter Cable Relay

Place a [Matter Cable Relay](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#matter-cable-relay) directly inline along a Matter Cable run — it auto-aligns to neighboring Matter Cables or external FE blocks and connects strictly on its **two axial front/back faces**, leaving all four side faces clear for Redstone dust, levers, repeaters, or a **Matter Level Emitter**.

![Matter Cable Relay UI showing One-Way Diode, Redstone control, channel modes, substance filters and rate caps](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/cable-relay-routing.jpg)

Right-click a Matter Cable Relay (or Sneak + Right-Click with a **Configuration Card** to copy settings) to configure:

- **Redstone Gate:** Choose **Always Open**, **Open on Signal** (active when powered by Redstone), or **Cut on Signal** (blocks transfer when powered). Relays fail safely closed when Redstone state cannot be evaluated on chunk boundary loads.
- **Direction & One-Way Diode:** Run **Bidirectional**, or switch to animated **One-Way Diode** (**Green Input → Red Output**) so FE flows strictly downstream and external energy conduits cannot backfeed. Rotate orientation anytime with a Matter Wrench.
- **Channel Isolation:** Choose **Power + Matter**, **Power Only (FE)** (shares FE across subnets while keeping Matter Drive inventories completely isolated), or **Matter Only** (shares Matter stock while blocking FE transfer). Relays also expose `Capabilities.Energy.BLOCK` axially for seamless interoperability with external mod cables, Energy Matrices (`AUTOMATIC` ports), and generators.
- **Aggregate State & Substance Filters:** Filter Matter transfers by **Solids**, **Liquids**, **Gases**, and up to an **8-slot Whitelist or Blacklist** of specific substances.
- **Per-Tick Throughput Caps:** Set explicit `FE/t` and `Matter (u/t)` caps shared across all controllers routing through that relay.

Like all ReMatter devices, Relays obey **Public / Trusted / Private** security modes and support **Custom Device Names** visible in the Matter Terminal.

## Global and Per-Machine Network Reserves

Automated chemical chains and Energy Reactors can consume huge volumes of Hydrogen, Oxygen, Sulfur, or Carbon. Protect essential base supplies at two levels:

![Global Network Stock Reserves panel in the Matter Terminal](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/network-reserves-ui.jpg)

1. **Global Network Reserves:** From the right rail of any [Matter Terminal](https://github.com/LatroX-dev/ReMatter/wiki/Matter-storage-and-automation), open **Network Reserves** to define global minimum stock floors per substance and phase (including **Primal Matter**). Owners and operators can edit reserves, while guests view them read-only.
2. **Per-Machine Reserves:** In any processor's or Energy Reactor's **Settings → Production** tab, set a local **Network reserve** floor. When both global and per-machine reserves exist for a substance, **the higher floor wins** — automation pauses cleanly once stock reaches that floor, while manual Pressurized Canister and Cell withdrawals remain unrestricted.

See [Cable throughput](https://github.com/LatroX-dev/ReMatter/wiki/Cable-throughput) for tier bandwidth caps and [Chunkloading and Security](https://github.com/LatroX-dev/ReMatter/wiki/Chunkloading-and-Security) for network access modes.
