# Layout engine

What it must do is in [DESIGNER.md](DESIGNER.md). This file is the suggested way to build it.

## Pipeline
1. **Load the rules** for the tree's game version and difficulty: only unlocked machines and parts.
2. **Balance the whole factory at once** with a linear / mixed-integer solver: product, own power, own scrubbers, their fuel and water, their power and pollution. Power and scrubbers feed each other, so solve them together. Output is net of self-use.
3. **Place** machines: position, rotation, module counts for modular machines, splitter style.
4. **Pipe**: A* pathfinding, rip-up and reroute, intersections, quantum piping, clipping if allowed. Use large pipes and conversion when a line exceeds 120/s.
5. **Wire and pole**: node to node; poles with a way out when there is no own power.
6. **Simulate and validate**: right node types, every input fed, no limit exceeded (pipes, valve bypass, Pipe Valve, Cold Bypass, wires), temperatures, power and pollution balance.
7. **Improve** until the time is up.

## How it keeps improving
- Always holds the best valid layout, so the user can stop early
- Large neighbourhood search: remove part of the layout and rebuild it better
- Many searches in parallel that share good pieces
- Learns which kinds of change help and tries them more
- Saves solved blocks (such as a splitter row) and reuses them in later hunts
- Exact solver for small blocks

## Not wasting time
- Reject impossible moves early (locked part, wrong node type, over limit)
- Compute a lower bound on space or price; stop early if the best layout reaches it

## Scoring
- **Place:** footprint area, then price
- **Budget:** total price, then area
- **Balanced:** area and price, each divided by the best known, then added
- Invalid layouts are never shown

The result is the best layout found. It is proven best only if it reaches the lower bound.

## Milestones
1. Two machines and one pipe
2. A short chain placed by hand and validated
3. Automatic search for that chain
4. Splitters (Slow and Instant Fire), poles and wiring
5. Own Power and Own Pollution Cleaner
6. CPP core on v1.1 rules
7. Full CPP supply chain
