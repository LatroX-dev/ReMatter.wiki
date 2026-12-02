# Chunkloading, Device Naming and Security

Keep multi-dimensional facilities active safely with native NeoForge chunkloading, cross-dimension custom device labels, and flexible multiplayer access controls.

![Spatial Anchor 5×5 clickable chunk coverage map and per-player chunk quota](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/spatial-anchor-map.jpg)

## Native Chunkloading

Built on NeoForge's `TicketController` with configurable server quotas and optional online-only limits (`rematter-chunkloading.toml`, default `16` chunks per player), ReMatter offers two chunkloading options:

- **[Spatial Anchor](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#spatial-anchor):** Standalone FE-powered chunkloader featuring an interactive clickable **5×5 chunk coverage map** with quick **1×1** (`16 FE/t`), **3×3** (`144 FE/t`), and **5×5** (`400 FE/t`) presets or arbitrary custom chunk selections (`16 FE/t` per anchored chunk; center chunk stays locked), Redstone gating (**Ignored**, **High**, **Low**), live server quota readout, and automatic owner-login reactivation.
- **[Anchor Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#anchor-upgrade):** Install inside any upgradable machine's **Upgrades** tab (or Sneak + Right-Click), a **Dimensional Entangled Link**, or a powered **Wireless Access Point** (`+16 FE/t` upkeep) to load its `1×1` chunk (or the `1–4` chunks spanned by a formed industrial multiblock) without placing a separate block.

## Custom Device Names

Rename any machine (in **Settings → Access**), **Matter Cable Relay**, **Dimensional Entangled Link**, **Wireless Access Point**, or **Spatial Anchor** — either directly inside its UI or in a vanilla **Anvil**. Custom names appear alongside dimension tags (`Overworld`, `The Nether`, `The End`) inside **Matter Terminal → Devices** so you can search and monitor multi-dimensional equipment instantly, and names are preserved when dismantling or relocating devices with a **Matter Wrench**.

## Security Modes, Security Card and FTB Teams

Every ReMatter machine, Energy Cube, Cell Transfer Station, Wireless Access Point, Matter Level Emitter, Matter Cable Relay, Spatial Anchor, Entangled Link, Dimensional Entangled Link, and Matter Cable supports three security levels:

- **`Public`** *(default)*: Co-op players can open menus, configure, connect cables/networks, and wrench or break devices immediately; only the owner (or a server operator) can alter security mode. Unowned or command-placed (`/setblock` / WorldEdit) cables also operate in `Public` mode.
- **`Trusted`**: Shared with the owner, live **FTB Teams** teammates, and players added via `/rematter trust` — enabling shared coop Matter/FE cable networks and paired Entangled Links.
- **`Private`**: Strictly restricted to the owner (and server operators); foreign cables, FE routing, networks, Entangled Links, Wrench diagnostics, and Jade details are blocked automatically.

Hold a **[Security Card](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#security-card)** (matching the Configuration Card with live emerald/amber/rose LED status) to manage permissions rapidly:

- **Right-Click air** (or **Sneak + Right-Click air**) to cycle the card's active mode (`Public` / `Trusted` / `Private`).
- **Right-Click** any owned device or formed Machine Port to stamp that single device.
- **Sneak + Right-Click** any owned device, Machine Port, or Matter Cable to apply the mode across your entire connected loaded network in one sweep (leaving other players' devices untouched).

The **Configuration Card** stays strictly technical (ports, Redstone, targets, filters, and Entangled Links) and never overwrites security settings.

### Player Commands (no operator required)

- `/rematter trust add <player> | remove <player> | list | clear` — manages your persistent Overworld-saved trusted player list alongside optional FTB Teams membership.
- `/rematter security default [public|trusted|private]` — sets your personal default security mode whenever you place new ReMatter devices or cables (world default remains `Public`).
