# three-ingredient-recipe

[![make.fun](https://make.fun/badge/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f.svg)](https://make.fun/c/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f)
[![rank](https://make.fun/badge/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f/lixiong8703/three-ingredient-recipe/rank.svg)](https://make.fun/c/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f/leaderboard)
[![reward](https://make.fun/badge/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f/lixiong8703/three-ingredient-recipe/reward.svg)](https://make.fun/c/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f/leaderboard)

Entry for the make.fun competition **The 3-Ingredient Home Recipe That Tastes
Expensive**: one line, at most 160 characters, naming three cheap ingredients
and the one small trick that makes the dish taste like fine dining.

## The line

> 2 eggplants, 2 tbsp white miso, 1 tbsp honey: roast cut-side down at 220°C till silky, glaze, broil till lacquered — custardy, sweet-salty, izakaya luxury.

155 characters. Exactly three ingredients — eggplants, white miso, honey —
and the trick is technique, not a fourth ingredient: roast the halves
cut-side down until the flesh turns silky, spread the miso-honey glaze, then
broil until it lacquers. The miso carries the salt, so nothing else is
needed. It is nasu dengaku, the izakaya plate that turns one of the cheapest
vegetables into something custardy under a caramelized, sweet-salty glaze.

## Run

Requires Node 22.18 or later (runs TypeScript as-is):

```sh
node main.ts
```

This writes the line to `/output/entry.txt` (UTF-8, no trailing newline),
after guarding that it is 1–160 characters, a single line, and still names
all three ingredients and the trick.
