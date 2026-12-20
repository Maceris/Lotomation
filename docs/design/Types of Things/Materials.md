---
status: idea
---

# Materials

The substances the game is made of: what the world holds, what the factory makes from it, and the shapes each one comes in (blocks, items, fluids). A brainstorm to workshop, not a final list. Nothing here is decided.

Related: [Resource Gathering](../Prior%20Art/Resource%20Gathering.md) (no ores, bulk matter, depth bands), [Tiers](../Gameplay/Tiers.md) (axes and principles), [Tech Branch](../Gameplay/Tech%20Branch.md) (signature materials per tier), [Magic Branch](../Gameplay/Magic%20Branch.md) (essences), [Side Branches](../Gameplay/Side%20Branches.md), [Machines](Machines.md), [Tools](Tools.md#materials) (material properties), [Inventories](Inventories.md), [GregTech New Horizons](../Prior%20Art/GregTech%20New%20Horizons.md).

---

# Principles

Most of these come from the other docs; they are collected here because every list below should be checked against them.

1. **No ores, only composition.** Rock is bulk matter with a composition. Metals and minerals are *fractions* separated out of it, not blocks found in veins ([Resource Gathering](../Prior%20Art/Resource%20Gathering.md) suggestions 1 to 3).
2. **Depth and biome decide composition**, not patches. Deeper bands hold heavier, rarer and hotter things, so the factory grows down, not out.
3. **Each material should matter** ([Tiers](../Gameplay/Tiers.md#principles-that-come-out-of-this) principle 9). A material earns its place with a distinct job: conduct, resist heat, resist acid, shield radiation, catalyze, insulate, carry essence. If two materials share one job at one tier, merge them or give one a different job.
4. **Everything is renewable** ([Design Pillars](../Design%20Pillars.md)). Every material in the lists has at least one infinite source by the tier after it appears.
5. **Byproducts are materials too.** Slag, tailings, brine and Null all have a use or a sink, so closed loops are the efficient play.
6. **A substance is separate from its form.** Copper is one material; copper dust, ingot, plate, wire, molten copper and a block of copper are forms of it. Properties live on the material, so a form never needs its own stats ([Tools](Tools.md#properties) principle 4).
7. **Fewer forms than GregTech.** GTNH has around 30 item forms per metal, and much of its length is crafting between them. Each form should exist because a machine or recipe needs that shape, not for completeness.
8. **Tech and magic read the same materials.** A rock has a matter composition *and* an essence composition ([Magic Branch](../Gameplay/Magic%20Branch.md#essences)), so one crushed-stone stream feeds both tracks.

---

# Substance and Form

## How it maps to data

The content already splits this way: `data/materials/*.kvt` holds substances with tags and a parent (`bronze` has `parent: metal`, `metal` has `conductive` and `solid`), and `data/blocks/*.kvt` holds blocks that are made of them. A proposal for growing that:

- **Material**: an id, a parent category (stone, metal, glass, wood, polymer, ceramic, chemical, fuel, essence...), tags, the shared properties from [Tools](Tools.md#properties) (hardness, toughness, weight, heat resistance, conductivity, corrosion resistance, radiation shielding, essence capacity), a melting and boiling point, a **matter composition** (for anything that can be separated) and an **essence composition**.
- **Form**: a shape a material can take, with which machine makes it and how much material it holds.
- **Which forms a material gets** comes from its category plus flags, like GregTech's generation flags, so most of the item list is generated, not hand-written.

## States

Every material has a state at room temperature, and some change state in machines:

| State | Moved as | Examples | Notes |
| --- | --- | --- | --- |
| **Solid** | Blocks in the world, items in pipes | Stone, ingots, planks | The default |
| **Granular** | Items (or blocks that fall) | Gravel, sand, dust, crushed rock | What separation works on |
| **Liquid** | Fluids in pipes, ml | Water, oil, acids | |
| **Molten** | Hot fluids, special pipes | Molten iron, magma, molten salt | Needs heat-rated pipes and tanks; cools into a solid if it stops |
| **Slurry** | Fluids | Washed ore slurry, cement slurry, culture broth | Solids carried in a liquid, for washing and leaching lines |
| **Gas** | Fluids in pipes | Steam, oxygen, natural gas, chlorine | Some need pressure to store |
| **Plasma** | Fluids in powered conduits | Fusion plasma | Containment, lost if power fails (never the machine) |
| **Essence** | Fluids in pipes | Fire, Steam, Null... | 44 fluid keys ([Magic Branch](../Gameplay/Magic%20Branch.md#essences)) |
| **Field** | Not moved | Aura, ley lines, starlight | World state that machines read |

## Block forms

| Form | Example | Purpose |
| --- | --- | --- |
| **Natural** | Granite, clay, peat, oak log | What the world is made of; bulk matter for separation |
| **Loose** | Gravel, sand, crushed granite | Falls; the input to sifting and washing |
| **Building** | Granite bricks, polished granite, tiles, planks, slabs, stairs | [Building and Decoration](#building-and-decoration) |
| **Storage** | Block of copper | Bulk storage: 1 m^3 of a material, 1,000 ingots ([Units](#units)) |
| **Functional** | Firebrick, cleanroom panel, lead shielding, ward stone, coil block | Blocks whose material is part of a machine or room rule |
| **Fluid** | Water, oil, lava, molten metal spill | Source fluids in the world; spills from the player |

## Item forms

A trimmed set. Each line is a shape that some machine needs.

| Family           | Forms                                                                                  | Made by                                             | Needed for                                                 |
| ---------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------------- |
| **Bulk**         | Crushed rock, gravel, sand, dust                                                       | Quern, macerator, crusher                           | Everything that separates                                  |
| **Fraction**     | Concentrate (a sorted mineral, like "cassiterite"), purified concentrate               | Sieve, washer, separators                           | Smelting, leaching                                         |
| **Metal**        | Dust, ingot, plate, rod, wire, gear                                                    | Furnace, smeltery and molds, forge hammer, wiremill | Most machine recipes                                       |
| **Metal, later** | Foil, fine wire, dense plate, spring, casing                                           | Precision Age machines                              | Electronics, high-grade machines                           |
| **Cable**        | Wire plus insulation, one per [power grade](../Gameplay/Tech%20Branch.md#power-grades) | Wiremill                                            | Power networks                                             |
| **Crystal**      | Raw crystal, cut gem, lens, boule, wafer                                               | Lens grinder, crystal puller, wafer saw             | Optics, electronics, magic                                 |
| **Ceramic**      | Unfired (green) shape, fired shape                                                     | Kiln, sintering kiln                                | Refractories, insulators                                   |
| **Organic**      | Log, plank, stick, fiber, pulp, sheet (paper, leather)                                 | Workbench, saw, press                               | Early crafting, magic, biology                             |
| **Container**    | Bucket, bottle, cell, essence jar                                                      | Various                                             | Carrying fluids ([Inventories](Inventories.md#containers)) |

A form of a material is one item with a material component (a plate made of copper), not one item per material (copper plate, steel plate...). A new material then gets every form it qualifies for automatically, including materials from mods, and it matches the [Tools](Tools.md#materials) property table.

## Units

Amounts are literal volumes, so converting between forms is lossless and the numbers mean something physical.

- **An ingot is 1 L** (1,000 ml, a 10 cm cube). Dust, ingot and plate are 1 L each; smaller and larger parts are fractions or multiples (a rod or wire might be 500 ml, a gear 4 L). Exact part sizes are for balancing later.
- **Molten metal is the same volume**: 1,000 ml of molten copper casts one copper ingot. Molten metal casts straight into molds; there are no hot ingots or cooling step.
- **A storage block is 1 m^3**, the size of a block: 1,000 ingots, or 1,000,000 ml. That also matches the 1 m^3 bucket ([Machines](Machines.md#what-this-asks-of-inventories)), so a bucket of molten metal casts exactly one block.

So a storage block is real **bulk storage**, not cheap decoration: it takes a thousand ingots to make one. Decoration uses separate cheap blocks that are only plated or painted with a metal ([Families](#families)). Storage blocks can also go into recipes directly, which lets late recipes reach very large amounts without huge item counts.

---

# The Ground: Bulk Matter

Everything solid begins as a natural block. A rock's job is its composition, and its looks give the [Building](#building-and-decoration) palette. Hand-gathering is a Stone and Bronze Age bootstrap; from the Steam Age, bores yield a depth band's composition forever without touching blocks ([Machines](Machines.md#3-clockwork-steam-age-and-runecraft)).

## Depth bands

A sketch; depths are placeholders. Each band adds new fractions and new rock to build with, and needs better drill heads (hardness, then heat resistance) to reach.

| Band | Working name | Rocks | What's new there | Gate |
| --- | --- | --- | --- | --- |
| Surface | **Soil** | Dirt, loam, clay, sand, gravel, peat, snow and ice | Hand-gathered starters: flint, clay, river gravel with tin and copper grains, bog iron | Hands, wood tools |
| Shallow | **Sediment** | Limestone, sandstone, shale, chalk, coal seams (lignite), evaporites | Lime, salt, coal, oil shale, the first copper and iron fractions | Stone, bronze |
| Middle | **Crust** | Granite, basalt, andesite, slate, marble, quartzite, bituminous coal | Most common metals: iron, copper, tin, lead, zinc, aluminum minerals | Bronze, steel |
| Deep | **Root** | Gneiss, schist, gabbro, pegmatite, anthracite, graphite | Rarer metals: tungsten, nickel, chromium, lithium, rare earths, uranium | Steel, Heat Age heads |
| Hot | **Mantle** | Peridotite, kimberlite, magma pockets | Platinum group, diamond, very dense matter; heat as a resource | Heat-rated heads, coolant |
| Post-game | **Abyss** | Strange rock that shouldn't exist | Exotic fractions, Null-touched stone, swarm-era relics | Paradox-era drilling |

Coal is a nice small example of the band idea: **lignite** in Sediment, **bituminous** in Crust, **anthracite** and then **graphite** in Root, each a better fuel or a new use.

## Biome rocks and soils

Some compositions come from climate and place, not depth. Each gives a reason to set up a bore somewhere specific without making the base sprawl.

A rock can be carried anywhere and used in any machine. A machine working a rock where that rock forms naturally gets a sizable bonus, which rewards an outpost there (logistics, and a reason to build and decorate in that biome) without making it mandatory.

| Rock or soil | Where | Rich in |
| --- | --- | --- |
| **Laterite** | Hot, wet biomes | Aluminum (bauxite), iron, nickel |
| **Evaporite** (salt flats) | Deserts, dry lake beds | Salt, potash, gypsum, borax, lithium brine |
| **Volcanic rock**, pumice, obsidian | Volcanic areas | Sulfur, glass-forming silica, Fire essence |
| **Black sand** | Beaches, river mouths | Magnetite, ilmenite (titanium), zircon, monazite (rare earths, thorium) |
| **Bog** (peat, bog iron) | Wetlands | Early iron, peat fuel, Wood and Water essence |
| **Ironstone** (banded) | Old plains and cliffs | Iron, chert |
| **Seabed mud** | Ocean floor | Manganese nodules, cobalt, salt water |
| **Ice and snow** | Cold biomes, peaks | Fresh water, Water, Order and Light essence |

## Rock compositions

Examples of what each rock separates into, rough and rounded. Real geology is a good guide for flavor; the numbers are for balancing later.

| Rock | Band | Matter composition (sketch) | Essence (sketch) |
| --- | --- | --- | --- |
| Limestone | Sediment | Calcite (lime), dolomite (magnesium), clay, fossils | Earth, Order |
| Sandstone | Sediment | Quartz sand, iron oxide, feldspar | Earth, Air |
| Shale | Sediment | Clay, oil (kerogen), pyrite (iron, sulfur), traces of uranium and vanadium | Earth, Dark |
| Granite | Crust | Quartz, feldspar (aluminum, potassium), mica, traces of tin, tungsten, uranium | Earth, Fire |
| Basalt | Crust | Iron and magnesium silicates, ilmenite (titanium), copper traces | Earth, Fire |
| Slate | Crust | Clay minerals, graphite traces | Earth, Order |
| Marble | Crust | Calcite, dolomite | Earth, Light |
| Quartzite | Crust | Almost pure quartz, gold traces in veins | Light, Order |
| Pegmatite | Root | Spodumene (lithium), beryl, tantalum, tin, big crystals | Order, Light |
| Gabbro | Root | Chromite, nickel and copper sulfides | Metal, Earth |
| Peridotite | Mantle | Olivine (magnesium), chromium, nickel, platinum group | Earth, Fire |
| Kimberlite | Mantle | Diamond, garnet, olivine | Order, Light |

## Separation

Fractions come out of bulk matter in steps, and each tier unlocks a new **kind** of separation that pulls out fractions the old ones couldn't ([Tiers](../Gameplay/Tiers.md#axes-of-progression), Separation axis). The same rock gets richer as the factory gets smarter, instead of the player needing new rock.

| Step | Tier | Pulls out |
| --- | --- | --- |
| Crush and sift | T1 to T2 | Coarse fractions: gravel, sand, clay, heavy grains (tin, gold) |
| Wash (gravity) | T3 | Dense minerals from light ones; purified concentrates |
| Magnetic separation | T4 | Magnetite, ilmenite, iron-bearing fractions |
| Froth flotation | T5 | Sulfide minerals: copper, lead, zinc, nickel, molybdenum |
| Leaching (acid, alkali, bacteria) | T5 | Aluminum (Bayer process), uranium, copper from low grades; bioleaching on the Biology side |
| Electrolysis | T4 to T5 | Aluminum, magnesium, sodium, chlorine, hydrogen |
| Chemical routes (chlorination, solvent extraction) | T6 to T8 | Titanium, zirconium, rare earths one by one |
| Isotope separation | T8 | Uranium-235, deuterium, lithium-6 |
| Transmutation | C2 | Anything, from power and patterns |

On the magic side, the same crushed stream goes into essence extraction ([Magic Branch](../Gameplay/Magic%20Branch.md#essence-extraction)).

## Mineral fractions

The intermediate between rock and element. Fractions use real mineral names: they teach a little real geology and chemistry, and they make byproducts obvious (chalcopyrite is copper *and* iron *and* sulfur). Real processes go in where they make good gameplay; fun wins over realism when the two disagree.

| Fraction | Gives | Byproducts | First separated |
| --- | --- | --- | --- |
| Native copper, malachite | Copper | | T1 to T2 (hand) |
| Cassiterite | Tin | | T2 (sift, wash) |
| Hematite, magnetite, bog iron | Iron | Silica | T2 to T3 |
| Chalcopyrite | Copper | Iron, sulfur, gold traces | T5 (flotation) |
| Galena | Lead | Silver, sulfur | T3 to T5 |
| Smithsonite (calamine) | Zinc | Iron | T3 (wash) |
| Sphalerite | Zinc | Cadmium, gallium, sulfur | T5 |
| Pyrite | Sulfur, iron | | T3 |
| Cinnabar | Mercury | Sulfur | T4 |
| Bauxite | Aluminum (alumina) | Red mud (iron, titanium, gallium) | T5 |
| Ilmenite, rutile | Titanium | Iron | T6 |
| Chromite | Chromium | Iron | T6 |
| Pentlandite | Nickel | Cobalt, platinum traces | T5 to T6 |
| Wolframite, scheelite | Tungsten | Manganese, calcium | T6 |
| Molybdenite | Molybdenum | Rhenium | T6 |
| Spodumene, lithium brine | Lithium | | T6 to T8 |
| Beryl | Beryllium | Emerald (gem) | T8 |
| Zircon | Zirconium | Hafnium | T8 |
| Monazite, bastnasite | Rare earths (neodymium, cerium...) | Thorium | T9 |
| Uraninite | Uranium | Radium, lead | T8 |
| Fluorite | Fluorine | Calcium | T7 to T8 |
| Apatite | Phosphorus | Calcium | T5 (fertilizer, dopant) |
| Gypsum, halite, sylvite, borax | Plaster, salt, potash, boron | | T2 to T5 |
| Native gold | Gold | Silver | T2 (panning) to T7 |
| Platinum group nuggets | Platinum, palladium, iridium, osmium | | T6 to T9 |
| Graphite | Carbon | | T4 to T8 |
| Quartz | Silica | | T1 |
| Diamond | Carbon | | T6 |

---

# Metals and Alloys

Each metal is listed with the one job that earns it a place. "Tier" is where it first matters.

## Pure metals

| Metal | Tier | Its job | Also |
| --- | --- | --- | --- |
| **Copper** | T2 | Conductivity: the first wire, pipes, heat exchangers | Bronze, brass, alloys |
| **Tin** | T2 | Alloying (bronze), solder, plating cans and containers | Low melting point: an easy first casting metal |
| **Lead** | T3 | Radiation shielding, batteries, dense weights, acid-proof linings before stainless steel (the lead chamber process) | Too soft for tools ([Tools](Tools.md#what-can-be-used)) |
| **Iron** | T3 | Bulk structure, the base for steel | Magnetic separation target; magnets |
| **Zinc** | T3 to T4 | Brass (from calamine, as brass was made before metallic zinc), then galvanizing and batteries | |
| **Nickel** | T5 | Corrosion and heat alloys (stainless, nichrome, superalloys) | Plating |
| **Silver** | T4 | Best conductor: contacts, solder, mirrors | Light essence, warding |
| **Aluminum** | T5 | Light structure, cheap high-grade cable | Needs electrolysis: a power-hungry metal |
| **Chromium** | T6 | Stainless steel, chrome plating | |
| **Titanium** | T6 | Strength and heat at low weight; corrosion-proof | Hard to refine: a T6 chemistry chain |
| **Tungsten** | T6 | Highest melting point: coils, drill heads at depth | Dense, hard |
| **Molybdenum**, **vanadium**, **cobalt** | T6 | Alloying elements for tool steels and superalloys; molybdenum also makes heating elements | Could be one "alloying metals" group to cut count |
| **Gold** | T7 | Bonding wire, contacts that never corrode | Essence capacity (magic) |
| **Platinum**, **palladium** | T6 to T7 | Catalysts (reforming, nitric acid, fuel cells); earlier cracking uses cheaper catalysts | Catalyst slot, rarely consumed |
| **Gallium** | T7 | Semiconductors (gallium arsenide), LEDs | A byproduct of aluminum and zinc |
| **Zirconium** | T8 | Fuel rod cladding (transparent to neutrons) | |
| **Uranium**, **thorium** | T8 | Fission fuel | Radioactive: placement rules |
| **Beryllium** | T8 | Neutron reflector, light and stiff | |
| **Lithium** | T6 to T11 | Batteries, then tritium breeding | |
| **Neodymium** (rare earths) | T9 | Strong magnets for motors, generators, separators | |
| **Niobium** | T11 | Superconductors (niobium-titanium) | |
| **Iridium**, **osmium** | T9 to C1 | Densest metals, end-game wear parts | |

## Alloys

| Alloy | From | Tier | Its job |
| --- | --- | --- | --- |
| **Bronze** | Copper + tin | T2 | First tough metal: tools, low-pressure boilers, early machines |
| **Brass** | Copper + calamine, then copper + zinc | T3 | Steam fittings, valves, gears that don't spark; clockwork look |
| **Steel** | Iron + carbon (coke) | T3 | High-pressure steam, structure, the workhorse metal |
| **Galvanized steel** | Steel + zinc coating | T4 | Outdoor and wet machines, pipes |
| **Solder** | Tin + lead (later tin + silver) | T4 | Circuit boards |
| **Cupronickel** | Copper + nickel | T5 | Sea-water pipes, resistors |
| **Invar** | Iron + nickel | T5 | Doesn't expand with heat: precision parts |
| **Stainless steel** | Steel + chromium + nickel | T6 | Acid-proof tanks and pipes for chemistry |
| **Nichrome**, **kanthal** | Nickel + chromium; iron + chromium + aluminum | T6 | Heat Age coils |
| **Tool steel** | Steel + tungsten, molybdenum, vanadium | T6 | Drill heads, saw blades |
| **Tungsten carbide** | Tungsten + carbon | T6 to T7 | Hardest practical drill and cutting heads |
| **Superalloy** | Nickel + cobalt + chromium + rhenium | T10 | Rocket engines, turbines |
| **Niobium-titanium** | Niobium + titanium | T11 | Superconducting coils |
| **Electrum** | Gold + silver | T4 (magic) | A cheap essence conductor |

## The coil ladder

The Heat Age makes coil material a stat ([Tiers](../Gameplay/Tiers.md#axes-of-progression), Heat axis). Before it, the Steam Age blast furnace makes steel with firebrick and coke alone.

The temperatures are close to what real heating elements can run at. Burning fuel already reaches about 1,900 K, which is how a blast furnace melts iron, so coils don't win on heat at first. They win by being exact and clean, and by working in vacuum or argon, which reactive metals like titanium need. Each step lets new materials melt or sinter:

| Coil | Max heat (rough) | Unlocks |
| --- | --- | --- |
| Nichrome | 1,450 K | Heat-treating steel into tool steel, firing porcelain |
| Kanthal | 1,650 K | Sintering metal powders, the start of the tungsten route |
| Silicon carbide | 1,900 K | Melting nickel, stainless steel and alloy steels |
| Molybdenum disilicide | 2,100 K | Melting titanium (1,940 K) and platinum; sintering alumina and zirconia |
| Tungsten (in vacuum or argon) | 3,000 K | Growing sapphire, sintering tungsten carbide, vacuum-melting superalloys |
| Fire-infused coil (magic) | Matches one step up | The magic route ([Infusion](../Gameplay/Magic%20Branch.md#enchantment-and-infusion)) |
| Superconducting field coils | Plasma | Fusion (T11) |

No coil melts tungsten itself (3,695 K). As in real life, tungsten parts are pressed from powder and sintered, and melting it takes an arc or plasma.

## The cable ladder

One cable material per [power grade](../Gameplay/Tech%20Branch.md#power-grades) group, so the grade is visible in what the wire is made of. Insulation follows the polymers: none, then rubber, then plastic, then PTFE. G0 (Drip) is steam power, which travels in pipes, so cables start at G1.

| Grades | Conductor | Insulation |
| --- | --- | --- |
| G1 | Tin, then copper | None, then rubber |
| G2 | Copper, annealed copper | Rubber |
| G3 | Aluminum | Plastic (PVC) |
| G4 | Gold or silver | Plastic |
| G5 to G6 | Platinum or a copper alloy | PTFE |
| G7 to G8 | Superconductor, cooled | Cryogenic jacket |
| Magic | Glimmersteel wire: carries essence and power together | |

---

# Stone, Ceramics, Glass and Carbon

The non-metal solids: what furnaces are lined with, what light passes through, and what electronics are made of.

| Material | From | Tier | Job |
| --- | --- | --- | --- |
| **Flint** | Chalk and gravel (hand) | T1 | First tools and fire starters |
| **Clay**, **brick**, **terracotta** | Clay, kiln | T1 | First building block, kiln and furnace walls, molds |
| **Firebrick** (refractory) | Fireclay, kiln | T3 | Coke oven and blast furnace linings |
| **Lime** (quicklime, slaked lime) | Limestone, kiln | T2 to T3 | Mortar, glass, steel flux, water treatment |
| **Mortar**, **cement**, **concrete** | Lime, clay, sand, gravel | T2 to T4 | Building; Construction branch |
| **Plaster** | Gypsum | T2 | Molds, walls, decoration |
| **Glass** | Sand + soda ash + lime | T2 to T3 | Windows, tanks you can see into, bottles |
| **Borosilicate glass** | Glass + borax | T5 | Lab glassware, chemistry tanks, heat-proof windows |
| **Fused quartz** | Pure quartz | T7 | Crucibles for silicon, optics, UV lamps |
| **Porcelain** | Kaolin clay, high fire | T4 | Insulators on power lines |
| **Alumina**, **zirconia** ceramics | Bauxite and zircon fractions, sintering | T6 | Heat and wear parts, insulators |
| **Silicon carbide** | Sand + carbon, electric furnace | T6 | Abrasive for saws and grinders, heating elements |
| **Molybdenum disilicide** | Molybdenum + silicon | T6 | The hottest heating elements that work in air |
| **Silicon** (metallurgical, then electronic grade) | Quartz + carbon, then purified | T5 to T7 | Alloys, then wafers |
| **Sapphire** | Alumina, crystal grown | T7 | Lenses, wafers, windows |
| **Charcoal** | Wood, kiln | T1 | Fuel, filter carbon |
| **Coke** | Coal, coke oven | T3 | Steel (carbon source), hot fuel |
| **Graphite** | Deep bands, or from petroleum coke | T4 to T8 | Electrodes, crucibles, lubricant, reactor moderator |
| **Activated carbon** | Charcoal + steam | T5 | Filters (cleanroom, water) |
| **Diamond** (natural, then synthetic) | Kimberlite, then pressure | T6 to T7 | Drill heads, cutting, heat spreaders |
| **Carbon fiber** | Polymer fiber, carbonized | T10 | Rocket structure |
| **Aerogel** | Silica gel, dried | T10 | Insulation for cryogenics and launches |
| **Rock wool**, **fiberglass** | Slag or basalt, glass | T5 | Heat insulation, cleanroom walls |

---

# Organics and Biology

What grows. The Arrival premise means the player starts with organic matter only, so organics are the first materials and stay important through the Biology branch ([Side Branches](../Gameplay/Side%20Branches.md#biology)). Every organic is renewable by growing it.

| Material | From | Tier | Job |
| --- | --- | --- | --- |
| **Wood** (per species) | Trees | T1 | Planks, sticks, tool handles, charcoal, building |
| **Plant fiber**, **cordage** | Grass, reeds, flax | T1 | Bindings, early rope, cloth |
| **Bark**, **tannin** | Logs | T1 to T2 | Tanning, dyes |
| **Hide**, **leather** | Animals, drying rack | T1 | Bags, straps, armor lining |
| **Sap**, **resin**, **latex** | Trees, extractor | T2 | Rubber, glue, varnish. Macerating wood gives sticky resin; an extractor on resin gives 2 rubber, smelting gives 1 |
| **Rubber** | Latex or resin, then synthetic | T2 to T5 | Seals, insulation, drive belts, tires |
| **Wax** (bee, plant) | Hives, plants | T1 to T2 | Candles (magic), sealing, casting molds |
| **Plant oil** | Seeds, press | T2 | Lubricant, lamp fuel, biodiesel, bioplastics |
| **Sugar**, **starch** | Crops | T2 | Fermentation feedstock |
| **Pulp**, **paper** | Wood | T2 to T4 | Spell card blanks, circuit board base (phenolic), filters |
| **Bone**, **shell** | Animals, sea | T1 | Calcium, bone meal fertilizer |
| **Glow fungi** | Caves, gardens | T1 | Glow baskets, light, Light essence |
| **Peat**, **compost**, **biomass** | Bogs, organic waste | T1 to T2 | Fuel, soil, biogas |
| **Fertilizer** | Compost, then ammonia and phosphate | T2 to T5 | Faster crops |
| **Algae** | Water tanks in light | T4 | Biofuel, oxygen, food |
| **Yeast**, **bacteria cultures** | Found in soil, bred | T2 to T5 | Fermentation (ethanol), biogas, **bioleaching** (Catalyst slot) |
| **Enzymes** | Cultures | T5 | Faster bio processes, bio-catalysts |
| **Silk** (spider, worm), **biopolymers** | Bred creatures, cultures | T6 to T10 | Strong fiber, alternate to aramid |
| **Food**, **medicine** | Farms, labs | T2 to C3 | Arrival systems for Exodus (the Biology requirement) |
| **Grown organic parts** | Vitality Womb (M11) | M11 to C3 | Organic machinery: membranes, muscle actuators, living circuits |

**Spoilage**: used lightly, only in a few specific processes where freshness makes a good logistics problem (as on Factorio's Gleba), not as a general rule for organics. The pillar against destroying the player's stuff suggests that spoiled things turn into something still useful (compost, Rot essence), never into nothing.

---

# Oil and Petrochemicals

Chemistry arrives in the Industrial Age, with distillation and the first real byproduct problem ([Tech Branch](../Gameplay/Tech%20Branch.md#t5-industrial-age)). A gentler preview comes earlier from **coal tar**, and a renewable alternate from biology.

## Sources

| Source | Where | Tier |
| --- | --- | --- |
| **Coal tar**, **creosote** | Coke oven byproduct | T3 |
| **Oil shale** | Sediment band (heated to release oil) | T4 to T5 |
| **Crude oil** (light, heavy, sour) | Pumped from deep pockets, by band and biome | T5 |
| **Natural gas** | With crude, or alone | T5 |
| **Tar sands**, **bitumen** | Desert and Sediment band | T5 |
| **Bio-oil**, **ethanol**, **biogas** | Biology branch | T4 to T5 |

Sour crude carries sulfur, which has to be taken out, and the sulfur becomes sulfuric acid: a byproduct that turns into a resource.

## Distillation fractions

| Fraction | Used for |
| --- | --- |
| **Refinery gas** (methane, ethane, propane) | Fuel, cracking feedstock |
| **Naphtha** | Cracking into ethylene and propylene; solvents |
| **Gasoline** | Engine fuel |
| **Kerosene** | Rocket fuel (refined), lamps |
| **Diesel** | Engine fuel |
| **Lubricating oil** | Machine lubricant, a possible upkeep input |
| **Heavy fuel oil** | Boiler fuel, cracking |
| **Bitumen**, **asphalt** | Roads, roofing, waterproofing (building) |
| **Petroleum coke** | Electrodes, graphite |

## Cracked chemicals

Ethylene, propylene, butadiene, benzene, toluene, xylene and methanol: the building blocks of polymers. They could be grouped to keep the count down (for example "light olefins" and "aromatics").

## Polymers

| Polymer | From | Tier | Job |
| --- | --- | --- | --- |
| **Polyethylene** | Ethylene | T5 | Generic plastic: sheets, pipes, containers |
| **PVC** | Ethylene + chlorine | T5 | Cable insulation; a sink for chlorine from salt electrolysis |
| **Polypropylene** | Propylene | T5 | Tough parts, fibers |
| **Polystyrene** | Benzene + ethylene | T5 | Foam insulation, packaging |
| **Synthetic rubber** | Butadiene + styrene | T5 | Rubber at scale |
| **Epoxy**, **phenolic resin** | Aromatics | T5 to T7 | Circuit boards, glue |
| **Nylon** | Aromatics + ammonia | T6 | Strong fibers, gears that don't need oil |
| **Silicone** | Silicon + methyl chloride | T6 | Seals for heat, gaskets |
| **PTFE** | Fluorine chemistry | T7 to T8 | Acid-proof linings, high-grade insulation; the fluorine chain also feeds isotope separation |
| **Polycarbonate** | Aromatics | T7 | Clear, tough windows; cleanroom panels |
| **Photoresist** | Specialty | T7 | Lithography |
| **Aramid** | Aromatics + acids | T10 | Armor, tethers |
| **Bioplastic** | Starch, plant oil | T4 to T5 | The Biology route to basic plastic |

---

# Industrial Chemicals

Water, air, acids and bases: the reagents that move between chains. Chemistry's game is **fixed ratios**: chlor-alkali electrolysis always makes chlorine, sodium hydroxide and hydrogen together, so the player has to find sinks for all three ([Side Branches](../Gameplay/Side%20Branches.md#chemistry)).

| Group | Materials | Tier | Notes |
| --- | --- | --- | --- |
| **Water** | Fresh, salt (sea), brine, distilled, deionized, ultrapure | T1 to T7 | Ultrapure for cleanrooms; brine from evaporites and sea water |
| **Air gases** | Nitrogen, oxygen, argon, carbon dioxide, neon | T4 to T7 | Air separation; argon for welding and silicon, neon for lights |
| **Helium** | Natural gas, air (trace), fusion | T5 to T11 | Cryogenics, then helium-3 for fusion |
| **Hydrogen** | Electrolysis, cracking | T4 | Ammonia, fuel, reducing metals |
| **Chlorine**, **sodium hydroxide** | Brine electrolysis | T5 | Bleach, PVC, titanium chlorination; Bayer process for aluminum |
| **Acids** | Sulfuric, hydrochloric, nitric, hydrofluoric | T5 to T8 | Leaching, etching, fluorine chemistry |
| **Ammonia**, **nitrates** | Hydrogen + nitrogen (catalyst) | T5 | Fertilizer, nitric acid, explosives for demolition |
| **Soda ash**, **potash** | Evaporites, chemistry | T2 to T5 | Glass, soap, fertilizer |
| **Solvents** | Acetone, methanol, ethanol | T5 | Extraction, cleaning wafers |
| **Dopants** | Boron, phosphorus, arsenic | T7 | Semiconductors |
| **Uranium hexafluoride** | Uranium + fluorine | T8 | Isotope cascade feed |
| **Heavy water**, **deuterium** | Water, isotope separation | T8 to T11 | Moderator, fusion fuel |
| **Salt** | Evaporites, sea water | T1 | Food, brine, chlorine. Not the same thing as Alchemical Salt |
| **Sulfur** | Pyrite, volcanic vents, sour crude | T3 | Sulfuric acid, rubber vulcanization. Not the same thing as Alchemical Sulfur |
| **Mercury** | Cinnabar (a Crust fraction) | T4 | Switches, gold extraction, magic conduits. Not the same thing as Alchemical Mercury |

---

# Fuels

What burns, boils or splits. Each tier's fuel should feel different (a new byproduct, a new handling problem), not just burn longer. Every fuel gets a renewable route by the next tier.

| Fuel | Form | Tier | Renewable route | Byproduct or catch |
| --- | --- | --- | --- | --- |
| **Wood**, **sticks** | Item | T1 | Tree farms | Ash (potash) |
| **Charcoal** | Item | T1 | Wood in a kiln | Wood tar |
| **Peat** | Item | T1 to T2 | Bogs regrow; compost | Low heat |
| **Lignite** to **anthracite** | Item | T2 to T4 | Bores | Ash, sulfur; hotter the deeper it comes from |
| **Coke** | Item | T3 | Coal | Creosote, coal gas |
| **Creosote**, **coal gas** | Fluid | T3 | Coke ovens | Early fluid fuels |
| **Biomass pellets**, **biogas** | Item, gas | T3 to T4 | Farms, compost | CO2 (for greenhouses) |
| **Ethanol**, **biodiesel** | Fluid | T4 | Fermentation, plant oil | |
| **Natural gas**, **methane** | Gas | T5 | Biogas | |
| **Gasoline**, **diesel**, **fuel oil** | Fluid | T5 | Bio-oil | Exhaust (a nuisance at most) |
| **Rocket fuels**: refined kerosene, liquid hydrogen, liquid oxygen | Fluid, cryogenic | T10 | Electrolysis, air separation | Needs cryogenic tanks; launch windows |
| **Fission fuel**: uranium, MOX, thorium rods | Item (wears) | T8 | Reprocessing, breeding | Spent fuel (reprocessed into fractions) |
| **Fusion fuel**: deuterium, tritium, helium-3 | Gas, plasma | T11 | Heavy water, lithium breeding | Startup power, containment |
| **Antimatter** | Contained | C1 | Power into storage | Containment |
| **Steam** | Gas | T3 | Working fluid, not a fuel | Low and high pressure |
| **Heat** (geothermal, magma) | Heat port | T6 | Deep bands | Not burned: drawn from depth |
| **Magic**: Fire, Steam, Lightning, Starlight essence | Essence | M1 to M10 | Extraction, collectors | Null (from compounds and rituals) |

---

# Building and Decoration

The Construction branch's palette and the "freedom to build and decorate" pillar. Since every rock the bores reach can also be quarried, **each depth band and biome adds a new set of building blocks**, which gives decorating players a reason to go deeper too.

## Families

| Family | Variants (per material) | Comes from | Notes |
| --- | --- | --- | --- |
| **Natural stone** | Raw, cobbled, cut, polished, bricks, tiles, pillar, carved | Every rock type | Granite, basalt, marble, slate, sandstone, limestone, obsidian, quartzite... |
| **Wood** | Log, stripped, planks, beams, shingles | Every tree species | Species colors come from [tree species](../../../plugins/Lotomation/data/worldgen/tree_species) data |
| **Earth** | Rammed earth, adobe, wattle and daub, thatch | Clay, straw, sand | Stone Age building, a cozy early look |
| **Fired clay** | Brick, terracotta, glazed tile, roof tile | Clay, kiln, glazes | Glaze colors from mineral dyes |
| **Concrete** | Plain, colored, polished, reinforced, precast panels | Cement, aggregate, dyes | Reinforced concrete doubles as radiation shielding |
| **Plaster** | Smooth, stucco, molded trim | Gypsum, lime | |
| **Glass** | Clear, tinted, stained, frosted, glass block, borosilicate, polycarbonate | Glass chain | Window light should follow the [transparency](../Rendering/Block%20Looks.md) work |
| **Metal** | Sheet, corrugated, plated, grating, catwalk, beams, pipes as decoration | Any metal | Every metal's color becomes a palette (the transmog idea from [Tools](Tools.md#appearance)) |
| **Weathered metal** | Patina copper, rusted iron, blued steel | A finish the player applies with a tool; also generated on natural features and structures | Never happens on its own to player builds. A "falling sands" style weathering interaction could come later |
| **Textile** | Cloth, carpet, banners, canvas | Fiber, dyes | |
| **Light** | Glow basket, candle, lantern, neon, lamp, LED panel | Glow fungi, wax, neon gas, electronics | One light per era is a nice small reward |

## Dyes and pigments

From plants (indigo, madder, weld), minerals (ochre, malachite, lapis for ultramarine, chalk, charcoal black) and later chemistry (synthetic dyes from aromatics). Dyes feed glazes, concrete, glass, textiles and paint.

## Functional building materials

Blocks whose material is part of a rule, and the reason Construction is required at Prism ([Side Branches](../Gameplay/Side%20Branches.md#construction)):

| Block | Rule it serves |
| --- | --- |
| Firebrick, refractory block | Multiblock furnace walls |
| Insulation (rock wool, foam, aerogel) | Heat loss in heat pipes and rooms |
| Cleanroom panel, airlock, filter vent | Cleanroom validity (T7) |
| Lead, concrete, water walls | Radiation shielding (T8) |
| Ward stone, carved rune stone | Warded room validity (M7) |
| Storage block of any material | Bulk storage (1,000 ingots) and a recipe input for very large amounts; cheap plated or painted blocks are the decorative version |

---

# Magical Materials

Essences themselves (44 fluids) are listed in [Magic Branch](../Gameplay/Magic%20Branch.md#essences) and not repeated here. These are the **solid and physical** magical materials: what essences get stored in, what rituals are drawn with, and the metals magic makes. Every one of them comes from this world, never from home ([Lore Hooks](../Gameplay/Magic%20Branch.md#lore-hooks)).

## Found in the world

| Material | Where | Tier | Job |
| --- | --- | --- | --- |
| **Herbs** (one per primal: a fire flower, a water reed, a wind grass, an earth root) | Biomes | M1 | Charms, the first essences |
| **Glow fungi** | Caves | M1 | Light essence, glow baskets, aura |
| **Aura crystals** | Geodes, high-aura places, ley lines | M1 to M3 | Store essence; focus rituals; grow in gardens |
| **Ley-touched stone** | Along ley lines | M3 | Glyph surfaces, Aether |
| **Meteoric iron**, **starmetal** | Rare finds, then Celestial rituals | M2, M10 | Starlight conductor, Celestial machines |
| **Amber** | Old wood, Sediment band | M2 | Preserving; Order and Wood essence |
| **Obsidian**, **volcanic glass** | Volcanic areas | M2 | Dark essence, mirrors, ritual blades |
| **Fossils**, **relics** | Lucky finds ([Mechanics](../Gameplay/Mechanics.md#lucky-finds-in-the-world)) | Any | Lore, rare essence sources, collection book |
| **Reference samples** | Every biome and depth band | Any to C1 | The Sieve's reference library (Exploration's requirement); a page of the collection book |

## Made

| Material | From | Tier | Job |
| --- | --- | --- | --- |
| **Charms** | Herbs, trinkets, fiber | M1 | Small player buffs |
| **Rune chalk**, **glyph ink** | Lime or charcoal + an essence | M3 | Drawing permanent glyphs and ritual circles |
| **Candles** | Wax + essence | M3 | Ritual parts, aura, light |
| **Carved rune stones** | Any building stone + Rune Table | M3 | The rock type changes the rune's essence affinity, so decorative stone has a magic use |
| **Charged crystal** | Aura crystal + one essence | M2 to M4 | Essence batteries, Spell Engine power |
| **Glimmersteel** | Steel + Arcanum essence | M4 | Conductors that carry essence and power together |
| **Electrum** | Gold + silver | M4 | A cheaper, weaker essence conductor |
| **Quicksilver** | Mercury, refined with essence | M5 | Alchemy conduits, the Transmutation Pool's liquid |
| **Potions**, **reagents** | Brewing Cauldron | M5 | Player buffs, inputs to other magic machines |
| **Tempered metals** | Any metal + Forge essence | M6 | Infusion bases; infused coils and tools |
| **Spell card blanks** | Paper or vellum + ink | M9 | Spell cards ([Spell Engines](../Gameplay/Magic%20Branch.md#spell-engines)) |
| **Lenses** (crystal) | Quartz or sapphire + Crystal essence | M7 | Observatories, bores, Spell Engines |
| **Null residue**, **void glass** | Null, solidified | M3 to C1 | Containing Null; Eldritch building blocks |
| **Umbral cloth** | Fiber + Umbral | M7 | Hiding things, Veil parts |
| **Living material** | Vitality | M11 | Flesh-like grown blocks and parts (the "fleshy" eldritch look from [Ideas](../Gameplay/Ideas.md)) |
| **Glitch matter** | Distortion + exotic matter | C1 | The "glitchy" eldritch look; decoration that moves |
| **Philosopher's Stone** | Alchemical Salt + Alchemical Sulfur + Alchemical Mercury | C2 | Transmutation catalyst |

## Magic metals

A small set, each with one job, so they don't turn into a second metal ladder:

| Metal | From | Job |
| --- | --- | --- |
| **Glimmersteel** | Steel + Arcanum essence | Essence conductivity |
| **Tempered bronze**, **tempered steel** | Forge essence | The base every infusion needs |
| **Starmetal** | Meteoric iron + Starlight | Celestial machines, sky rituals |
| **Orichalcum** (working name) | Copper + Order | Holds patterns: Spell Engine frames, data storage |
| **Gravity-forged metal** | Any metal + Gravity | Very dense parts, like the shielding lead gives tech |

---

# Exotic and Late Materials

| Material | Tier | Job |
| --- | --- | --- |
| **Superconductors** (niobium-titanium, then a ceramic) | T11 | Field coils, cheap power transport |
| **Plasma** | T11 | Fusion; contained |
| **Metamaterials** | T10 to C1 | Relay constellation antennas |
| **Exotic matter** | C1 | Contained; forgeries of living patterns that test the Sieve, and the Null reactor |
| **Antimatter** | C1 | Power storage |
| **Degenerate matter** (working name) | C1 to C2 | Densest possible material, from Abyss and Gravity |
| **Matter patterns** | C2 | Data: the recipe of every element the replicator can make |
| **Programmable matter**, **nanites** | Post-game | Reverse-engineered swarm tech, in containment |

---

# Byproducts and Waste

Every byproduct has a sink. That makes compact, closed-loop factories the efficient play ([Resource Gathering](../Prior%20Art/Resource%20Gathering.md) suggestion 7).

| Byproduct | From | Sinks |
| --- | --- | --- |
| **Stone dust**, **tailings** | All separation | Sand, gravel, concrete aggregate; back into a sieve with a better mesh |
| **Slag** | Smelting | Rock wool, cement additive, road base; some metals left in it at higher tiers |
| **Ash** | Burning fuel | Potash, concrete (fly ash) |
| **Red mud** | Aluminum (Bayer) | Iron, titanium, gallium fractions |
| **Creosote**, **coal tar** | Coke | Fuel, aromatics, wood preserving |
| **Brine**, **wastewater** | Washing, chemistry | Salt, distilled water, chlorine |
| **Carbon dioxide** | Burning, fermentation | Greenhouses, dry ice, soda ash |
| **Sulfur dioxide** | Smelting sulfides | Sulfuric acid |
| **Spent fuel** | Fission | Reprocessing into uranium, plutonium, fission products |
| **Null** | Magic | Neutralized by Balance, or refined into Eldritch compounds |

---

# Signature Materials by Era

Where the lists above land on the tier rows, both tracks. The tech column extends the Signature Materials column in [Tech Branch](../Gameplay/Tech%20Branch.md#tech-tiers).

| Era | Tech | Magic |
| --- | --- | --- |
| 1 Hearth | Wood, stone, flint, clay, charcoal, fiber | Herbs, glow fungi, aura crystals |
| 2 Crucible | Copper, tin, bronze, glass, lime, resin | Essence jars, charged crystals, obsidian, amber |
| 3 Clockwork | Iron, steel, coke, brass, firebrick, lead | Rune chalk, candles, rune stones, ley-touched stone |
| 4 Galvanic | Copper wire, rubber insulation, zinc, silver, mercury, porcelain, graphite | Glimmersteel, electrum |
| 5 Alembic | Plastics, aluminum, sulfuric acid, chlorine, nickel, borosilicate glass | Quicksilver, potions |
| 6 Athanor | Stainless steel, titanium, tungsten, nichrome, tool steel, ceramics | Tempered metals |
| 7 Prism | Silicon, gallium, gold, fused quartz, PTFE, ultrapure water | Lenses, Umbral cloth |
| 8 Nexus | Uranium, thorium, zirconium, beryllium, heavy water | Gravity-forged metal |
| 9 Oracle | Optical fiber, rare earths, neodymium magnets | Spell card blanks, Orichalcum |
| 10 Zenith | Carbon fiber, superalloys, aerogel, cryogenic fuels | Starmetal |
| 11 Sunforge | Superconductors, tritium, helium-3, plasma | Living material |
| C1 to C3 | Exotic matter, antimatter, matter patterns | Glitch matter, void glass, the Philosopher's Stone |

---

# Decisions

- **Real mineral names** for fractions ([Mineral fractions](#mineral-fractions)). The game should teach some real chemistry and geology, but fun comes first.
- **Alchemical Salt, Alchemical Sulfur and Alchemical Mercury** name the three principles, so plain salt, sulfur and mercury stay the real chemicals. Quicksilver stays a separate made material.
- **Spoilage** is a light, specific logistics challenge in a few processes, not a general rule.
- **Weathering** is mostly a decoration choice: the player applies it with a tool, and worldgen uses it on natural features. A falling-sands style block interaction might come later.
- **Biome rocks** work anywhere, with a sizable bonus for processing them where they form ([Biome rocks and soils](#biome-rocks-and-soils)).
- **Forms are one item with a material component**, so later materials get every form automatically ([Item forms](#item-forms)).
- **Amounts are literal volumes**: an ingot is 1 L, and a storage block is 1 m^3, or 1,000 ingots ([Units](#units)).
- **Compound essences are always crafted.** Rocks, plants and places hold only primary essences ([Magic Branch](../Gameplay/Magic%20Branch.md#compound-essences)).
- **Molten metal casts straight into molds**, with no hot ingots or vacuum freezer step.
- **Quests** get reworked from scratch, sketched from these materials and the [Machines](Machines.md).

# Open Questions

- **How many elements**: the lists above have around 45 elements. GTNH has over 100 materials, Satisfactory about 13 raw types. Several minor ones (vanadium, cadmium, rhenium, molybdenum) could be folded into groups.
- **Which processes spoil**: candidates are cultures, fresh crops for food, and some reagents.
- **Hand-gathered starters**: whether copper and tin come from panning river gravel, from surface finds like malachite, or from the first sieve. This feeds the quest rework.
