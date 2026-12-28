# Godly SMP

A Minecraft Java SMP with custom "Godly" items, events and a Discord server.

## What's in this repo

| Item | Status |
|---|---|
| `GodlySMP-GoldBlack-3D.zip` (gold and black 3D resource pack) | Included |
| GodlySMP Paper plugin | Not uploaded yet |
| Godly Vault event | Not uploaded yet |

## Resource pack

Made for Minecraft Java 26.3. It only changes items that carry a Godly `item_model`, and leaves vanilla textures alone.

| Item | Model key |
|---|---|
| Helmet (3D crown that sits above the head) | `godlysmp:godly_helmet` |
| Mace | `godlysmp:godly_mace` |
| Spear | `godlysmp:godly_spear` |
| Trident | `godlysmp:godly_trident` |
| Pickaxe | `godlysmp:godly_pickaxe` |
| Elytra (with worn wings) | `godlysmp:godly_elytra` |

### Install

1. Download `GodlySMP-GoldBlack-3D.zip` and keep it zipped.
2. Put it in `.minecraft/resourcepacks`.
3. Enable it in game, then press F3+T.

### Tweaks

- Crown too high or low: in `assets/godlysmp/models/item/godly_crown_head.json`, change the second number of `display.head.translation` (positive is up).
- Tool mirrored or too big in hand: edit `display.thirdperson_righthand` / `firstperson_righthand` in that tool's model file.

## Plugin design (Paper)

This is the intended feature set. The code is not in this repo yet.

- Godly items are uncraftable and given only by admins: mace, spear, trident, helmet, elytra, pickaxe
- Godly elytra is limited to 2 on the whole server
- Godly pickaxe mines 3x3
- Normal maces get a 20 second cooldown
- Normal spear lunge gets a 5 second cooldown

## Godly Vault event design

A parkour vault event. The code is not in this repo yet.

- Three paid entry tiers: Easy, Medium, Hard, each with a different price
- Admin starts the event, and players are locked in
- 5 themed levels with checkpoints
- No fall death and no PvP
- Only the marked emerald, gold and diamond blocks can be broken
- Gateways open automatically
- Secret buttons chain across levels, and the Hard vault opens only through them
- `/undo` restores the terrain
