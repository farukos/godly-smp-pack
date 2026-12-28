# Godly SMP

By [farukos](https://github.com/farukos).

A Minecraft Java SMP with custom "Godly" items, events and a Discord server.

## What's in this repo

| Item | Status |
|---|---|
| `GodlySMP-GoldBlack-3D.zip` (gold and black 3D resource pack) | Included |
| GodlySMP Paper plugin | Not uploaded yet |
| Godly Vault event | Early version in [GodlyVault](https://github.com/farukos/GodlyVault) |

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

## Godly Vault event

A parkour vault event with three paid difficulties, five levels, secret buttons and terrain restore.
The code, download and setup guide are in [GodlyVault](https://github.com/farukos/GodlyVault).
