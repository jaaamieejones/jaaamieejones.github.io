# Overkill

**Old School RuneScape best in slot, boss by boss.**

Overkill ranks 52 weapon setups at 91 bosses for a maxed main with all BIS gear, and shows the winning weapon and the full gear setup for each boss. It runs the OSRS Wiki DPS calculator's own engine in your browser, so changing boosts, slayer task or defence reductions recalculates every ranking live.

**Open it:** https://jaaamieejones.github.io/Overkill/

## What's in it

| Tab | What it shows |
|---|---|
| **Overview** | Which weapons are BIS most often, BIS by content group, and the closest calls (leads under 3%) |
| **Bosses** | Pick a boss to see its BIS gear in an equipment grid, the best weapon in each style, and every weapon ranked. Select any weapon to see its gear. |
| **Weapons** | Where a weapon is BIS, its rank at every boss and its % of BIS DPS |
| **Compare** | Two or three weapons side by side at every boss |
| **Modifiers** | **Boosts:** prayer and potion per style, automatic raid potions (CoX Overload (+), ToA Smelling salts) and slayer task (Slayer helmet (i)). **Reductions:** Elder maul, DWH, Ralos, BGS, Arclight, Emberlight, Accursed, Vulnerability, Seercull and Eye of Ayak, set per boss or applied to a content group. |
| **About** | Every assumption behind the numbers |

Keyboard: `1`–`6` switch tabs, `Ctrl+F` searches bosses, `↑`/`↓` move through lists.

Your boosts and reductions are saved in your own browser and aren't shared with anyone.

## Coverage

- **Content:** God Wars, DT2 (post-quest and awakened), Wilderness, slayer bosses, solo bosses, Fight Caves and Colosseum, Chambers of Xeric, Theatre of Blood, Tombs of Amascut (300) and the Fractured Archive.
- **Weapons:** 52 melee, ranged and magic setups, from the megarares to situational picks such as Emberlight, Keris, the dragon hunter weapons and the Wilderness weapons.

## How the numbers are made

- **Engine and data:** the [OSRS Wiki DPS calculator](https://tools.runescape.wiki/osrs-dps) engine and its item and monster data, as of 23 Nov 2026.
- **Player:** 99 in all combat stats. Defaults are super combat, ranging potion and saturated heart, with Zeal, Rigour and Augury, off task. All of these can be changed on the Modifiers tab.
- **Gear search:** for each weapon at each boss, the study tried each armour set for its style, then swapped neck, feet, ring, gloves and offhand to whatever gave the most DPS. Only items obtainable on a main are included.
- **What the figures are:** expected DPS on the main attack, with no special attacks. Ruby bolt setups are scored at 50% HP, because ruby procs scale with current HP.
- **With modifiers on:** each weapon keeps the gear chosen under the default boosts, and only DPS is recalculated.
- **What's left out:** fight mechanics, phases and protection prayers. Treat a lead under about 5% as a tie.

The full list of assumptions is on the app's **About** tab.

## Credits and licence

Overkill is built on the [OSRS Wiki DPS calculator](https://github.com/weirdgloop/osrs-dps-calc) by the Weird Gloop / OSRS Wiki team, which is licensed under the **GNU General Public License v3.0**. Overkill bundles that engine, so Overkill is also released under GPL-3.0. See [`LICENSE`](LICENSE).

Overkill is a fan-made tool and isn't affiliated with Jagex or the OSRS Wiki. Old School RuneScape is a trademark of Jagex Ltd.
