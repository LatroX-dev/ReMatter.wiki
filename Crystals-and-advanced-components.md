# Crystals and advanced components

Colored Matrix Crystals identify machine families. Later machines, larger Cells and faster cables also need three sintered components, the **Diamond Lattice**, the **Ender Conductor** and the **Netherite Sheath**. All of them need the powered Material Preparator. The components also need the [Sinter Furnace](https://github.com/LatroX-dev/ReMatter/wiki/Powders-alloys-and-ceramic).

## Color a crystal

Mix one plain Matrix Crystal with one ingredient in a Preparator. Amber, Copper, Ice and Ember crystals can be made in the Hand Preparator. The other pigments require powered preparation.

| Ingredient | Crystal | Used in |
| --- | --- | --- |
| Gold Dust | Amber Matrix Crystal | Preparators and their modules |
| Copper Dust | Copper Matrix Crystal | Decomposer |
| Diamond Powder | Mint Matrix Crystal | Drive and Terminal |
| Emerald Dust | Leaf Matrix Crystal | Material Synthesizer |
| Silith | Ice Matrix Crystal | Analyzer |
| Redstone Dust | Ember Matrix Crystal | Sinter Furnace and generators |
| Lapis Lazuli Dust | Blue Matrix Crystal | Network Interface |
| Amethyst Dust | Violet Matrix Crystal | Reactors and their modules |

The Hand Preparator grinds gold and copper ingots. Gems need the powered Material Preparator. Dusts from other mods with the same common tag work as well.

Recipes for [Ice Matrix Crystal](https://github.com/LatroX-dev/ReMatter/wiki/Preparation-recipes#ice-matrix-crystal), [Ember Matrix Crystal](https://github.com/LatroX-dev/ReMatter/wiki/Preparation-recipes#ember-matrix-crystal), [Blue Matrix Crystal](https://github.com/LatroX-dev/ReMatter/wiki/Preparation-recipes#blue-matrix-crystal), [Violet Matrix Crystal](https://github.com/LatroX-dev/ReMatter/wiki/Preparation-recipes#violet-matrix-crystal).

## Grind the powders

Put the material in the Material Preparator's **left input** and leave the other inputs empty.

| Input | Output | Base cost |
| --- | --- | --- |
| Emerald | Emerald Dust | 4,000 FE, 20 seconds |
| Lapis Lazuli | Lapis Lazuli Dust | 4,000 FE, 20 seconds |
| Amethyst Shard | Amethyst Dust | 4,000 FE, 20 seconds |
| Diamond | Diamond Powder | 6,000 FE, 24 seconds |
| Ender Pearl | Ender Pearl Powder | 8,000 FE, 28 seconds |
| Netherite Ingot | Netherite Powder | 12,000 FE, 36 seconds |

## Mix the blends

Fill the three ingredient slots from left to right. Each batch makes one blend.

| Left input | Middle input | Right input | Output | Base cost |
| --- | --- | --- | --- | --- |
| 1 Diamond Powder | 2 Matrix Blend | 1 Gold Dust | Diamond Matrix Blend | 8,000 FE, 32 seconds |
| 1 Ender Pearl Powder | 2 Lumivex Powder | 1 Copper Dust | Ender Conductor Blend | 10,000 FE, 36 seconds |
| 1 Netherite Powder | 2 Rhevon Powder | 1 Virelite Powder | Netherite Sheath Blend | 14,000 FE, 44 seconds |

AE2's Ender Dust can replace the Ender Pearl Powder. Lumivex, Rhevon and Virelite Powder come from [Powders, alloys and ceramic](https://github.com/LatroX-dev/ReMatter/wiki/Powders-alloys-and-ceramic).

## Sinter the components

Put one blend in the Sinter Furnace's input.

| Blend | Component | Base cost | Used in |
| --- | --- | --- | --- |
| Diamond Matrix Blend | Diamond Lattice | 12,000 FE, 40 seconds | Analyzer, Chemical Processor, Network Interface, Preparation Reactor, Optical Circuits, upgrades, Cutters, Filters, Foci, 1M Cell |
| Ender Conductor Blend | Ender Conductor | 16,000 FE, 48 seconds | 256k and 1M Cells, Matter Terminal, Network Interface, Machine Ports, Reinforced Matter Cable |
| Netherite Sheath Blend | Netherite Sheath | 24,000 FE, 56 seconds | 1M Cell, Chemical Reactor, Resonant Matter Cable |

Inputs are consumed only when the complete output fits. The Lattice, Conductor and Sheath stay physical parts. They never enter a Cell as stored matter.

## Other machines

When installed, Ender IO's SAG Mill and Oritech's Pulverizer grind diamonds and netherite ingots into these powders, and Mekanism's Crusher grinds ender pearls. Oritech's Assembler mixes the three blends, and its Foundry turns two matching blends into two components. With Ender IO, nine Powdered Ender Pearl fragments replace one Ender Pearl Powder in the Material Preparator. Check EMI or JEI for the exact recipes and costs.
