過去の着順回数を重みにして、東風・金の間を150戦×200回試し、終わったときの段位の分布を表示するスクリプトです。

# mahjongsoul-rank-simulator

`simulator.js` simulates Mahjong Soul rank points. Each trial starts at a rank and a point total, plays 150 games, and records the ending rank. The script repeats that 200 times and prints how the ending ranks were distributed.

Each game draws a placement (1st, 2nd, 3rd, or 4th) and applies a fixed point change for that place. Every game uses East rules in the Gold room, including after a promotion.

## Run

```sh
node simulator.js
```

Requires Node.js. The file has no dependencies. A run prints several lines per game (200 trials × 150 games). Draws use `Math.random()`, so two runs differ.

## Inputs

Edit the call at the bottom of `simulator.js`. The checked-in call is:

```js
calculateRank(3, 1142, 28, 32, 20, 20);
```

```
calculateRank(rankIndex, startingPoints, first, second, third, fourth)
```

| Argument | Meaning |
| --- | --- |
| `rankIndex` | Starting rank, as an index in the table below (0–11). `3` is Expert/Janketsu ★. |
| `startingPoints` | Rank points at the start of every trial. The checked-in value is `1142`. |
| `first`, `second`, `third`, `fourth` | Non-negative integer weights for 1st, 2nd, 3rd, and 4th. Their sum must be at least 1. Each game draws one place from a list with that many copies of each place. The weights stay fixed for the whole trial. |

Inside `calculateRank`, the trial count is `200`, games per trial is `150`, the mode is `"east"`, and the room is Gold (`Rooms.go`).

### Ranks

| Index | id | Name | Starting points | Target | 4th-place penalty, East | 4th-place penalty, South |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | ad1 | Adept/Janshi ★ | 300 | 600 | 10 | 20 |
| 1 | ad2 | Adept/Janshi ★★ | 400 | 800 | 20 | 40 |
| 2 | ad3 | Adept/Janshi ★★★ | 500 | 1000 | 30 | 60 |
| 3 | ex1 | Expert/Janketsu ★ | 600 | 1200 | 40 | 80 |
| 4 | ex2 | Expert/Janketsu ★★ | 700 | 1400 | 50 | 100 |
| 5 | ex3 | Expert/Janketsu ★★★ | 1000 | 2000 | 60 | 120 |
| 6 | ma1 | Master/Jangou ★ | 1400 | 2800 | 80 | 165 |
| 7 | ma2 | Master/Jangou ★★ | 1600 | 3200 | 90 | 180 |
| 8 | ma3 | Master/Jangou ★★★ | 1800 | 3600 | 100 | 195 |
| 9 | sa1 | Saint/Jansei ★ | 2000 | 4000 | 110 | 210 |
| 10 | sa2 | Saint/Jansei ★★ | 3000 | 6000 | 120 | 225 |
| 11 | sa3 | Saint/Jansei ★★★ | 4500 | 9000 | 130 | 240 |

The running call plays East, so it subtracts the East penalty. South penalties are the other number stored on each rank.

### Point change for one East game in Gold

| Place | Points from the room or rank | Extra points (always applied) | Net |
| --- | --- | --- | --- |
| 1st | +40 (Gold East) | +45 | +85 |
| 2nd | +20 (Gold East) | +5 | +25 |
| 3rd | 0 (Gold East) | -15 | -15 |
| 4th | minus the current rank's East penalty | -35 | -(penalty + 35) |

`simulator.js` also defines Bronze, Silver, Jade, and Throne, each with East and South room points. The call that runs passes Gold and East.

Promotion and demotion are checked after each game's point change.

- Points at or above the current target: log a promotion, move up one rank, and set points to the new rank's starting points. At index 11 the rank stays Saint/Jansei ★★★ and points become 4500.
- Points below 0: log a demotion, move down one rank, and set points to that rank's starting points. At index 0 the rank stays Adept/Janshi ★ and points become 0.

## Output

Everything goes to stdout.

For each game, in order:

1. `Playing game n:  <n>` (`n` starts at 1)
2. `[Gold Table] At <rank name> Player placed <1-4> th.`
3. `Won <room points> points.` for 1st–3rd (3rd prints `Won 0 points.`), or `Lost <East penalty> points.` for 4th
4. A line for the extra +45, +5, -15, or -35
5. `Progress: <points>/<target> points. [<this rank's starting points>]`
6. On a promotion, demotion, or the top/bottom point reset: `Player was promoted from <old rank>` or `Player was demoted from <old rank>`, then `Player is now at <current rank>`

The progress line is printed before any rank change, so the points can sit past the target or below 0. The number in brackets is that rank's starting points from the table, which is separate from the trial's starting points.

A 1st-place game from the checked-in start (`rankIndex` 3, 1142 points) looks like this:

```
Playing game n:  1
[Gold Table] At Expert/Janketsu ★ Player placed 1 th.
Won 40 points.
Player additionally won 45 points from points in this game placing 1st.
Progress: 1227/1200 points. [600]
Player was promoted from Expert/Janketsu ★
Player is now at Expert/Janketsu ★★
```

After each trial:

```
Player started at <start rank> <start points> and ended at <end rank> <end points> after 150 games.
```

After all 200 trials:

- The highest ending rank, and how many trials ended on it (printed as `<count>out of 200 times`)
- `Average Rank:` the rank at `Math.floor` of the mean of the 200 ending rank indexes
- `Average Rank Occurrence:` how many trials ended on that floored index, out of 200
- `console.table` of the 200 ending rank indexes
