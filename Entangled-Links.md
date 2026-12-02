# Link your networks locally and across dimensions

Place two **Entangled Links** (same-dimension short range) or two **Dimensional Entangled Links** (cross-dimension unlimited range) and connect their local sides to your Matter Cable networks. Hold an Entangled Link item or a **Configuration Card** and **Sneak + Right-Click the first Link, then Right-Click (or Sneak + Right-Click with a Link item) the second**. The on-screen message confirms selection and pairing.

## Basic Entangled Link

Recipe for [Entangled Link](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#entangled-link).

Both basic endpoints must have compatible ownership/security (`Public`, matching `Private` owner, or mutually `Trusted` team/list), sit in the **same dimension**, stay within **64 blocks**, and remain in already loaded chunks. They must refer to each other; the basic pair never loads chunks on its own.

A basic Entangled Link counts as **one Basic cable connection** with `128 u/t` matter work and `4,096 FE/t` native FE routing. Controller and source budgets still apply, and pairing creates no extra allowance per parallel lane or side.

## Dimensional Entangled Link

Recipe for [Dimensional Entangled Link](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#dimensional-entangled-link).

The **Dimensional Entangled Link** connects two of your Matter Cable networks across **unlimited distance and across any dimensions** (for example Overworld ↔ Nether ↔ End) at **Resonant** throughput (`8,192 u/t` matter work and `524,288 FE/t` native FE routing) with zero per-tick idle overhead.

Right-click a Dimensional Entangled Link to inspect its paired dimension and coordinates, assign a **Custom Name**, unpair endpoints, or install an **[Anchor Upgrade](https://github.com/LatroX-dev/ReMatter/wiki/Crafting-recipes#anchor-upgrade)** to keep its chunk loaded natively. If the far dimension's chunk is unloaded, your local base network keeps running safely and pauses only the remote bridge until the remote chunk loads again.
