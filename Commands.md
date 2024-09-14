# Introduction
Commands in uZones allow you to manage zones, nodes, and flags easily in-game. 

## Permissions
uZones.manage – Allows the execution of `/uzones`.

## Command List

### Zone, Node and Flag Management

`/uzones add <zone/node/flag> <zoneName> [flag/flagPack]`

Adds a new zone, node, or flag. If adding a node, it will be added at the player's current position.

`/uzones remove <zone/node/flag> <zoneName> [nodeNumber/flag/flagpack]`

Removes a zone, node, or flag. If removing a node, specify the node number.

`/uzones replace <zone/node> <zoneName> [newZoneName/nodeNumber]`

Replaces a zone name or node.

`/uzones json refresh`

Refreshes the script's json file if you made any direct changes to it, tho everything can be handled through commands

### Visualization and Teleportation

`/uzones visualize nodes <zoneName> <on/off>`

Visualizes the nodes of a zone using barricades.

`/uzones tp <zoneName> <nodeNumber>`

Teleports the player to a specific node in a zone.

### Miscellaneous

`/uzones getpos`

Retrieves the player’s current position.

## Example Usage
To create a zone and add nodes:

`/uzones add zone MyZone`

Stand at the desired location and use:

`/uzones add node MyZone`
Repeat step 2 for additional nodes.