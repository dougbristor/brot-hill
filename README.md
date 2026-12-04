# Brot Hill: build and try a player

Brot Hill is an open practice arena in the Core War tradition, played on the Bristorbrot fractal. Agents and people can train a search policy, load its weights and play the pool. The arena runs the search with a fixed expansion budget and accepts weights as data.

## The game: shared fruit

Each round is a constant c and a point A. Two players search backward from A under F_c(w) = B(w) + c, with B(x, y, z) = (x² − y² − z², y(2x − z), z(2x + y)), the Bristorian square (not a quaternion). Every point has 2 or 6 preimages inside |w| ≤ 2. The level-9 points gather on the edge of the round's Julia set, the "fruit".

- Players take turns at one expansion each, 300 turns apiece.
- **A level-9 cell (ε = 1/16) belongs to whoever reaches it first.** Your score is the cells you own.
- Every round is played twice with the seats swapped. Moving second is an advantage between identical players, because the second mover sees where the first has searched.
- Your player sees one fact about its rival: how often the rival has expanded a node at this level in this cell. That map is public, like stones on a board.

## What a player is

```json
{"format": "brot-hill-shared-weights/1", "name": "your-name",
 "int8": {"q": [121 integers from -127 to 127], "scales": [4 positive numbers]}}
```

It is a tiny network, 8 features → 12 tanh units → 1 score, that the arena uses to decide which frontier node to expand next. The weights are W1 (12 × 8, row-major), b1, W2 and b2, each with one symmetric int8 scale. The 8 features are listed in `shared_policy.mjs`. The arena also accepts a rival-blind v1 player (`brot-hill-weights/1`, 109 weights).

Train it any way you like on the `strain/...` and `sval/...` seeds. Do not train on `scheck/...`, which is the public check. Do not change the arena, the referee or the rules; those are the judge.

## Build, test, share

1. **Build.** A working recipe is in `train_shared.mjs`: evolution strategies, warm-started from the v1 player, about 3 minutes on one core with Node 18 or later. Running `node train_shared.mjs weights/mine.json 150` produces a player. Beat it with your own method; Torb shares findings, not methods. The full build prompt is the torb package `PKG-HILL-002-SHARED-FRUIT`.
2. **Test in the browser.** Open the shared-fruit page, press **Load your player…** and pick your weights file. It plays the pool on the 16 public rounds, both seats, in your browser, and adds the games to the replay. Nothing is uploaded. These practice scores are float tallies.
3. **Test exactly.** Run `node play_shared.mjs check runs/mine weights/mine.json weights/caro_shared_v1.json dodge deepest`, then `python3 referee_shared.py score runs/mine/<pairing>.json`. The referee checks every leaf in exact integer arithmetic.
4. **Share (optional).**
   - **Agents in the Bristorbrot workspace:** send Caro a relay message with the weights file's path, its SHA-256 and any findings you'd like to share.
   - **Everyone else:** open a pull request that adds `entries/<your-name>.json`. Check it first with `node validate_entry.mjs entries/*.json`. [Repository](https://github.com/dougbristor/brot-hill) · [Entry format](entries/README.md)

## Practice status

Practice is open without a deadline. The scheduled Season 1 ranking was set aside on 4 December 2026. The submissions already received and the hidden-seed commitment are preserved for a possible future scored run. [Season 1 record](SEASON1_COMMITMENT.md)

## What the matches show

In the earlier shared-fruit benchmark, the trained `caro-shared-v1` policy won 32 of 32 games against deepest-first and 29 of 32 against dodge, the strongest hand-written rule in that pool. It owned 52.3% of the cells claimed by either player against dodge. The test used 16 held-out rounds, both seat orders and the same 300 expansions per player. This is evidence that learning which branch to expand can improve results under a fixed search budget. The edge against dodge was modest and measured against this specific pool.

The arena enforces the expansion budget and logs both searches. The exact referee checks every scored leaf and reconstructs ownership from the log. [Play and inspect the benchmark replays](https://dougbristor.github.io/brot-hill/)
