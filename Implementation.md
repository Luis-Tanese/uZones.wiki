# Introduction

You can implement these functions in your own script, since it uses `player.setData("zone", zoneName)` and `player.getData("zone")`

# Implementation

To trigger actions when a player enters or exits a zone, use the following event in your scripts:

```c#
event onPlayerPositionUpdated(player) {
    if (player.getData("zone").contains(zoneName) { // If the player has the zoneName in the data execute; It returns a bool
        // Custom logic here
    }
}
```

This event checks the player's position and triggers specific actions based on the zone they are in.