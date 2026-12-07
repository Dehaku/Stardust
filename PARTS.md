# Stardust: Parts

Modular ship parts. Parts are 1 block unless their function says otherwise. They can take up multiple slots and are always cuboid.

**Cost to make:** the materials and elements it takes to build the part. Every material used is listed in `MATERIALS.md`, and recipes follow the intermediary limit in that file.
**Cost to use:** what the part consumes while running. **None** means it uses nothing. Electricity is given in kW, MW, or GW.
**Heat made:** how much heat the part makes while running: None, Low, Medium, High, or Intense.
**Alternatives:** items in brackets are options, and any one of them works. For example, `[Lithium, Zinc]` means either Lithium or Zinc.
**Tiers:** all values are for tier 1. Parts are cubes that start 1 wide unless stated otherwise. The Grinder and Refinery start at 5, and generators and converters (Solar, Thermal, Fission, Fusion, and Shield generators, and Fusion and Fission converters) start at 3. The Solar generator and Lead plate are flat: they scale in width but stay 1 block deep. Each tier grows 2 wide, for 10 tiers, except the Cargo bay, which is 9 wide at tier 1 and doubles every tier. Cost, output, heat, and power use scale with the block count, and output gets a small bonus for bigger parts. See IDEAS.md Notes.

| Part | Function | Cost to make | Cost to use | Heat made |
|---|---|---|---|---|
| Hull / Frame | Structural base that other parts attach to | Titanium alloy, Carbon fiber | None | None |
| Reinforced hull | Hull block that's immune to collision damage. Useful for ramming and moving bodies kinetically | Armor plating | None | None |
| Storage bay | Raises maximum matter capacity | Titanium alloy, Polymer | None | None |
| Cargo bay | Massive hollow cube for carrying bodies: 9 wide at tier 1, doubling every tier (18, 36, 72, and so on). A body inside is frozen and welded to the bay and adds its Mass to it. The doors open straight away if they touch the body before they can close, and have no collision or physics while moving | Steel. Only the hollow shell counts, and it has half the Mass per block (5), so it costs half as much per block | 10 kW | None |
| Grinder | Melts the body in its harvest zone, as wide as the grinder and 1 block deep, harvesting every voxel in it over time and moving the resources into the ship. A funnel-shaped physics collider covers the zone, so a body too big to fit through its opening, the grinder's width, can't be pushed against it. Each voxel in the zone melts away over 100 seconds divided by the tier. Massive: 5 blocks wide, even the weakest one (see IDEAS.md Notes) | Steel, Bearing | 100 kW | High |
| Drill | Mining tool. Works like the Mass cannon, but slower, and costs no materials. Chips a tenth as much per shot as a Mass cannon of the same tier, making tiny chips that are easy to harvest. Fires 4 shots per second | Tungsten, Steel | 1 kW | Medium |
| Mass cannon | Mining tool. Chips pieces off a body so you can work with them early on. Each shot chips off 5 Mass per block of the cannon, and the regolith slug chips a quarter as much. Fires 1 shot per second | Steel, Copper wire | [Kinetic ammo, Regolith slug] | Low |
| Laser cannon | Mining tool. Cuts a body in two along a flat plane, leaving big but more manageable pieces to haul off. A cut takes time based on the cut area, and the body keeps its cut progress if you pull off, so nothing is lost if you run out of power or heat. Higher tiers put out more MW and cut faster | Glass, Copper wire, Circuit board | 1 MW at tier 1 (cuts 5 square meters per second), more at higher tiers, while cutting | High |
| Charge launcher | Mining tool. Launches explosive charges that go off 10 seconds later and dislodge a chunk of a body, turning it into its own body with the Mass it carries. Cheap, but messy | Steel, Actuator | Explosive charge | Low |
| Tractor beam | Moves matter without touching it. Physics based, with no hard limits | Moovium | 100 kW | Low |
| Thruster | Gives speed. Needs exposure to space | Titanium alloy, Ceramic tile | Propellant | High |
| Photon thruster | Gives speed from light, with no propellant. Turns electricity into a focused beam and pushes off the recoil. Needs exposure to space. Very weak, about a twentieth of a Thruster's thrust per block, so it suits light ships and station-keeping | Glass, Circuit board | 1 MW | Medium |
| Fusion converter | Fuses lighter elements into heavier ones | Superconductor coil, Circuit board, Tungsten | 1 GW | Intense |
| Fission converter | Breaks elements into smaller elements | Superconductor coil, Boron, Lead | 1 GW | Intense |
| Fabricator | Makes level 1 materials (made only from elements). Crafts 1 Mass per second per block | Steel, Actuator, Copper wire | 100 kW | Medium |
| Assembler | Makes level 2 materials (made from level 1 materials), plus Builder drones (level 3). Crafts 1 Mass per second per block | Circuit board, Actuator, Steel | 100 kW | Medium |
| Builder bay | Holds Builder drones and releases 1 per part being built. Each drone launches outward, curves toward the construction, and returns when it's done | Steel, Actuator, Circuit board | 100 kW | Low |
| Transport bay | Launches a storage drone carrying matter or parts to another ship you own. The sending ship needs one | Steel, Actuator, Circuit board | A low amount of materials per launch, plus electricity that scales with distance and rises exponentially past a short range | Low |
| Electrolysis | Turns water ice into hydrogen and oxygen, and ammonia into nitrogen and hydrogen | Copper wire, Titanium alloy | 100 kW | Low |
| Heat sink | Holds more heat before reaching dangerous levels | Graphite, Ceramic tile | None | None (stores heat) |
| Radiator | Dissipates heat into space. Efficiency is set by how many of its exposed face's 5 rays reach space (see IDEAS.md Exposure) | Radiator panel, Steel | None | None (removes heat) |
| Insulation | Resists 95% of temperature exchange with neighboring parts | Aerogel, Tungsten | None | None |
| Lead plate | Blocks radiation. A part is protected when its entire face is covered, on at least two faces. A part 5 blocks wide needs 25 plates on one face and 25 on another. Scales in width but not depth: 1×1×1, 3×3×1, 5×5×1, and so on, at the same cost per block | Lead | None | None |
| Heat ejector | Launches hot matter out, heavily lowering heat. Needs exposure to space | Titanium alloy, Ceramic tile, Actuator | Matter | None (removes heat) |
| Coolant pump | Moves heat from one part to another on purpose. Built with Cryonite, it moves heat 10x better than with Ammonia or Water ice | Actuator, Copper wire, [Ammonia, Water ice, Cryonite] | 10 kW | None |
| Battery | Increases ship electricity capacity, in tiers from kilowatts to gigawatts and up | [Lithium, Zinc], Copper wire, Polymer | None | Low |
| Solar generator | Makes electricity from a nearby star. Output rises the closer it is and the more it faces the star directly. Efficiency comes from its exposed face's 5 rays toward the star (see IDEAS.md Exposure). Flat: scales in width, not depth | Glass, Circuit board, Silicon | None | Low |
| Thermal generator | Slowly turns high heat into electricity | Copper wire, Titanium alloy, Graphite | None | None (uses heat) |
| Burner | Makes a lot of heat out of matter | Ceramic tile, Titanium alloy | Pyrium (most heat), or Hydrogen and Oxygen (less heat) | High |
| Fission generator | Makes intense heat out of radioactive material | Lead, Boron, Steel | Uranium | Intense |
| Fusion generator | Makes intense heat out of very little, rare, matter | Superconductor coil, Ceramic tile | Helium-3 | Intense |
| Warp drive | Teleports the vessel | Moovium, Superconductor coil | 1 MW | High |
| Hyperdrive | Lets the vessel go really fast, as long as it's on | Moovium, Circuit board | 1 MW | High |
| Scoop | Collects trace matter from open space, or lots of matter from gas giants and stars, including helium-3. Needs exposure to space | Titanium alloy, Carbon fiber | 10 kW | Medium |
| Shield generator | Absorbs damage, and protects parts and batteries in range from the effects of solar flares | Superconductor coil, Voidglass | 100 kW | Medium |
| Sensor array | Reveals bodies at range and shows their matter makeup. Doesn't need line of sight | Glass, Circuit board, Silicon | 10 kW | Low |
| Autopilot | Holds a course or station so you can work on other vessels | Circuit board, Copper wire | 1 kW | None |
| Gyroscope | Rotates the ship without thrust | Bearing, Steel | 10 kW | Low |
| Refinery | Breaks down natural materials, like regolith and basalt, into elements. Doesn't handle water ice or ammonia, which go through electrolysis. Massive: 5 blocks wide, even the weakest one, like the grinder | Steel, Actuator, Ceramic tile | 100 kW | Medium |
| Mooring clamp | Holds a body steady for drills and grinders | Steel, Actuator | 10 kW | None |
| Docking clamp | Joins two vessels so they move as one | Steel, Actuator | 1 kW | None |

