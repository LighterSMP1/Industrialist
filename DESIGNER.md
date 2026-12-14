# Factory Layout Designer

The owner's exact words are in [REQUIREMENTS.md](REQUIREMENTS.md). This file organises them.
"Game note" comes from [RESEARCH.md](RESEARCH.md). "Suggested" is not yet approved.

The user creates a layout their own way, with their own customisation.

## Step 1: Mode and search time

| Mode | Goal | Time the user can choose |
|---|---|---|
| Place | Most compact possible farm | 10 minutes to 24 hours |
| Budget | Cheapest possible farm | 5 minutes to 1 hour |
| Balanced | Most balanced possible farm | 2 to 15 minutes |

The time is how long the algorithm hunts for a layout and keeps improving it.

## Step 2: Research Tree
Select a saved Research Tree. It decides which machines and parts can be used, and the game version.

## Step 3: Factory type
- Item Production Factory
- Liquid Production Factory
- Power Production Factory
- Pollution Cleaner Factory (**shown only when the tree has scrubbers unlocked**)

### A. Item Production
1. Show all items that can be produced with this Research Tree and version. User selects one.
2. Optional:
   - **Own Power:** creates power for the factory according to its power consumption. Checks the Research Tree for unlocked power methods and uses the one that fits the mode.
   - **Own Pollution Cleaner** (only if scrubbers are unlocked): works the same way.
3. User sets the Item/s output wanted. The algorithm always tries to get the "=<" output.

### B. Liquid Production
1. Show all liquids that can go through Liquid Pipes and can be produced with this tree and version. User selects one.
2. Optional: Own Power, Own Pollution Cleaner (same rules as above).
3. User sets the Liquid/s output wanted. Always the "=<" output.

### C. Power Production
1. Show all power production options for this tree and version, such as Modular Diesel Generator, Diesel Generator, Large Diesel Generator and others.
2. User selects one. Optional: Own Pollution Cleaner, always built the best way for the mode + Research Tree + *(the sentence ends here, see open point 4)*.
3. User sets the power output/s needed. The "=<" output is what remains **after** covering the power factory's own power-creating machines and the optional pollution cleaners.

### D. Pollution Cleaner
1. User sets how much pollution/s must be cleared.
2. Optional own power farm: find the best one for the total consumption (cleaners + the power farm's own use) + Research Tree + mode.
3. The "=<" cleaning is what remains **after** covering the extra pollution from the own power farm.

## Step 4: Instant Fire or Slow Fire
The user picks one.

### Slow Fire: T junctions
Line up 10 machines, each on a T junction. Machine 1 gets 50%, machine 2 gets 25%, machine 3 gets 12.5%, and so on. When machine 1 fills up, machine 2 gets more.
- Reward: simple setup, compact space.
- Disadvantage: slow startup before the farm reaches its peak Item/Liquid/Power/Pollution Cleaner per second.

### Instant Fire: percentage splitting
Fixes the slow startup. You set how much % leaves the line and how much goes straight.
Owner's wording: Overflow Gate. **Game note: the part that sets a % is Valve Control. An Overflow Gate only overflows when the main output is full.**

For 10 machines:

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Setting | 10% | 11.11111% | 12.5% | 14.2857% | 16.6667% | 20% | 25% | 33.3333% | T junction |

The T at position 9 gives 50% to machine 9 and 50% to machine 10.

- Rule for N equal machines: splitter k takes 1/(N−k+1) of what arrives; the last pair uses a T.
- Suggested, for unequal machines: share = this machine's demand / demand of this and all later machines.

## Step 5: Name and hunt
The user names the layout and starts the Layout Design Hunt.

## What the Layout Designer must be
- "very very very very very very very very very advanced"
- Improves itself while it runs and finds the best one
- Uses all of these properly: normal pipes, Pipe Section, Junctions, Overflow Gate, Pipe Valve, Cold Bypass Pipe, Large Liquid Pipes, Large Liquid Item Passthrough and Liquid Passthrough, Conversion adapter, Large Intersection
- Knows proper placement
- Knows everything, so it does not waste time

## What the result must show
- Placement
- Piping
- Wiring, node to node
- If Own Power is **not** selected: poles placed and connected to the machines, with a way out of the factory area so the player can connect that pole to external power
- Everything well maintained and proper

Suggested extras: layer-by-layer build steps, parts list and total price, net output and pollution, splitter settings, live "best so far" preview, stop-and-keep button.

## Open points
1. **"=<"**: at least the target (as little extra as possible), or at most the target? *Working assumption: at least.*
2. **Instant Fire:** use Valve Control instead of Overflow Gate? (Recommended)
3. **Balanced:** balanced between what? Suggested: space and price, equal weight.
4. **Power Production:** "mode + Research Tree +" what else?
5. **Pollution unit:** the game uses % per hour, not per second. Suggested: ask in %/h.
6. **Impossible difficulties have no poles.** Without Own Power, what should the way out be? Suggested: direct wires with the input nodes left reachable.
7. **Difficulty:** should a Research Tree also record it? (Recommended)
