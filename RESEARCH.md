# Game research (checked 14 December 2026)

From community wikis and fan sites. They disagree in places and many pages are older than v1.1.
**Verify every number in game before the app relies on it.**

## Update v1.1 (9 December 2026)
- Coal Power Plant fully remodelled, with a new coal moisture mechanic
- Turbine ratios and power calculation rebalanced
- New modular Gas Turbines
- Heat Exchanger loses less heat
- Old worlds must be migrated to get it, so v1.0 and v1.1 players both exist

Older CPP guides are out of date. Source: https://industrialist.miraheze.org/wiki/Update_Logs

## Pipes and parts

| Owner's name | In-game name | Price | Speed | Notes |
|---|---|---|---|---|
| Normal pipes | Short Pipe (Tier 1) | $2 | 6/s | |
| Normal pipes | Pipe2, Long Pipe2 (Tier 3) | $50 to $650 | 120/s | |
| Pipe section | Pipe Section | $2 to $100 | by tier | |
| Junctions | Pipe Junction | $2 to $100 | by tier | Splits evenly across outputs |
| Overflow Gate | Item Overflow Gate / Overflow Gate | $1,000 | 120/s | Second output only when main is full |
| (splitter) | Item Valve Control / Valve Control | $5,000 | 120/s in, 60/s bypass | Sends a set % out the side |
| Pipe Valve | Pipe Valve | $4,000 | 60 L/s | Opens or blocks flow |
| Cold Bypass Pipe | Cold Bypass Pipe | $5,000 | 60/s | Liquid colder than the set temperature leaves by the bypass |
| Intersection | Pipe Intersection (Tier 3) | $4,000 to $5,000 | 120/s | Two lines share one spot |
| Large Liquid Pipes | Large Fluid Pipe | $25,000 | 12,000 L/s | |
| Conversion adapter | Large Fluid Pipe Conversion | $125,000 | 120 L/s small side, 12,000 L/s large | Needs power |
| Item Passthrough | Large Fluid Pipe Item Passthrough | $50,000 | items 120/s | Items cross a large pipe |
| Liquid Passthrough | Large Fluid Pipe Fluid Passthrough | $50,000 | small 120 L/s | Small fluid pipe crosses a large one |
| Large Intersection | Large Pipe Intersection | $200,000 | 12,000 L/s | |

Sizes are given in two units that differ by a factor of two, so measure them in game.

Sources:
- https://industrialist.fandom.com/wiki/Pipes
- https://industrialist.miraheze.org/wiki/Pipes
- https://en.namu.wiki/w/Industrialist(Roblox)/%EA%B8%B0%EA%B3%84/%ED%8C%8C%EC%9D%B4%ED%94%84
- https://industrialist.fandom.com/wiki/Valve_Control

## Quantum piping and clipping
- Contents move node to node. Nodes must be the same type (item, fluid, large fluid).
- Range for the output end is reported as 3 studs; another reading gave 3 tiles. Test it.
- Nodes on the same model can connect without that limit.
- Clipping overlaps building hitboxes; bigger buildings allow more.

Source: https://industrialist.fandom.com/wiki/Building_System

## Power and wiring
- Wire types do not mix: MV, HV and Data (signal only). A HV Transformer turns MV into HV.
- Poles: LV, Small MV, MV, Advanced MV, HMVT, HV.
- LV Pole: $5, 10-tile range, 2.4k MF/s on each of 2 nodes. MV Pole: $80, 60k MF/s total.
- HV Pole: each output wire carries up to 120M MF/s (from an old CPP guide).

Source: https://industrialist.miraheze.org/wiki/Guide_to_Power_Sources

## Difficulty
Normal, Hard, Impossible, Impossible², plus Sandbox. Insane was removed in v1.0.
Impossible and above cannot research renewables, batteries, advanced drills, electricity poles, gold silos or scrubbers.

Source: https://industrialist.miraheze.org/wiki/Game_Difficulties

## Pollution and scrubbers
- Pollution is measured in % per hour.
- Scrubber: uses 15k MF/s; turns 2 L of water into 4 L of residue every 4 s.
- Removes per hour: Water 3.24%, Filtered 3.57%, Distilled 6.29%. Feeding it residue adds 6.48%.
- Residue must go somewhere (storage). Burning it pollutes heavily.

Source: https://industrialist.miraheze.org/wiki/Scrubber

## Power options
- **Modular Diesel Engine** (owner's "Moduler Diesel Generator"): built from modules; up to about 3M MF/s per 32-cylinder engine.
- **Diesel Generator:** $4,500; 55.2k to 90k MF/s depending on fuel.
- **Large Diesel Engine** (owner's "Large Diesel Generator"): 5M to 6M MF/s; needs diesel, machine oil and water. Price listed as $100,000 in one source, $1,000,000 in another.
- Others: Solar, Wind, Coal Generator, Compact Coal Power Plant, Firebox, Boiler with turbines, Geothermal, Gas Burner, Coal Power Plant, Nuclear Power Plant, Gas Turbine (v1.1).

## Existing tools (check before building)
- Production Calculator by Pollywrath: recipes, machines, research and a ratio optimizer. Code is MIT licensed; data has separate terms. https://github.com/Pollywrath/Industrialist-Production-Calculator
- Industrialist-calculator by Orangetleman: chains, machine counts and power from your research tree; wiki data (CC BY-SA). https://github.com/Orangetleman/Industrialist-calculator
- Industrialist Planner: grid builder with pipes and poles; its menu has Generator and Gallery pages (not tested). https://industrialistplanner.netlify.app/

## Data
- List of all research in the game: https://industrialist.miraheze.org/wiki/Module:RS/Data
- Check the wiki licence and credit it.
