# The Last Carrot

A small, self-contained lane tower defence game for Android. Hungry critters march down the garden path and there is one carrot left. Build towers, upgrade them, hold the line.

**No permissions. No ads. No trackers. No network access. No bundled assets.** Every sound is synthesised on the device and every picture is drawn in code.

[Get it on F-Droid](https://f-droid.org/en/packages/io.github.acidefluorhydrique.carrot/) · [GitHub releases](https://github.com/AcideFluorhydrique/carrot/releases) · [Source](https://github.com/AcideFluorhydrique/carrot) · [中文說明](https://github.com/AcideFluorhydrique/carrot/blob/main/README.zh.md)

---

## The game at a glance

| | |
|---|---|
| **Story** | 20 levels in 5 chapters. Levels unlock in order; stars depend on how much carrot is left. |
| **Towers** | 8 towers, each upgradable twice (level 1 → 3). Each level offers only four or five of them. |
| **Enemies** | 5 kinds: thieves, sprinters, swarms, armoured ironhides, and boss overlords. |
| **Obstacles** | Tap to mark one; towers hit it only while no enemy is in range. Breaking it pays gold and frees the tile. |
| **Hard mode** | Same levels, but every wave after the first gets more enemies with more health. |
| **Endless** | Unlocks after 4-3. All eight towers, waves without end, and a nuke for emergencies. |

## Towers

| Tower | Cost | What it does |
|---|---:|---|
| 🏹 Arrow | 50 | Fast single-target shots |
| ❄️ Ice | 60 | Strong slow on one target |
| 💣 Bomb | 85 | Splash damage where it lands |
| 🌙 Moon | 75 | Gentle slow on everything in its ring |
| ☠️ Poison | 95 | Damage over time that ignores armour |
| 🚀 Rocket | 120 | Fires a shot that flies to the edge of the map, hitting everything on its line |
| ⚡ Tesla | 130 | Chain lightning that jumps between nearby enemies |
| ☀️ Sun | 110 | Pulses damage in a ring around itself |

Sold towers refund 65% of what you paid. Each tower can target the enemy that is **furthest along**, the **strongest**, or the **nearest**.

## Endless mode

Enemies gain 12% health every wave (about double every six waves), so every run ends eventually. Your score is how far you get. Every tenth wave is a boss.

The **nuke** ☢️ is endless-only:
- It wipes out every enemy on the map. Bosses lose at least half their health instead.
- It costs 800 gold, doubling with each use, and needs 60 seconds of game time to recharge.
- Nuked enemies give no gold.

## Tips

- **Rockets love straight lines.** A rocket's range only decides what it can aim at. The shot then keeps flying to the edge of the map, so place rockets at the end of a long straight stretch, lined up with it, and one shot sweeps the whole lane.
- **Area towers love the gaps between lanes.** Where the path doubles back on itself, a Sun or Moon in the middle covers two lanes at once.
- **Clear obstacles early.** They pay gold and every cleared tile is another tower slot, which matters most in endless mode.
- **Calling a wave early** pays bonus gold, which adds up when your defence is comfortably ahead.

## Contributing

- **Bugs and ideas:** [open an issue](https://github.com/AcideFluorhydrique/carrot/issues).
- **Translations:** the game ships in English, Traditional Chinese and Simplified Chinese. The [README](https://github.com/AcideFluorhydrique/carrot#translating) explains how to add another language.

The game is free software under the [GPL-3.0-or-later](https://github.com/AcideFluorhydrique/carrot/blob/main/LICENSE) licence.