# Stardust: Materials and Elements

Reference list for crafting and matter. Elements and some materials can be found and harvested, and elements can also be made by converters. **Harvested from** shows where they're found, and **Cost to make** shows the inputs and converter that can make them.

Converter recipes are loose, not real physics. Each one shows how many of each input make how many outputs, with the amounts set by atomic weight so the total weight going in roughly matches the total coming out. Fusion and fission converters can give byproducts when the weights need to balance, and so can recipes from other parts.

## Recipe rules

- A part never has more than 2 material intermediaries between the elements and the part.
- Example: Iron → Steel → Armor plating → Reinforced hull vessel blocks. Steel and Armor plating are the 2 intermediaries. Iron is an element, so it doesn't count.
- Counting: a material made only from elements is 1 step. A material made from a 1-step material is 2 steps. Nothing goes deeper than 2 steps, and no part uses a material deeper than 2 steps.
- Elements are exempt from the limit, since they can be found and harvested. Converter recipes for elements can chain as deep as they like.
- Don't add more stages than this unless explicitly told to. If a recipe does add stages, say so.
- Items in brackets are alternatives, and any one of them works.
- Recipe amounts: each input is an equal share of the output's Mass by default. Key recipes where that looks wrong are hand-set. So far those are Steel, Titanium alloy, and Circuit board, and more can be added as issues show up.
- Exception: Builder drone is a level 3 material (made from level 2 materials), added by explicit request.

---

## Materials

| Name | Description | Harvested from | Cost to make |
|---|---|---|---|
| Water ice | Frozen water from comets and moons | Comets and ice moons | Hydrogen, Oxygen |
| Regolith | Loose dust and rock on airless bodies | Airless moons and asteroids | Found naturally, not made |
| Basalt | Volcanic rock, a common building stone | Volcanic planets and moons | Found naturally, not made |
| Titanium alloy | Strong hull plating | — | 90% Titanium, 10% Aluminum |
| Carbon fiber | Light structural composite | — | Carbon, Polymer |
| Ceramic tile | Heat-resistant plating | — | Silicon, Oxygen, Aluminum |
| Polymer | Insulation and seals | — | Carbon, Hydrogen |
| Glass | Windows and lenses | — | Silicon, Oxygen, Calcium |
| Copper wire | Conducts electricity | — | Copper |
| Circuit board | Electronics for control parts | — | 60% Copper wire, 35% Silicon, 5% Gold |
| Superconductor coil | Low-loss power transfer | — | Copper wire, Titanium alloy, Helium |
| Propellant | Fuel for thrusters | — | Hydrogen, Oxygen |
| Ammonia | Volatile compound used as coolant and propellant | Ice worlds | Nitrogen, Hydrogen |
| Graphite | Lubricant, heat spreader, and reactor moderator | — | Carbon |
| Explosive charge | Breaks up bodies for drills and mining | — | Nitrogen, Carbon, Oxygen |
| Kinetic ammo | Ammo for the mass cannon | — | [Tungsten, Lead], Steel |
| Regolith slug | Cheap mass cannon ammo. Deals 1/4 the effect of kinetic ammo | — | Regolith, Polymer |
| Steel | Iron alloyed with carbon. Strong, common structural metal | — | 98% Iron, 2% Carbon |
| Armor plating | Layered composite plating that absorbs hits | — | Steel, Ceramic tile |
| Bearing | Low-friction support for spinning parts, such as gyroscope rotors | — | Steel, Graphite |
| Actuator | Powered motion for clamps, cargo bay doors, and other moving parts | — | Copper wire, Steel |
| Aerogel | Extremely light insulation for heat-sensitive parts | — | Silicon, Oxygen |
| Radiator panel | High-surface panel that sheds heat into space | — | Aluminum, Graphite |
| Builder drone | Small drone that flies out of a Builder bay and builds parts. Level 3 | — | Circuit board, Actuator, Carbon fiber |

---

## Natural material breakdown

When a refinery or electrolysis part breaks a natural material down, it always gives the same elements, in these shares of its Mass.

| Material | Breakdown | Broken down by |
|---|---|---|
| Regolith | 40% Oxygen, 20% Silicon, 15% Aluminum, 10% Iron, 10% Calcium, 5% Titanium | Refinery |
| Basalt | 45% Oxygen, 23% Silicon, 12% Iron, 8% Aluminum, 7% Calcium, 5% Magnesium | Refinery |
| Water ice | 89% Oxygen, 11% Hydrogen | Electrolysis |
| Ammonia | 82% Nitrogen, 18% Hydrogen | Electrolysis |

---

## Elements

