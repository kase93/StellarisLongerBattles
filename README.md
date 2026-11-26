# StellarisLongerBattles

Stretches fleet engagements: delayed disengagement and self-repair, with retuned utility
components.

**Game:** Stellaris v4.0.5

## What it changes

- `common/defines/lb_defines.txt`: `COMBAT_BASE_DAYS_UNTIL_EMERGENCY_FTL = 120`, station
  self-repair `60` days, starbase self-repair `120` days.
- `common/component_templates/00_utilities.txt`: full re-declaration of the armour, shield and
  auxiliary slots with the `@armor_*`, `@shield_*` and cost/upkeep values used here.
- `common/component_templates/00_utilities_bio.txt`: the same for bio-ship components.
- `common/component_templates/00_utilities_sensors.txt`: sensors and their `@hit*`, `@sensor*`
  and `@hyperlane*` values.

Raising the emergency-FTL delay and slowing station repair means fleets cannot simply jump out or
regenerate between engagements, so battles run longer before one side disengages.

## Notes

- Full-file overrides of vanilla component templates. Any component mod editing the same files
  conflicts, and its stats will not be merged.
- Tuned against Stellaris `v4.0.5`, as declared in `descriptor.mod`.

## Installation

Copy the folder into the game's user mod directory and enable it in the Paradox launcher:

```
%USERPROFILE%\Documents\Paradox Interactive\Stellaris\mod\<FolderName>\
```

`descriptor.mod` must stay at the root of the folder.

## License

Released under the MIT License (see `LICENSE`). Game assets, vanilla script files and trademarks
remain the property of their respective owners; only the changes made here are MIT.
