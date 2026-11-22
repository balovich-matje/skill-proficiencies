# Skill Proficiencies

**Do things, get better at them.** Fifteen skills level from 0 to 100 through ordinary vanilla play — mine, chop, fight, brew, enchant — and every level passively makes you better at that same activity. mcMMO spirit, vanilla-plus rules: no new ores, no gated gear, and every bonus stacks **additively** with your enchantments (a Fortune II pickaxe at Mining 60 digs like Fortune V).

A new tab in your inventory opens the skills screen:

![The Skills bookmark on the survival inventory](https://cdn.modrinth.com/data/d4TtjlpN/images/6b29b204546d8ce12815e105a5b5b02268ee622e.png)

No wiki needed — every skill tells you exactly what trains it and what it currently gives you:

![The Skills screen, each skill listing its XP sources](https://cdn.modrinth.com/data/d4TtjlpN/images/9ecb3d05d7312b98ef78c61c21967c24d0f38827.png)

## ⛏ Mining

![Mining at Level 100: +100% break speed with pickaxes, +5 Fortune](https://cdn.modrinth.com/data/d4TtjlpN/images/042498038cc104f89f5d93f27119035a74e7c78e.png)

![Levelling Mining by mining a copper vein](https://cdn.modrinth.com/data/d4TtjlpN/images/d43ffb53d7f9a8368951b62ebd4b378af6b4fb17.gif)

## 🏹 Archery

![Archery at Level 100: -30% draw time, arrows ricochet to two extra targets](https://cdn.modrinth.com/data/d4TtjlpN/images/c447df98d178317254b33e35535bd11fe141e192.png)

![An arrow ricocheting between skeletons at Archery 100](https://cdn.modrinth.com/data/d4TtjlpN/images/a2382c93f0a594b1b188c67b2739567a82dd28cf.gif)

## All fifteen

**Gathering** — Mining, Woodcutting, Harvesting, Excavation, Fishing

**Combat** — Combat, Arms Mastery, Archery, Defence

**Movement & stealth** — Acrobatics, Athletics, Sneaking

**Artisan** — Smithing, Alchemy, Enchanting

### Every skill in one line

- **Mining** — mine faster with pickaxes and get more from ores.
- **Woodcutting** — chop trees faster, and get more logs.
- **Harvesting** — farm faster, and get bigger crop yields.
- **Excavation** — dig faster with shovels and get extra drops.
- **Fishing** — fish faster and catch better loot.
- **Combat** — hit harder with any weapon, and get more mob drops.
- **Arms Mastery** — swing melee weapons faster, with stronger sword sweeps.
- **Archery** — draw bows faster, and ricochet arrows between enemies.
- **Defence** — gain extra max health and armor toughness.
- **Acrobatics** — take less damage from falling.
- **Athletics** — sprint faster and use less hunger.
- **Sneaking** — hostiles spot you from closer, and you hit harder while unnoticed.
- **Smithing** — chance to get materials back when crafting gear, and extra ingots when smelting.
- **Alchemy** — chance to keep the ingredient when brewing.
- **Enchanting** — enchanting costs fewer levels and can roll higher enchantment levels.

## Pairs well with Archetypes

Want classes on top of your skills? [Archetypes](https://www.curseforge.com/minecraft/mc-mods/archetypes-rpg) adds three RPG classes with skill trees, spells and new weapons, and its spellcasting shows up as a skill here. Neither mod requires the other.

## Details

- **Multiplayer-ready** — all skill logic is server-authoritative; progress is per-player and survives death and restarts.
- **Configurable** — bonuses, XP rate, the HUD and an optional higher level cap (Mod Menu + Cloth Config on 26.x, a JSON file everywhere).
- **In-game feedback** — a skill XP bar below the vanilla one for your held tool, plus advancement-style level-up toasts.
- **For mod developers** — register your own skills through the `specialities:skills` entrypoint and the engine gives them the same XP curve, HUD and skills-screen row as built-ins. See the [architecture docs](https://github.com/balovich-matje/skill-proficiencies/blob/main/docs/ARCHITECTURE.md).

[Source](https://github.com/balovich-matje/skill-proficiencies) · [Issues](https://github.com/balovich-matje/skill-proficiencies/issues)

*Formerly called **Specialities**.*