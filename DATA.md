# Data

Keep game data in files, separate from code. Keep one set per **game version**, and mark what each difficulty locks.

## Units
- Size: studs (sources mix two units; convert and verify in game)
- Items and liquids: per second
- Power: MF/s. Pollution: % per hour

## Machine format
The values below are made up to show the shape. Measure real ones in game.

```json
{
  "id": "example_machine",
  "version": "1.1",
  "size": { "w": 3, "h": 2 },
  "price": 1000,
  "requires": "example_research",
  "power": { "kind": "MV", "use": 500 },
  "pollution": 0.1,
  "ports": [
    { "x": 0, "y": 1, "side": "west", "kind": "item", "direction": "in" },
    { "x": 2, "y": 0, "side": "east", "kind": "fluid", "direction": "out" }
  ],
  "recipes": [
    { "in": { "example_ore": 2 }, "out": { "example_fluid": 1 }, "seconds": 1 }
  ]
}
```

Also needed: clipping area, max flow per part, wire limits, pole range, module rules for modular machines.

## Other records
- Research entry: id, name, part (production, energy, utility), prerequisites, unlocks, cost
- User's Research Tree: owner, name, game version, difficulty (suggested), done research
- Saved layout: owner, name, tree, mode, search time, options, machine positions, pipes, wires, splitter settings, poles, score, game version
- Hunt job: layout, status, best so far, time used

## Rankings
Compare only layouts that make the same product.
- Most compact = production per second / tiles used
- Cheapest = production per second / total build price
- Most popular = likes and saves

The server rechecks every uploaded layout before ranking it.
