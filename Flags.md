# Introduction
Flags are attributes applied to zones to control various aspects of gameplay within the zone, such as preventing building or blocking damage.

# Basics
Flags are set per zone and control specific behaviors, such as:

Preventing damage.
Disabling building.
Disabling vehicle damage.

## Available Flags

`nodamage`

`nobuild`

`nocraft`

`novehicledamage`

`noitemtake`

`nocarjack`

`nosiphon`

`nohook`

`nolockpick`

`noraid`

## Flag Packs
Flag Packs are collections of flags that can be applied all at once to a zone. Examples:

`safezone`: Includes flags for no damage, no vehicle damage, and no raiding.

`nopvpzone`: Includes nodamage and novehicledamage.

Flag packs are added the same way as individual flags but apply multiple flags at once.

## Flag Override Permissions
Give the players any of these permission to bypass the zone flag, the permission starts with `uZones.override.` and then the flag name, so they are pretty self explanatory.

Permissions:

`uZones.override.nodamage`

`uZones.override.nobuild`

`uZones.override.nocraft`

`uZones.override.novehicledamage`

`uZones.override.noitemtake`

`uZones.override.nocarjack`

`uZones.override.nosiphon`

`uZones.override.nohook`

`uZones.override.nolockpick`

`uZones.override.noraid`