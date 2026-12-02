# Stardust: Celestial Bodies

The bodies you harvest. Each body has a spawn weight. When a body spawns, the game makes a random roll weighted by spawn weight, so a higher weight appears more often. The weights below are placeholders.

| Body | Spawn weight | Made of | Notes |
|---|---|---|---|
| Asteroid | 60 | 2–5 random elements, plus one natural material: regolith, water ice, or basalt | The smallest body |
| Moon | 25 | Same as an asteroid: 2–5 random elements, plus one natural material | Massively bigger than an asteroid |
| Planet | 10 | A wide range of element and natural material deposits | |
| Star | 5 | All elements, in varying amounts | Insanely hot to approach |

The natural material is part of a body's mix, just like the elements. It's harvested the same way and isn't a separate mechanic.

"Ice moons" and "volcanic moons" in other docs mean moons whose natural material is water ice or basalt.

---

## Placeholder body model

For now, a body is a cluster of overlapping spheres, like a rubble pile. Every sphere carries the body's composition: its elements and natural material are evenly mixed, with no separate covering layer.

- The Grinder harvests every sphere that overlaps its harvest zone, each at a flat rate. Each tick takes some of a sphere's Mass as resources and shrinks it.
- More spheres in the zone means faster mining. A wider Grinder covers more of the body.
- When a sphere's Mass is gone, the sphere is gone. When all of them are gone, the body is gone.
- Mining tools break a body into new, smaller clusters:
  - **Mass cannon:** knocks off a sphere or two.
  - **Drill:** splits the cluster into several smaller ones and loses some Mass.
  - **Laser cannon:** cuts the cluster in two.
  - **Charge launcher:** shatters it into many pieces.
- Later this may change to voxels, where every voxel in the zone is harvested the same way. See the Open questions in `IDEAS.md`.
