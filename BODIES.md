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

For now, a body is a cluster of overlapping spheres, like a rubble pile. Spheres range from 0.5 to 4 meters across, with a block being 1 meter. Sizes are weighted toward small, so there are fewer big spheres. Each sphere holds a random mixture of the body's composition, so they differ from one another. The outermost spheres have a higher concentration of the natural material (the covering) than the inner ones. The natural material is still just another part of the mix, not a separate mechanic.

- The Grinder harvests every sphere that overlaps its harvest zone. Each sphere gives up Mass equal to the Grinder's tier per second, so a tier 1 takes 1 per second, a tier 2 takes 2 per second, and a tier 7 takes 7 per second. The sphere shrinks as its Mass is taken.
- More spheres in the zone means faster mining. A higher tier is both wider and faster, but it's more about size than speed.
- A body is many spheres, so its total Mass is mostly about how many spheres it has. For a body quest, what matters is the overall size of the body you find.
- Each sphere's color skews toward the material it's mostly made of. For now every element and material has a random color. A more sensible color scheme comes after prototyping or the move to voxels.
- When a sphere's Mass is gone, the sphere is gone. When all of them are gone, the body is gone.
- Mining tools break a body into new, smaller clusters:
  - **Mass cannon:** knocks off a sphere or two.
  - **Drill:** splits the cluster into several smaller ones and loses some Mass.
  - **Laser cannon:** cuts the cluster in two.
  - **Charge launcher:** shatters it into many pieces.
- Later this may change to voxels, where every voxel in the zone is harvested the same way. See the Open questions in `IDEAS.md`.