---

## Shutdown temperatures

Each part shuts down when it gets too hot, and starts again once it cools to 21°C. These are placeholders by group.

| Group | Shuts down at | Parts |
|---|---|---|
| Electronics | 150°C | Laser cannon, Tractor beam, Photon thruster, Fabricator, Assembler, Builder bay, Transport bay, Electrolysis, Battery, Warp drive, Hyperdrive, Shield generator, Sensor array, Autopilot, Gyroscope, and the Specialized producers |
| Machinery | 400°C | Cargo bay, Grinder, Drill, Mass cannon, Charge launcher, Coolant pump, Solar generator, Scoop, Refinery, Mooring clamp, Docking clamp |
| Structure | 500°C | Hull / Frame, Storage bay, Heat sink, Radiator, Insulation, Lead plate, Heat ejector |
| Hot parts | 1,000°C | Reinforced hull, Thruster, Fusion converter, Fission converter, Thermal generator, Burner, Fission generator, Fusion generator |

---

## Specialized producers

Each one makes a single rare material. They can't be built. They're gained from station quests or by looting derelict ships in the void (rare POIs, see POIS.md). They use the rare material's recipe inputs and are slow, 0.1 Mass per second per block, so supply is the limit. Stations still pay the rare premium.

| Part | Function | Cost to make | Cost to use | Heat made |
|---|---|---|---|---|
| Specialized producer [Moovium] | Makes Moovium only, from its recipe inputs, at 0.1 Mass per second per block | Not buildable | Recipe inputs, plus 1 kW | Low |
| Specialized producer [Helium-3] | Makes Helium-3 only, from its recipe inputs, at 0.1 Mass per second per block | Not buildable | Recipe inputs, plus 1 kW | Low |
| Specialized producer [Cryonite] | Makes Cryonite only, from its recipe inputs, at 0.1 Mass per second per block | Not buildable | Recipe inputs, plus 1 kW | Low |
| Specialized producer [Neutronium] | Makes Neutronium only, from its recipe inputs, at 0.1 Mass per second per block | Not buildable | Recipe inputs, plus 1 kW | Low |
| Specialized producer [Pyrium] | Makes Pyrium only, from its recipe inputs, at 0.1 Mass per second per block | Not buildable | Recipe inputs, plus 1 kW | Low |
| Specialized producer [Voidglass] | Makes Voidglass only, from its recipe inputs, at 0.1 Mass per second per block | Not buildable | Recipe inputs, plus 1 kW | Low |
| Specialized producer [Gravitite] | Makes Gravitite only, from its recipe inputs, at 0.1 Mass per second per block | Not buildable | Recipe inputs, plus 1 kW | Low |
| Specialized producer [Starsteel] | Makes Starsteel only, from its recipe inputs, at 0.1 Mass per second per block | Not buildable | Recipe inputs, plus 1 kW | Low |
