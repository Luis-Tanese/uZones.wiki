# Introduction

**uZones** is an extended zoning script that allows users to manage zones and nodes using a JSON configuration. The script is designed to support commands that enable adding, removing, and teleporting to nodes, as well as visualizing zones in-game. You can create zones of any shape or size, from squares to complex shapes like unicorns. It requires at least three nodes to define a zone.

!!Currently this wiki is available for version 1.3.0!!

**Note:** This script requires the [uScriptExtended](https://github.com/MolyiEZ/uScriptExtended/releases/tag/v1.6.8.0) module by MolyiEZ to work.

## Getting Started

1. **Install the uScriptExtended module** by MolyiEZ from the link above.
2. **Create the Configuration File:**
   - Path: `.../servers/yourserver/uScript/data/`
   - Filename: `uZonesConfig.json`
   - Example structure:
     ```json
     [
         {
             "zoneName": "MyFirstZone",
             "isReady": false,
             "nodes": []
         }
     ]
     ```

# Basics

## Creating a New Zone

1. Use the following command to create a new zone:
    ```bash
   /uzones add zone <zoneName>
   ```
2. Stand at the desired location in the game and use the command:
    ```bash
    /uzones add node <zoneName>
    ```
3. Add flag by using the following command:
    ```bash
    /uzones add flag <zoneName> <flag>
    ```
    More about Flags [here](https://github.com/Luis-Tanese/uZones/wiki/Flags).
    More about Commands [here](https://github.com/Luis-Tanese/uZones/wiki/Commands).

## Functionality

The nodes define the shape of a zone by creating a polygon around the nodes. You can add as many nodes as you want to create complex shapes. Each zone must have at least three nodes to work properly, but too many nodes can affect performance.

## JSON File Example

Here is an example of a zone with three nodes and a flag:
```json
[
    {
        "zoneName": "ExampleZone",
        "isReady": true,
        "nodes": [
            { 
                "x": 100, 
                "y": 50, 
                "z": 200 
            },
            { 
                "x": 150, 
                "y": 50, 
                "z": 250 
            },
            { 
                "x": 120, 
                "y": 50, 
                "z": 230 
            }
        ],
        "flags": ["nodamage"]
    }
]
```