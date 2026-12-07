---
title: FAQ and Troubleshooting
nav_order: 12
---

# FAQ and Troubleshooting

## How much RAM?

The pack is set to **12 GB**. It's big (around 550 mods), so don't go much lower. The first launch takes a while, and the first world takes a few minutes to make.

## It's laggy

- Keep render and simulation distance around 8.
- Brand new chunks are the worst part. On a server, pre-generate the world with **Chunky**. Don't run big Chunky jobs in singleplayer, it can run out of memory.
- Big piles of mobs hurt too. If a fight turns into a mob pile, back off and let it thin out.

## I can't see anything

You're in the Plain of Faces. Hold a lantern or torch, or put one in your hotbar. See [Light](lanterns-and-masks#light).

## A boss is wrecking me

Watch for the wind-up. Every big move is telegraphed. Read its moves on the [Monsters](monsters/) pages, get better gear from easier monsters first, and bring friends. (Except for the Black Knight. It hates that.)

## I lost my guide book / Star Chart / Ledger

- **Survivor's Almanac:** book + Monster Bone.
- **Star Chart:** paper + glowstone + ink sac.
- **Settlement Ledger:** book + lantern.

## Why don't nemeses come?

Your **Lantern Hoard** isn't lit (8 lanterns within 8 blocks of the settlement banner), or the Watcher has already been beaten and the Blackout put the Hoards out.

## Why doesn't my building count?

It has to be a closed room: a roof, walls, and at least one **door**. Check the [building list](settlement#buildings) and look at the Ledger's "To Build" section.

## Op commands

For server admins and testing:

| Command | What it does |
|---|---|
| `/kdmsettle scan`, `info`, `keepers`, `reset` | Rescan the settlement's buildings, show its info, list keepers, reset its data |
| `/kdmraid next`, `info` | Force the next nemesis raid, show raid info |
| `/kdmworld check`, `roam`, `anchors`, `holy` | World checks: biome, roaming spawns, structure bosses, Holy Lands |
| `/kdmmob spawn <id>` | Spawn a pack monster (like `the_gorm`) |
| `/kdminnov list`, `event <id>` | List innovations, force a settlement event |
| `/kdmorigin grid`, `grant <trait>`, `sun`, `reset` | Survivor testing: Dragon Trait grid, give a trait, Sun tier, reset |

## Found a bug?

Tell me on the [CurseForge page](https://www.curseforge.com/minecraft/modpacks/kingdom-death-survivors). Crash reports and logs help a lot.
