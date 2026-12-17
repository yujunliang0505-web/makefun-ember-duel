# Ember Duel — Make the Best Card Game

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/yujunliang0505-web/makefun-ember-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/yujunliang0505-web/makefun-ember-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An entry for the [make.fun bounty](https://make.fun/bounty/best-card-game-20261218-0000)
"Make the best card game".

## The game

**Ember Duel** is a tiny card battler against the Ash Witch. Both
heroes start at 20 life; each turn grants a mana crystal (up to 6)
and a fresh card. Click a glowing card to play it — creatures strike
for their attack, Fireball and Spark burn, Healing Rain restores,
Moon Owl draws. Press End Turn (or Space) and the Witch answers with
her strongest affordable cards. First hero to 0 life falls; victory
and defeat screens close the duel, with one-click rematch.

Original names, art (emoji), and rules; no commercial game copied.
Keyboard (Space) and mouse, static files, no network.

## Run it

Open `game/index.html` in a desktop browser, or hand the entry in:

    node main.ts

which copies `game/` and `screenshots/` to `/output` and writes
`/output/dossier.json` with the vendored make.fun library.

## Layout

- `main.ts` - entrypoint (Node 22+, standard library only)
- `vendor/makefun-game.ts` - the kit's library, unchanged
- `game/index.html` - the whole game, one static file
- `screenshots/` - title, table, victory and defeat renders
- `LICENSE` - MIT
