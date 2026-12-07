# Stardust: Megaprojects and Sinks

Ways to spend credits and Mass, so there's always a reason to keep harvesting asteroids and hauling bodies. Credits are cheap next to a tier 1 part, so these are priced to be long-term goals. All numbers are placeholders to tune later. Nothing here is decided beyond what's marked.

Prices use `ECONOMY.md`: elements are 1 to 30 credits per Mass, and materials add 1.2x per step. A 1,000 Mass asteroid is worth about 1,440 credits.

---

## Megaprojects

Huge builds paid for in Mass. They exist so that moons and planets are worth hauling, and so that a big stockpile of Steel or Glass is worth making.

### How they work

- **Charter:** start a project at a station by paying a one-time credit fee, placeholder 1 credit per 100 Mass the project needs. Then a project site appears at the chosen star, body, or cluster.
- **Delivering:** bring the listed materials and parts to the site and unload them. Only the listed items count, and they count by Mass. Whole bodies don't count. Refine or craft first.
- **Progress:** each project has a progress bar. Delivered Mass is never lost, so you can finish in many trips.
- **Scale:** a project's Mass need is meant to be big. A moon-sized haul is a single project's worth of delivery, so projects only make sense once you can move big bodies.

| Project | Where it's built | Mass needed | Materials |
|---|---|---|---|
| Dyson swarm | A star | No fixed total, it keeps scaling | Glass, Circuit board, Silicon, Solar generator parts |
| Star lifter | A star | About 800 million | Steel, Titanium alloy |
| Orbital shipyard | A moon or planet | About 100 million | Steel, Armor plating |
| Mass driver | An asteroid cluster | About 50 million | Steel, Superconductor coil |
| Celestial engine | Any body | 20% of the body's Mass | Titanium alloy, Ceramic tile, Propellant |
| Great vault | Any station | About 150 million | Steel, Armor plating |
| Garden world | A planet | 5% of the planet's Mass | Water ice, Ammonia, Regolith |

### Dyson swarm

- **Not all or nothing.** Every Mass you deliver adds to the bonus, with no total to hit. Each doubling of delivered Mass adds a fixed amount, so early deliveries are noticeable and later ones need much more.
- **Placeholder curve:** Solar generator output goes up 5% for each doubling of delivered Mass, starting at 1,000 Mass.

| Delivered Mass | Solar output bonus |
|---|---|
| 1,000 | +5% |
| 1 million | +50% |
| 1 billion | +100% |
| 5 billion | +111% |

- **Scope:** one swarm per star. The bonus applies to every Solar generator that gets its power from that star, on all your ships and outposts.
- **Why build it:** converters use 1 GW each, so big converter chains need a lot of power. A swarm raises every Solar generator's output with no fuel to supply.

### Star lifter

- **Needs:** about 800 million Mass of Steel and Titanium alloy, built at a star.
- **Gives:** a steady trickle of Hydrogen, Helium, and Helium-3 collected in a tank at the lifter. Dock there and take what's gathered, with no Scoop needed. Helium-3 is the Fusion generator's fuel.
- **Placeholder rates:** 100 Mass per second of Hydrogen and Helium, 1 Mass per second of Helium-3. At 12 credits per Mass, Helium-3 alone is worth about 43,000 credits an hour.
- **Limits:** the tank has a cap, so it needs collecting regularly. One lifter per star.

### Orbital shipyard

- **Needs:** about 100 million Mass of Steel and Armor plating, built around a moon or planet.
- **Gives:** ships docked at the shipyard build much faster, placeholder 10x faster, and don't run out of Builder drones. It's the place to build big ships and big blocks.
- **Also:** ships can park there.

### Mass driver

- **Needs:** about 50 million Mass of Steel and Superconductor coil, built in an asteroid cluster and linked to a Cargo station.
- **Gives:** drop an asteroid into the driver and it launches the body at the linked Cargo station. You get paid the Cargo station rate (0.8x), with no hauling needed.
- **Asteroids only.** It only accepts bodies in the Asteroid range, up to about 100,000 Mass. Moons and bigger are too heavy for it.
- **Why build it:** it turns an asteroid cluster into a place you can work from without ever leaving. Hauling bigger bodies stays a job for your own Cargo bays.

### Celestial engine

- **Needs:** a fixed share of the body's Mass in Titanium alloy and Ceramic tile, the Thruster materials, plus Propellant to burn. Placeholder: hardware is 20% of the body's Mass.

| Body | Mass | Hardware needed |
|---|---|---|
| Large asteroid | 100,000 | 20,000 |
| Moon | 10 million | 2 million |
| Large moon | 100 million | 20 million |
| Planet | 10 billion | 2 billion |

- **Gives:** the body can move under its own power. Because the cost is a share of the body's Mass, it moves at the same acceleration whatever its size.
- **Uses:** put a moon next to a station, or move a body into a star.
- **Open:** does the attached body's Mass count toward your rank? It's a fun fit with "technological celestial body", but see Open questions.

