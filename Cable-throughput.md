# One controller, one budget

| Cable tier | Ordinary matter work | Native FE routing limit | Max total nodes in subnet |
| --- | ---: | ---: | ---: |
| **Basic** (`Matter Cable`) | `128 u/t` | `4,096 FE/t` | `256` |
| **Reinforced** (`Reinforced Matter Cable`) | `1,024 u/t` | `65,536 FE/t` | `384` |
| **Resonant** (`Resonant Matter Cable`) | `8,192 u/t` | `524,288 FE/t` | `512` |

The **best usable route**, including its weakest cable, determines the tier. Direct contact counts as Basic. Equal parallel cables and extra ports do not add their rates together; upgrading the bottleneck cable tier lifts the whole route without changing yield, Field, Precision, or FE efficiency.

All active manual and native crafting jobs share the controller's matter budget. `1,000 u` in plus `1,000 u` out owes **2,000 u transfer work**. Progress pays this work tick by tick while the complete material change commits atomically. Waiting or failed batches do not leak matter.

No idle transfer credit is saved for future batches. Route changes take effect on remaining work immediately, and controllers display live effective transfer rates and cable-limited status.

## External FE interoperability and energized PCB glow

Matter Cables carry matter traffic and route FE pushed into them by ReMatter generators, Energy Matrices, Energy Cubes, **and external mod cables/power stores** (such as Mekanism Universal Cables, Powah, Flux Networks, or Oritech). Whenever powered by a live external FE buffer or active ReMatter transfer, the cable's outer PCB trace rails illuminate (`POWERED = true`), while idle empty `0 FE` probes remain dark.

Native FE input shares one best-route budget across ports up to the controller's shared ceiling of **`524,288 FE/t`** (Resonant). External mod cables pushed directly into ports remain bounded by that shared cap (`Endgame` power generators like the Energy Reactor and Energy Matrix provide dedicated `POWER_OUTPUT` ports and higher Matrix Provider transfer limits).

## Parallel cable separation, Relays and Security

- **Per-side cable disconnect:** Right-click (or Shift+Right-Click depending on wrench mode) a Matter Cable face with a **Matter Wrench** to disconnect individual sides so parallel cable lines can run side-by-side without merging.
- **Inline Relays:** Insert a [Matter Cable Relay](https://github.com/LatroX-dev/ReMatter/wiki/Matter-Cable-Relays-and-Reserves) anywhere along a run for axial external-FE interoperability, Redstone gating, Power/Matter channel separation, One-Way Diodes, substance filtering, and custom `FE/t` or `u/t` rate limits.
- **Security isolation:** Cables carry `Public` / `Trusted` / `Private` security ([Chunkloading and Security](https://github.com/LatroX-dev/ReMatter/wiki/Chunkloading-and-Security)). [Entangled Links](https://github.com/LatroX-dev/ReMatter/wiki/Entangled-Links) provide Basic `4,096 FE/t` same-dimension bridges (`64` blocks), while **Dimensional Entangled Links** bridge dimensions at full **Resonant** `8,192 u/t` / `524,288 FE/t` throughput.
