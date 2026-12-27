# Tribal Hunter AP 0.13.0 — enemy checks test build

## Setup

1. **Install the mod.** Use the Steam or GOG package for your game and apply it with Delta Patcher or the mod manager. The included `gm-apclientpp.dll` and `ap-item.png` belong beside `Tribal Hunter.exe` as part of the mod installation.
2. **Edit your YAML.** Open the included `Tribal-Hunter.yaml`, set your player name and choose your settings. Give it to the person generating the world, or use it when generating your own.
3. **Connect and play.** Once the world is hosted, open Settings → Archipelago in the game. Enter the server address, your exact player name and the password if there is one. Choose Connect, then Start / Continue.

There is no installer. The game gets the seed and settings from the server and selects the corresponding save automatically. No separate AP client, seed configuration file, seed-ID editing or F8 shortcut is required.

**Delta Patcher:** apply the included `.xdelta` to your edition's vanilla `data.win`, and copy the included DLL and PNG beside the game executable.

**Mod Manager:** import the matching ModManager ZIP, enable the mod and apply it. Copy the included DLL and PNG beside the game executable as part of installing the mod; the binary patch itself does not install these two files.

**For the person generating the world:** install the matching `tribal_hunter_base.apworld` from the Host-Files download in your AP launcher, then generate and host using everyone's YAMLs as usual. Other players do not need to install the APWorld. Use one YAML per player; the host download's Enemy-Checks YAML is an alternative example, not a second file for the same player.

Enemy checks are an optional AP setting, separate from enemy replacements:

```yaml
enemy_checks: true
enemy_shuffle: true
```

Set enemy_shuffle:false to keep vanilla enemy types while retaining defeat checks. Both settings default to false in the normal template. Use the Enemy-Checks example YAML to enable both. New enemy-check seeds require this version's game patch; the host uses its matching APWorld (slot schema10). The older 0.11 client cannot read the added locations.

Each of 1,605 ordinary placed enemies has a stable check keyed by its original room and placed instance ID. This includes separate checks for identical types in the same room and across rooms. Names identify the room, approximate position, original enemy type and local number. Replacement types do not change the check's identity.

Killing or successfully swallowing the enemy collects the check. Merely capturing an enemy before a completed swallow does not count. Living enemies removed by room cleanup do not count. Respawns can still provide native XP, coins and food, but never another AP check for the same placement. Offline checks use the existing saved journal and sync on reconnect.

Boss rooms, boss helpers, summoned enemies, projectiles, special hazards and minigame actors remain outside this pool. Two enemies in the skipped opening tutorial are also excluded. The standalone enemy randomizer has no AP checks and is unchanged.

## Logic status

Enemy checks currently require access through the room's entrance graph plus all four movement abilities (Wall Jump, Ground Pound, Double Jump, Air Control). This is a conservative fallback until individual enemy-position routes are reviewed; it does not grant those items or stop you defeating enemies earlier in play. The existing room, statue-start and item-location requirements are preserved.

Keep flight_statue_shuffle enabled for this test release. The separate Castle4 gate issue reported in 0.12.0 remains awaiting route clarification.

## Verification

Steam and GOG passed native defeat, fast swallow, completed normal swallow, incomplete capture, room cleanup, respawn, saved status and offline server reconciliation tests. Six real AP generation combinations passed, including enemy checks off, vanilla enemies with checks, shuffled enemies with checks, breakable-sanity, enemizer without checks and random statue starts. Four patch archives were decoded and hash-checked against the separate compiled outputs.
