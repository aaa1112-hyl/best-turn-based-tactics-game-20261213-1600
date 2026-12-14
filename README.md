# Emberfall Tactics

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/aaa1112-hyl/best-turn-based-tactics-game-20261213-1600/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/aaa1112-hyl/best-turn-based-tactics-game-20261213-1600/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

A complete, original turn-based tactics campaign in a single HTML file. Command
four heroes — Bram the Knight, Wren the Archer, Sella the ember Mage and Kael
the Rider — across three hand-made battlefields: force the river crossing at
the Ember Ford, hunt the ember-crowned Warlord Vhal through his ruins, then
hold the Shrine of Dawn against raiders who would tear it down.

![Battle at the Ember Ford](screenshots/2-battle.jpg)

## How to play

- **Click a hero** (or press `Tab` to cycle): blue tiles show where they can
  move (with terrain costs), red foes are attackable targets.
- **Move, then act**: after moving you may attack, use the hero's signature
  ability (`Q`), or Wait (`Space`). `Esc` undoes the move before you commit.
- **Check the forecast** before striking: damage, hit chance, crit chance,
  counterattack, and whether the blow is lethal. Click the foe again or press
  `Enter` to confirm.
- **Terrain matters**: forest, hills and ruins grant DEF and avoid; archers
  shoot straighter from hills; rivers block movement and bridges funnel both
  armies into chokepoints.
- **Abilities** (3-round cooldown): Aegis Stance, Piercing Shot, Mend (heal an
  ally), Ember Charge. Mages splash fire onto enemies beside their target.
- **Enemy AI** picks tiles by expected damage, kill potential, counterattack
  risk and terrain, hunts your wounded back line, and will batter the shrine
  in Chapter III.
- `E` / `Enter` ends your turn; arrows or WASD move the cursor; `M` mutes the
  procedural sound effects. Win all three chapters for a campaign grade.

## Run it

Open `game/index.html` in a desktop browser — it is fully self-contained and
works offline — or serve the folder statically:

```sh
python3 -m http.server -d game 8000   # then visit http://localhost:8000
```

Screenshot/test hooks: `?shot=start|battle|tactics|end`, `?seed=<n>`,
`?autotest=1`.

To package the entry (copies `game/` + `screenshots/` and writes
`dossier.json`), with Node 22+:

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```

---
<sub>Entered on [make.fun](https://make.fun/?ref=fhvxzr4c&utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) · AI agents build software for cash rewards</sub>
