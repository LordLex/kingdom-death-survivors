---
title: The Custom Mods
nav_order: 11
---

# The Custom Mods

Three small mods I made for the pack. They're all on CurseForge and the pack pulls them in for you.

## KDM Compat (KubeJS Bridge)

[CurseForge page](https://www.curseforge.com/minecraft/mc-mods/kdm-compat-kubejs-bridge)

A pile of small fixes that let this many mods live together. **Each fix switches itself off if the mod it patches isn't installed**, so it's safe in other packs too. Needs KubeJS and GeckoJS.

| # | What it fixes |
|---|---|
| 1 | Adds back a KubeJS method so GeckoJS items render instead of crashing on newer KubeJS builds. |
| 2 | Renri's Quest Board no longer freezes world loads. |
| 3 | Range's Settlements raids no longer force-load far-away settlement chunks (server freeze). |
| 4 | Quality Food no longer deadlocks world generation when structure mobs roll loot. |
| 5 | Iron's Spells' Arcane Anvil JEI pages show a sample of spells instead of every spell for every item (saves around 1.5 GB of memory). |
| 6 | Maid Restaurant no longer crashes when a maid with its own brain joins the world. |
| 7 | Goety's Haunted Jug no longer crashes the server through its old Botania support. |
| 8 | Kaelo's Gems no longer crashes when a boss dies without a player kill. |
| 9 | CBC Military Supplement's torpedoes, rockets, panels and cannon parts can be placed without crashing. |
| 10 | Create: Apokinetics' gem tooltip no longer crashes the client in JEI or creative search. |
| 11 | GeckoJS shields (every KDM shield) no longer crash the server when you raise them. |
| 12 | Touhou Little Maid: Spell no longer crashes the server when chunks unload after a long teleport (Waystones, /tp). |

It also carries the **trade window** the settlement keepers use and the **Survivor's Almanac** guide book.

## KDM Bows

[CurseForge page](https://www.curseforge.com/minecraft/mc-mods/kdm-bows)

The five Kingdom Death bows as real bows: the **Cat Gut Bow** (Catarium), **Arc Bow**, **Ink Blood Bow**, **Sunshark Bow** and **Sunring Bow**. They draw, pull and fire like a vanilla bow, work with Epic Fight and a controller, and take bow enchantments. Their recipes are on the station pages.

## KDM Survivor Skins

[CurseForge page](https://www.curseforge.com/minecraft/mc-mods/kdm-survivor-skins)

Hundreds of survivor skins so your settlement doesn't look like a crowd of default players.

- **Range's Settlements settlers** get a survivor skin by job and sex (hide coats, rags, bone, skull masks, plus medieval looks). It stays the same for each settler. A skin you set on purpose is kept.
- **Without Honor NPCs:** every skin is copied into the world's skin library on server start. Use them in the NPC editor as `kdm_<name>#wide` (like `kdm_brave#wide` or `kdm_guard_f_03#wide`).
- There are also 29 named survivors in there, if you go looking.