### Great vault

- **Needs:** about 150 million Mass of Steel and Armor plating, built at a station.
- **Gives:** shared storage for matter and parts. Any of your ships parked at the vault can deposit or withdraw straight away, with no Transport bay or launch cost.
- **Capacity:** placeholder 10x the Mass built into it, which is 1.5 billion at the base cost.
- **Also:** it makes a good hub for a fleet, so one ship can mine while another builds from the shared stock.

### Garden world

- **Needs:** 5% of the planet's Mass delivered as Water ice, Ammonia, and Regolith. A 100 million Mass planet takes 5 million, and a 10 billion one takes 500 million.
- **Gives:** the planet becomes a station-world with its own Trade stock and quests, and it pays you a passive credit income.
- **Placeholder income:** the delivered Mass divided by 10,000, per minute. A 5 million Mass garden pays 500 credits a minute, so it takes hundreds of hours to pay itself back.
- **Why build it:** it's the most visible way to turn a planet into something that's yours.

---

## Credit sinks

### Specialized producer auctions

Specialized producers can't be built, and only come from quest rewards or the very rare survey derelict. Let them show up for sale.

- **Where:** a Quest or Trade station occasionally lists one for sale. The listing lasts a set time, placeholder 1 real hour. If you miss it, it's gone, and another appears later at some other station.
- **Price:** about 25 hours of the producer's output at full value. A 1-block producer makes 0.1 Mass per second, so it earns 360 times the material's price per hour.

| Producer | Credits per Mass | Output per hour | Auction price |
|---|---|---|---|
| Helium-3 | 12 | 4,320 | 108,000 |
| Cryonite | 20 | 7,200 | 180,000 |
| Pyrium | 20 | 7,200 | 180,000 |
| Voidglass | 25 | 9,000 | 225,000 |
| Moovium | 28 | 10,080 | 252,000 |
| Starsteel | 64 | 23,040 | 576,000 |
| Neutronium | 78 | 28,080 | 702,000 |
| Gravitite | 78 | 28,080 | 702,000 |

- **Stacking:** each producer of a material you already own costs more, placeholder 1.5x per copy, so a second Moovium producer is 378,000.
- **Open:** the output per hour ignores the input cost, which is about a tenth of the price. Supply is still the limit, since a producer only makes 0.1 Mass per second per block.

### Survey charts

A chart reveals what's in a region beyond your Sensor array's range, including bodies, stations, and derelicts, so you know where to go before you burn fuel on it.

| Chart | Reveals | Placeholder price |
|---|---|---|
| Local cluster | The nearby cluster | 250 |
| Regional | The whole region | 2,500 |
| Deep | The next region across a gap | 25,000 |

- **Modifiers:** pay more for a chart that shows composition, not just position, or for one filtered to bodies with a Rare element in them.
- **Where:** sold at Trade stations.
- **Why it matters:** the gaps between regions are long, and a Deep chart tells you whether the Hyperdrive trip is worth taking.
- **Seed:** since the universe is generated from a seed, a chart is just the region's data revealed early, so it needs no extra storage.

### Black market blueprints

A Trade station's blueprint stock rolls higher tiers less often. The black market skips the wait.

- **What:** a listing of 1 to 3 high-tier blueprints, chosen when the station is made, and available right away.
- **Price:** 3x a normal blueprint, so 30x the part's price at that tier.
- **Example:** a tier 5 Grinder is 13 wide, 2,197 blocks, about 34,700 credits. A normal blueprint is about 347,000, and the black market asks about 1,040,000.
- **Where:** a rare listing at Trade stations, or a way to use one of their 3 locked slots.

### Commission a body

Pay a station to bring a body to you when there's nothing good nearby.

- **Pick:** a body size, up to 2 elements, and a natural material. The rest of the composition is random.
- **Price:** 1.5x the body's value (see `ECONOMY.md`, Body value). A 1,000 Mass asteroid of that mix is worth about 1,440, so it costs about 2,160.
- **Delivery:** it arrives after a real-time delay, placeholder 10 minutes plus 1 minute per 10,000 Mass, capped at 8 hours. It shows up parked near the station.
- **Why it isn't a loop:** you pay 1.5x the value and can only sell it for 0.8x, so it never pays for itself. It buys time and a guaranteed element.
- **Limit:** asteroids and small moons. Planets and stars can't be commissioned.

---

## Open questions

- Is the Dyson swarm bonus curve right, and should there be a soft cap?
- Should there be a cap on how much Mass one delivery can add to a project, so a single trip can't finish it?
- Does the Celestial engine's body count toward your rank? If it does, a moon with an engine makes you a Moon.
- Can there be more than one Great vault, and if so, do they share stock?
- Does the Mass driver need electricity, and does it pay the Cargo station rate or full value?
- How long should a commissioned body take, and should a Garden world's income pay out while you're away?
