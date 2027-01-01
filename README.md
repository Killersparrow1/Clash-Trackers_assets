# Clash-Trackers Assets

Images, sounds and game data for [Clash-Trackers](https://github.com/Killersparrow1/clash-Trackers), an Android home screen widget for tracking Clash of Clans upgrade timers.

## Structure

Everything is in `assets/`.

| Folder | Contents |
| --- | --- |
| `buildings`, `traps`, `decorations`, `obstacles` | Home Village and Builder Base art (`seasonal-defense` is under `buildings`) |
| `troops`, `heroes`, `pets`, `spells`, `guardians`, `helpers` | Unit images |
| `equipment`, `skins`, `sceneries` | Hero equipment, skins and sceneries |
| `capital-base`, `capital_house_parts` | Clan Capital art |
| `leagues`, `achievements`, `clan_labels`, `player_labels` | Badges and labels |
| `resources`, `magic_items`, `magic_snacks`, `chests` | Items and currencies |
| `icons`, `stickers`, `emotes`, `landscape`, `country-flags`, `logos`, `fonts`, `bot` | UI and branding |
| `sfx` | Sound effects (`.ogg`) |
| `static_data` | Game data as JSON |
| `translations` | Localised text as JSON |

`assets/manifest.json` indexes assets with their path, display name and hash.

## Building images

Building levels follow this pattern:

```
assets/buildings/<village>/<building>/level_<n>.webp
```

Example: `assets/buildings/builder-base/air_bombs/level_1.webp`

Raw file URL:

```
https://raw.githubusercontent.com/Killersparrow1/Clash-Trackers_assets/main/assets/buildings/builder-base/air_bombs/level_1.webp
```

## Credits and disclaimer

Some logos and fonts carry ClashKing branding and belong to their respective owners.

This material is unofficial and is not endorsed by Supercell. For more information see [Supercell's Fan Content Policy](https://supercell.com/en/fan-content-policy/).
