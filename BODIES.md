# Stardust: Celestial Bodies

The bodies you harvest. Bodies are generated on one continuous scale of Mass, from the smallest asteroid to the largest sun, and anything in between. Asteroid, Moon, Planet, and Star are names for ranges of that scale. Each type has a spawn weight, and the game rolls a type weighted by it, then picks a size within that range. The spawn weights below are placeholders, but the Mass ranges are settled.

| Body | Spawn weight | Mass range | Made of | Notes |
|---|---|---|---|---|
| Asteroid | 60 | About 10 to 100,000 | 2–5 random elements, plus one natural material: regolith, water ice, or basalt | The smallest body |
| Moon | 25 | About 100,000 to 100 million | Same as an asteroid: 2–5 random elements, plus one natural material | Much bigger than an asteroid |
| Planet | 10 | About 100 million to 100 billion | A wide range of elements and natural materials, different on each planet | |
| Star | 5 | Above 100 billion, up to about 100 trillion | All elements, in varying amounts | Has heat mechanics, and is insanely hot to approach |

Sizes slide between the ranges. A giant asteroid can be one that needs only a little more Mass to be a moon. Rank titles use the same Mass ranges (see `IDEAS.md`).

The natural material is part of a body's mix, just like the elements. It's harvested the same way and isn't a separate mechanic.

"Ice moons" and "volcanic moons" in other docs mean moons whose natural material is water ice or basalt.

**Variants** are not separate types. They're versions of the types above:
- **Gas giant:** a Planet you can only harvest with the Scoop.
- **Comet:** an Asteroid made of ice.
- **Neutron star:** a Star, and where Neutronium is found.

---

## Placeholder body model

For now, a body is a cluster of overlapping spheres, like a rubble pile.

**Size**
- Density is 10 Mass per cubic meter, so a sphere's radius is (Mass × 0.024) to the power of one third. A block is 1 meter.
- Because Mass and size are tied together, even the biggest bodies stay a manageable size:

| Mass | Radius |
|---|---|
| 100 | 1.3 m |
| 10,000 | 6.2 m |
| 1 million | 29 m |
| 100 million | 134 m |
| 10 billion | 620 m |
| 1 trillion | 2.9 km |
| 100 trillion | 13 km |

**Generation**
- A body generates with 10 to 40 spheres, and its total Mass is divided among them. After that it can have fewer, because spheres can be mined away or dislodged. A new body made by a tool can be a single sphere.
- Sphere size is uncapped. Spheres can be immense.
- Sphere sizes vary from 0.5x to 4x of the body's average sphere, and the Mass is adjusted so the total matches the body's Mass. Sizes are weighted toward small, so there are fewer big spheres.
- Each sphere holds a random mixture of the body's composition, so they differ from one another. The outermost spheres have a higher concentration of the natural material (the covering) than the inner ones.
- A body is many spheres, so its total Mass is mostly about how many it has and how big they are. For a body quest, what matters is the overall size of the body you find.
- Each sphere's color skews toward the material it's mostly made of. For now every element and material has a random color. A more sensible color scheme comes after prototyping or the move to voxels.
- Later this may change to voxels, where every voxel in the zone is harvested the same way. See the Open questions in `IDEAS.md`.

**How the tools work on a body**
- **Grinder:** it harvests every sphere that overlaps its harvest zone. Each sphere gives up Mass equal to the Grinder's tier per second, so tier 1 takes 1 per second and tier 7 takes 7. The sphere shrinks as its Mass is taken, and it's gone when its Mass is gone. Only spheres that fit through the funnel opening, which is the grinder's width, can reach the zone. A giant sphere is too big to process, which is what the other tools are for.
- **Mass cannon:** it chips off pieces much smaller than the sphere, so you can work with them in the early game. Each shot chips off 5 Mass per block of the cannon, not a fraction of the sphere, so tier 1 chips 5, tier 2 chips 135, and tier 3 chips 625. The regolith slug chips a quarter as much, and it fires 1 shot per second. Chips come from the outside first, so early chips are mostly the natural material.
- **Drill:** it acts like the Mass cannon, but slower, and it costs no materials. It chips a tenth as much per shot as a Mass cannon of the same tier, making tiny spheres that are easy to harvest. It fires 4 shots per second.
- **Laser cannon:** it splits a sphere in half into two identical spheres, each with half the Mass and about 0.79 of the radius. A cut takes time based on the sphere's cut area, about π × radius². A tier 1 laser puts out 1 MW and cuts 5 square meters per second, and higher tiers put out more MW and cut faster. A 4,000 Mass sphere takes about 13 seconds at tier 1, and a million-Mass sphere about 9 minutes. The sphere keeps its cut progress, so you can pull off if you run out of power or heat and pick up later without losing progress. It leaves you a big but more manageable sphere to haul off.
- **Charge launcher:** an explosive charge dislodges a sphere from the body altogether. The sphere becomes its own body with the Mass it carries, and it flies off under physics. A sphere takes explosive Mass equal to its radius in meters, squared. For example, a 4,000 Mass sphere takes about 21, and a million-Mass sphere about 830.
- **Splitting:** when a sphere is removed, any group of spheres that loses its connection to the rest becomes its own body.
- **Cargo bay:** it's a massive, very cheap hollow cube, 9 wide at tier 1 and doubling every tier. A body inside is frozen and welded to the bay, so it doesn't move, and its Mass is added to the bay's. That's easier on the physics engine. If the doors touch the body before they can close and weld, they open straight away. The doors have no collision or physics while opening or closing, so they never push the body.
- **Tractor beam:** it's physics based, with no hard limits. A heavy body is simply hard to move.
