# Choosing reactor hardware and upgrades

| Hardware | Chamber | Its job |
| --- | --- | --- |
| **Field Stabilizer** | Chemical / Decomposer / Synthesizer / Transmutation Reactors | Adds Field (`4` or `8` required for advanced procedures) |
| **Reaction Focus** | Chemical / Decomposer / Synthesizer Reactors | Adds `16,000 u` room for simultaneous recipe inputs |
| **Resonance Cutter** | Preparation Reactor | Adds capacity for grinding steps |
| **Confluence Basin** | Preparation Reactor | Adds capacity for mixing steps |
| **Phase Filter** | Preparation Reactor | Adds Precision (`1–4+`) for separation and finer preparation |
| **Particle Emitter** | Transmutation / Primal Reactors | Drives particle transmutation chains and singularity confinement |
| **Primal Condenser Core** | Primal Reactor | Collapses extreme FE + 3-phase matter into Primal Matter, or manifests elements |
| **Reactor Fuel Core** | Energy Reactor | Adds `+512M FE` internal buffer and `+1×` base generation per core |
| **Reactor Induction Coil** | Energy Reactor | Adds `+1,048,576 FE/t` output bandwidth and `+5%` fuel efficiency (up to `+25%`) |
| **Energy Matrix Cell** *(4 tiers)* | Energy Matrix | Adds `64M` to `32,768M FE` 64-bit vault storage per block |
| **Energy Matrix Provider** *(4 tiers)* | Energy Matrix | Adds `262,144` to `16,777,216 FE/t` shared transfer bandwidth per block |

In Chemical and Preparation hardware, the mounted crystal and icon tab reflect its catalyst: **Amber** for Cutters, Filters, and Basins, and **Violet** for Stabilizers and Foci. Endgame reactors add **Particle Resonators** / **Primal Matrix Cores** (installed as optional catalysts in the Transmutation Reactor or as core components in Primal machinery).

Hardware does not add another global Speed multiplier or an FE discount on processing reactors. Extra reaction room never multiplies recipe output. Controller UIs separate Field, Precision, process room, speed, efficiency, and active jobs clearly.

Minimum outer height is `4` for standard/Transmutation Reactors and `5` for Preparation, Energy, and Primal Reactors (`5×5×5` minimum footprint for Energy and Primal Reactors; `3×3×3` minimum for Energy Matrices). Additional height permits concurrent lanes up to `4` when **Parallel Upgrades** and sufficient hardware capacity are installed. Simultaneous Reactor inputs must fit its room, and preparation jobs need capacity for every step they use.

Every upgradable compact processor and industrial controller has dedicated **Speed**, **Efficiency**, and (on industrial processing controllers) **Parallel** slots alongside specialty slots (**Pressure Module** on the compact Synthesizer, **Enrichment Upgrade** on Decomposers, **Extraction Focus Upgrade** on Deep-Core Extractors, **Mass Compression Upgrade** on Primal Reactors, and **Anchor Upgrade** on machines/Links/Access Points).

Four Speed Upgrades give **10×** base work rate (`2× / 4× / 7× / 10×`) with `+25% FE` per unmatched Speed Upgrade. Each Efficiency Upgrade **doubles** the machine's internal FE buffer (up to `16×`), cancels one Speed Upgrade's `+25%` surcharge `1:1`, and saves **5% base FE** per excess Efficiency Upgrade (up to `20%` saved; policy ceiling `25%`). Three Parallel Upgrades permit up to four fully paid concurrent lanes when chamber height, room, and step capacity allow. All lanes share [one transfer budget](https://github.com/LatroX-dev/ReMatter/wiki/Cable-throughput).

## Read the work

Watch the mechanisms while a job runs. Jaws close around a Decomposer sample, the Analyzer scans with a ring, the Preparator presses or mixes, and the Synthesizer channels matter toward its product. The Chemical Processor exchanges liquid between its two columns; industrial fields spin continuously while modules pulse into the chamber, and Energy Reactors illuminate with `lightLevel = 12` while active.

A bench status lamp is dark when idle, uses the device colour while working, and breathes blue when a loaded job waits. Mechanisms ease smoothly into motion and to a stop; a short visual afterglow does not consume extra resources or indicate active production.