| Name | Description | Harvested from | Cost to make |
|---|---|---|---|
| Hydrogen | Most common element in the universe, fuels stars | Gas giants and stars (scoop) | 1 Lithium → 3 Hydrogen + 1 Helium (fission converter) |
| Helium | Second most common element, light and inert | Gas giants and stars (scoop) | 1 Uranium → 8 Helium + 1 Lead (fission converter) |
| Lithium | Light metal used in batteries | Asteroids and planetary crust | 1 Boron → 1 Lithium + 1 Helium (fission converter) |
| Beryllium | Light, stiff metal used in reflectors and shielding | Moons and asteroids | 9 Helium → 4 Beryllium (fusion converter) |
| Boron | Hard element used in shielding and control rods | Asteroids | 1 Beryllium + 1 Helium → 1 Boron + 2 Hydrogen (fusion converter) |
| Carbon | Basis of organic matter and most materials | Asteroids and planetary crust | 2 Helium + 4 Hydrogen → 1 Carbon (fusion converter) |
| Nitrogen | Makes up most of the air on many worlds | Gas giant atmospheres (scoop) | 1 Carbon + 2 Hydrogen → 1 Nitrogen (fusion converter) |
| Oxygen | Reactive gas used in combustion and life support | Ice moons and planet atmospheres | 1 Carbon + 1 Helium → 1 Oxygen (fusion converter) |
| Fluorine | Most reactive element, used in refining | Asteroids (rare) | 1 Nitrogen + 5 Hydrogen → 1 Fluorine (fusion converter) |
| Neon | Noble gas used in lighting and displays | Gas giants (scoop) | 1 Oxygen + 1 Helium → 1 Neon (fusion converter) |
| Magnesium | Light metal used in alloys | Asteroids and planetary crust | 1 Neon + 1 Helium → 1 Magnesium (fusion converter) |
| Aluminum | Light, common structural metal | Asteroids and planetary crust | 1 Magnesium + 3 Hydrogen → 1 Aluminum (fusion converter) |
| Silicon | Basis of chips, glass, and sensors | Asteroids and planetary crust | 1 Magnesium + 1 Helium → 1 Silicon (fusion converter) |
| Phosphorus | Reactive element, used in fertilizer and matches | Asteroids | 1 Silicon + 3 Hydrogen → 1 Phosphorus (fusion converter) |
| Sulfur | Yellow element found around volcanoes | Volcanic moons | 1 Silicon + 1 Helium → 1 Sulfur (fusion converter) |
| Chlorine | Reactive gas used in purification | Salt-rich asteroids | 1 Sulfur + 3 Hydrogen → 1 Chlorine (fusion converter) |
| Argon | Inert gas used for welding and lighting | Planet atmospheres (scoop) | 1 Sulfur + 2 Helium → 1 Argon (fusion converter) |
| Potassium | Reactive metal found in salts | Asteroids and planetary crust | 1 Argon → 1 Potassium + 1 Hydrogen (fission converter) |
| Calcium | Common metal in bone and rock | Planetary crust | 1 Potassium + 1 Hydrogen → 1 Calcium (fusion converter) |
| Titanium | Strong, light metal used in alloys | Planetary crust | 1 Calcium + 2 Helium → 1 Titanium (fusion converter) |
| Chromium | Hard metal used in plating | Asteroids | 1 Titanium + 1 Helium → 1 Chromium (fusion converter) |
| Manganese | Metal used in steel alloys | Asteroids | 1 Chromium + 3 Hydrogen → 1 Manganese (fusion converter) |
| Iron | Most common metal in planetary cores, used in steel | Asteroid cores and planetary crust | 3 Silicon + 2 Oxygen → 2 Iron (fusion converter) |
| Nickel | Metal found in iron meteorites, used in alloys | Asteroid cores and iron meteorites | 1 Iron + 1 Helium → 1 Nickel + 1 Hydrogen (fusion converter) |
| Copper | Excellent electrical conductor | Asteroids | 1 Nickel + 5 Hydrogen → 1 Copper (fusion converter) |
| Zinc | Metal used in plating and batteries | Asteroids | 1 Copper + 1 Hydrogen → 1 Zinc (fusion converter) |
| Tungsten | Very dense, heat-resistant metal | Asteroids and planetary crust | 1 Neodymium + 1 Argon → 1 Tungsten (fusion converter) |
| Platinum | Dense, corrosion-resistant metal used in catalysts | Asteroid cores (rare) | 1 Tungsten + 1 Boron → 1 Platinum (fusion converter) |
| Gold | Dense, conductive metal used in electronics | Asteroid cores (rare) | 1 Platinum + 1 Tungsten → 2 Gold (fusion converter). Gains extra mass, so it takes a lot more electricity to make up the gap |
| Uranium | Radioactive element used as fission fuel | Asteroids and planetary crust | 1 Lead + 1 Phosphorus → 1 Uranium (fusion converter) |
| Lead | Dense metal that blocks radiation | Planetary crust | 1 Tungsten + 1 Magnesium → 1 Lead (fusion converter) |
| Neodymium | Rare earth metal used in strong magnets | Planetary crust (rare) | 5 Nickel + 5 Iron → 4 Neodymium (fusion converter) |

---

## Rare Materials

These are not meant to be easily produced.

| Name | Description | Cost to make |
|---|---|---|
| Moovium | Required by tractor beams, hyperdrives, and warp drives. Flavor: comes from cows | Calcium, Phosphorus, Potassium |
| Helium-3 | Fuel for the fusion generator | Helium |
| Cryonite | Very cold material for heat sinks and coolant | Helium, Nitrogen, Argon |
| Neutronium | Extremely dense, found near neutron stars. Used for fission and armor | Uranium, Tungsten |
| Pyrium | Burns hot. Fuel for the burner | Magnesium, Phosphorus, Sulfur |
| Voidglass | Transparent and heat-resistant. Used for sensors and shielding | Glass, Boron |
| Gravitite | Pulls on nearby bodies. Used for tractor-beam-like parts | Neodymium, Tungsten |
| Starsteel | Metal forged from stellar matter. Used for hulls that need to survive close to stars | Iron, Nickel, Helium-3 |
