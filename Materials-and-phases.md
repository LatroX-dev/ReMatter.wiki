# Materials and the matrix

The Decomposer recovers the supported constituents of its input. The Synthesizer uses stored ingredients to make an explicitly allowed material. Neither machine creates missing ingredients.

![The Decomposer shows the material recovered from diorite.](https://raw.githubusercontent.com/LatroX-dev/ReMatter/73ed686751ad63077a178b5c833605027f00c599/artwork/listing/screenshots/decomposing-diorite.jpg)

## Why a Crystal?

The Matrix Crystal is an artificial crystalline composite that serves as a reusable storage medium. It is inspired by selective binding in porous materials. Its ability to hold all ReMatter's supported substances and phases in a portable Cell is fictional.

An installed Crystal does not supply FE or change one element into another. The Cell's housing holds the reusable matrix. The Crystal is not consumed for each job. A loose crystal deliberately placed in an enabled generator is consumed instead. The Synthesizer also uses a reusable Crystal in its assembly mechanism.

The Hand Preparator extracts Silith from sand and Argil from clay. Mix these two fractions into Matrix Blend, then process the blend in a Preparator to form the artificial crystalline composite. Its controlled substance binding is the fictional part of ReMatter.

The sieve sorts grains. It does not remove impurities or make pure chemicals. No added water or fluid connection is needed. [Powered preparation](https://github.com/LatroX-dev/ReMatter/wiki/Material-preparation) supplies Rhedon, Virel and Lumin for larger matrix assemblies. These five fractions are crafted intermediates, not a collection of separate atom items.

## Stock is different from a recipe

A filled Cell contains substance quantities. It does not store a scanned item pattern or unlock a product.

The Synthesizer's product list (**2,363 reviewed material profiles**, **95 substances**, **983 explicit synthesis outputs**) shows explicitly approved recipes organized into six category tabs (**All**, **Metals**, **Crystals**, **Stone**, **Organic**, **Fluids**), plus a live **`In stock only`** filter that checks your entire connected Matter Network before narrowing results. Selecting a recipe only prepares a job; you still need the owner's research, every ingredient, enough FE, and output room. Analysis teaches a supported material family but never expands the synthesis allowlist.

When multiple mods provide equivalent ingots, dusts, or crystals sharing an explicit `synthesis_group` (such as copper ingots or salt), cross-mod output unification selects a single canonical output according to server priority while the Decomposer and Analyzer still accept every variant.

Frames, Control Circuits, Cells, and machines remain assembled items. Craft them in their fixed recipe layouts. Those assemblies use [powders, alloys and ceramics](https://github.com/LatroX-dev/ReMatter/wiki/Powders-alloys-and-ceramic) that you can carry as items.

## One batch is not always one item

Nine supported metal nuggets contain the same stored quantity as one ingot. The Decomposer waits for all nine. Synthesis produces all nine together.

The optional Analyzer can inspect one nugget. Its batch label describes all nine while keeping the sample. Powders and storage blocks can use other ratios, so check the displayed output count.

## Keep material identities and pricing conservative

Quartz crystals and ordinary silica are separate stocks. Diamond and graphite also remain distinct despite containing carbon. A similar formula does not grant a conversion.

Asymmetric **`synthesis_matter`** pricing lets profiles keep decomposition recovery (`matter`) strictly conservative while charging full worst-case synthesis inputs — unlocking Netherite ingots/blocks, packed and blue ice, **10 tech alloy families** (Brass, Invar, Electrum, Enderium, Soularium, Redstone Alloy, Refined Obsidian, Refined Glowstone, Fluix, and Energized Steel), and generator-safe fuels (`Coal`, `Charcoal`, `Graphite`, `Uraninite`) without opening dust, plate, gear, rod, or wire exploits.

By default, raw ores and ore blocks decompose conservatively, while upgrading or feeding leaching reagents scales ore yields deliberately up to **5×** — see [Ore enrichment and leaching](https://github.com/LatroX-dev/ReMatter/wiki/Ore-enrichment-and-leaching). If a recipe changes or disappears, existing stock is retained; choose another available recipe deliberately, and stored identities are never silently converted.
