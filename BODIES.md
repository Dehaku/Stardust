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

## Body model

Bodies are voxel volumes made with Fraktalia's Voxelica for Unity. Testing showed it works well, so the placeholder sphere model is retired. Each body is its own volume, so it can move, rotate, and change shape as you work on it.

**Size and Mass**
- Density is 10 Mass per cubic meter. A body's Mass is the volume of its voxels times 10. A block is 1 meter.
- Voxels are 0.5 meters, so each holds 1.25 Mass.
- For reference, a body shaped like a sphere has a radius of (Mass × 0.024) to the power of one third:

| Mass | Radius |
|---|---|
| 100 | 1.3 m |
| 10,000 | 6.2 m |
| 1 million | 29 m |
| 100 million | 134 m |
| 10 billion | 620 m |
| 1 trillion | 2.9 km |
| 100 trillion | 13 km |

**Composition**
- Each body's shape is generated randomly as lumpy noise, a cluster of blobs like a rubble pile, or a mix of both.
- Each voxel holds one element or natural material, kept in an extra data layer of the volume.
- The natural material (the covering) has a higher concentration toward the outside of a body than the inside.
- Bodies are drawn with Voxelica's marching cubes surface, which has textures for the materials, so voxels don't need colors of their own.
- A body's total Mass is its size. For a body quest, what matters is the overall size of the body you find.

**How the tools work on a body**

These carry over from the sphere model. Anything marked "to be set" needs a voxel version.
- **Grinder:** its harvest zone, as wide as the grinder and 1 block deep, melts every voxel in the zone over time and moves the resources into the ship. Each voxel in the zone melts away over 100 seconds divided by the tier, so tier 1 takes 100 seconds and tier 10 takes 10. A full tier 1 zone gives about 2.5 Mass per second. The funnel is a physics collider covering the zone, so a body too big to fit through the funnel opening, which is the grinder's width, can't be pushed against it.
- **Mass cannon:** it chips pieces off a body so you can work with them early on. Each shot chips off 5 Mass per block of the cannon, so tier 1 chips 5, tier 2 chips 135, and tier 3 chips 625. The regolith slug chips a quarter as much, and it fires 1 shot per second. Chips come from the outside first, so early chips are mostly the natural material.
- **Drill:** it acts like the Mass cannon, but slower, and it costs no materials. It chips a tenth as much per shot as a Mass cannon of the same tier, making tiny chips that are easy to harvest. It fires 4 shots per second.
- **Chips:** a chip below a Mass limit is pooled debris: a light, reusable physics object that carries Mass and composition. It floats and collides, can be scooped or tractor-beamed, and the Grinder drains its Mass instead of removing voxels. A chip above the limit becomes a real voxel body that can be carved. The pool has a cap, and when it's full, nearby chips merge into one. The limit and the cap are still to be set.
- **Laser cannon:** it cuts a body in two along a flat plane, removing a thin slab over time. The cut area sets how long it takes, and the body splits when the cut is through. A tier 1 laser puts out 1 MW and cuts 5 square meters per second, and higher tiers put out more MW and cut faster. The body keeps its cut progress, so you can pull off if you run out of power or heat and pick up later without losing progress.
- **Ooze beam:** on hitting a voxel body, it does a flood fill on the element it hit, out to a set distance. It caches those voxels and keeps melting and harvesting just that element. The fill distance and the harvest rate are to be set.
- **Charge launcher:** an explosive charge goes off 10 seconds after launch and dislodges a chunk from the body. The chunk becomes its own body with the Mass it carries, and it flies off under physics. How much explosive it takes is to be set. The sphere version used the sphere's radius in meters, squared.
- **Splitting:** when part of a body loses its connection to the rest, it becomes its own body. Voxelica has no built-in way to detect this, so it needs custom code.
- **Cargo bay:** it's a massive, very cheap hollow cube, 9 wide at tier 1 and doubling every tier. A body inside is frozen and welded to the bay, so it doesn't move, and its Mass is added to the bay's. That's easier on the physics engine. If the doors touch the body before they can close and weld, they open straight away. The doors have no collision or physics while opening or closing, so they never push the body.
- **Tractor beam:** it's physics based, with no hard limits. A heavy body is simply hard to move.
