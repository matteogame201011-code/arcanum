# Arcanum: a giant magic mod (Fabric, Minecraft 26.4)

37 castable spells and artifacts, 5 bosses, 2 materials. Right-click to cast.

**Status:** not yet compiled or tested in game.

## Build it online (nothing to install)
1. Make a free GitHub account and a new repository.
2. Unzip, then upload everything inside the `arcanum` folder. Make sure `.github/workflows/build.yml` got uploaded
   (hidden folders are sometimes skipped; if so use "Add file > Create new file", type that path and paste the contents).
3. Open the **Actions** tab, open the latest "Build mod" run and download `arcanum-jar`.

## Or build on your PC
Install JDK 25 and Gradle 9.9, then run `gradle build` in this folder. The jar appears in `build/libs`.

## Play
Install Fabric Loader for 26.4, then put `arcanum-1.0.0.jar` and Fabric API in your `mods` folder.
All items are in the Tools & Utilities creative tab.
**Use a test world:** several spells destroy or place blocks.

## Crafting
Mana Crystal (makes 2): amethyst shard + lapis lazuli + redstone.
Each spell: a vertical column, **top = special ingredient, middle = Mana Crystal, bottom = base**.
The Archmage Sigil also needs a diamond block on each side of the top slot.
Bosses drop Void Essence, needed for the two ultimates.

| Item | What it does | Cooldown | Top | Bottom |
|---|---|---|---|---|
| Ember Wand | Fires a lance of flame | 2s | blaze powder | stick |
| Inferno Staff | A ring of fire erupts around you | 8s | magma block | stick |
| Meteor Staff | Drops meteors where you look. Destroys terrain! | 20s | tnt | stick |
| Phoenix Feather | Full heal, fire immunity and flight-like leaps | 60s | golden apple | gold ingot |
| Frost Wand | A freezing beam | 2s | snowball | stick |
| Blizzard Staff | Freezes everything around you | 15s | blue ice | stick |
| Frostwalk Charm | Turns nearby water into ice | 5s | packed ice | gold ingot |
| Storm Rod | Calls lightning where you look | 4s | lightning rod | stick |
| Tempest Staff | Eight lightning bolts and a thunderstorm | 25s | copper block | stick |
| Gale Fan | Blasts enemies into the sky | 7s | feather | gold ingot |
| Blink Shard | Teleport 10 blocks forward. Aim carefully | 2s | ender pearl | gold ingot |
| Void Lance | A sonic boom that pierces 40 blocks | 10s | echo shard | stick |
| Gravity Orb | Drags all enemies to you, then crushes them | 12s | obsidian | gold ingot |
| Singularity Core | Erases a small sphere of the world where you look | 30s | ender eye | gold ingot |
| Recall Mirror | Warps you to the surface at 0, 0 | 60s | recovery compass | gold ingot |
| Bloom Wand | Grows a flower meadow around you | 5s | bone block | stick |
| Healing Chalice | Heals you and everyone nearby | 20s | glistering melon slice | gold ingot |
| Harvest Sigil | Feeds you and boosts your luck | 45s | hay block | gold ingot |
| Beast Whistle | Summons guardian golems | 90s | carved pumpkin | gold ingot |
| Swarm Scepter | Unleashes a swarm of bees | 45s | honeycomb | stick |
| Titan Rune | Become a giant | 5s | iron block | stone |
| Pixie Rune | Become tiny and fast | 5s | pink petals | stone |
| Restoring Rune | Return to normal size and gravity | 1s | bucket | stone |
| Moon Rune | Low gravity until restored | 5s | end stone | stone |
| Shadow Cloak | Vanish and see in the dark | 30s | phantom membrane | gold ingot |
| Tide Pearl | Breathe and race underwater | 20s | prismarine crystals | gold ingot |
| Earthshaker Sigil | Shockwave that launches nearby foes | 10s | anvil | stone |
| Bulwark Sigil | Raises a glass shield in front of you | 8s | glass | stone |
| Delver's Lens | Haste and night vision for mining | 60s | spyglass | gold ingot |
| Sun Scepter | Banishes night and storms | 60s | sunflower | stick |
| Starfall Scepter | ULTIMATE: lightning, fire and ruin around you | 60s | void essence | stick |
| Archmage Sigil | ULTIMATE: every buff at once | 180s | void essence | stone |
| Scroll of the Pyre King | BOSS: summons the Pyre King. Single use | 5s | magma cream | paper |
| Scroll of the Frost Queen | BOSS: summons the Frost Queen. Single use | 5s | powder snow bucket | paper |
| Scroll of the Storm Tyrant | BOSS: summons the Storm Tyrant. Single use | 5s | trident | paper |
| Scroll of the Grave Colossus | BOSS: summons the Grave Colossus. Single use | 5s | rotten flesh | paper |
| Scroll of the Void Herald | BOSS: summons the Void Herald. Single use | 5s | crying obsidian | paper |

## Add your own spell
Add an entry to `src/main/resources/spells.json` (each command runs after `execute as <you> at @s`),
plus a texture, `items/` and `models/item/` JSON, a name in `en_us.json` and a recipe.
