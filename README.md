# gun-levels-data

Live data for **Gun Levels** (VM//DEV), a Battlefield 6 weapon mastery tracker.
The app downloads `gun-data.json` from this repo each time it opens, so new guns,
renames and updated builds show up without reinstalling. Your own levels and
unlock logs are stored on your computer and are never touched by this file.

## gun-data.json

| Field | Meaning |
|---|---|
| `schema` | Format version (1). The app ignores files with a schema it doesn't know. |
| `updated` | Date of the last data change (YYYY-MM-DD). |
| `maxLevel` | Weapon mastery cap (50 = Elite badge). |
| `through` | Latest season covered. |
| `buildSource` | Where the builds and unlock levels came from. |
| `changes` | Short notes about the latest update, shown in the app. |
| `guns` | One entry per gun (below). |

Each gun:

- `name`: exactly as shown in game
- `cls`: `ar`, `carbine`, `smg`, `lmg`, `dmr`, `sniper`, `shotgun` or `sidearm`
- `season`: 0 = launch, otherwise the season it was added
- `build`: recommended build as `Slot=NAME@level;Slot=NAME@level;…` where level is the
  weapon level that unlocks the part (`0` = default, `S` = Battle Pass / store unlock),
  or `null` if no build is published yet
- `renamedFrom`: optional list of old names, so saved levels carry over after a rename
- `note`: optional short note shown on the gun

Slots: Scope, Muzzle, Barrel, Underbarrel, Magazine, Ammunition, Ergonomics,
Top Accessory, Right Accessory, Left Accessory, Optic Accessory.

The app rejects a file that doesn't match this format and keeps its saved data,
so a bad edit can't break it.

Updated weekly by a scheduled task that checks EA patch notes and current builds.
