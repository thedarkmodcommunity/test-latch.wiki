# TDM Latch Pack by Frost_Salamander and Wellingtoncrab

Tired of picking another lock or hunting for that missing key? Imagine The City is itself an elaborate lock, and _you_ are the key.

Embrace a new progression through careful exploration and navigation of the environment. 

[Embrace the latch pill.](https://github.com/thedarkmodcommunity/test-latch/releases)

![](https://cdn-tp3.mozu.com/24645-37138/cms/37138/files/a665cfe2-c3c0-4ca3-a9ee-d89ed6087354?quality=60&max=480&_mzcb=_1703879152693)

Included is a new entity type and scripting for a door mounted toggle lock, or "latch", as well as new CC0 assets and prefabs.

## Example Video

[![Example Video](https://img.youtube.com/vi/r30m3pc2nYc/maxresdefault.jpg)](https://youtu.be/r30m3pc2nYc)

***

## Images

![](https://cdn.discordapp.com/attachments/830506323270697001/1206010892718833694/image.png?ex=65da742b&is=65c7ff2b&hm=40076b76f14574ee98b639e44f717b93bdc28df60b1fa3b16682f627132a5d3b&)
![](https://cdn.discordapp.com/attachments/830506323270697001/1206011735295795281/image.png?ex=65da74f4&is=65c7fff4&hm=e6f4cce19dcbf9d43d488f64b6097f12c859eb708b541a075e0c115ac7d1ff95&)

## Overview

### Latch Lock Features
* Supports single and double doors across all cardinal directions, as well as trap doors
* Uses the location system to handle context sensitive frob highlighting of latches and doors
* Automatically determines the correct latch state on map start based on the targeted doors "locked" spawnarg
* Options for rotate, translate, or both with unique sound slots for each
* Supports any model or func_static

### Latch Limitations
* Without use of the location system it may be possible to interact with the latch from the wrong side of the door. Use of location entities is recommended.
* AI will not interact with the latch or latched doors in the course of normal gameplay. The can however use and move through doors normally when the latch is open
* Latches are not intended to be used with pickable doors, but they don't prevent lock pick functionality. Recommended you don't make the doors pickable.
* Latches which end their rotate or translate with their origin in the void will not be useable, so be aware of your model of func_statics origin.

## Getting Started

It is recommended to make use of the included latch prefabs in order to take advantage of preconfigured spawnargs.  However, the standalone entities are also available should you need them.

### Quickstart

1. Head over to the [releases](https://github.com/thedarkmodcommunity/test-latch/releases) page and download the .pk4 for the latest release. Note there are 2 different .pk4 files: both versions contain the latch assets but one additionally includes a demo map.
2. Drop the .pk4 into the root of your FM folder.
3. If you are already using custom scripts in your FM and have a `scripts/tdm_custom_scripts.script` file present in your FM folder, add  the line `#include "script/tdm_latch.script"`.  Otherwise, you don't need to do anything.
4. Select one of the latch_door prefabs in `prefabs/doors/door_related` and add it to your map.  Note that there are currently 2 flavors of latch, and they each come in a regular and small version along with a prefab for each cardinal direction.
5. Align the latch to your door. Typically one section of the latch would cover the door and the other section would cover the door frame.  In the case of double doors, the latch should span both doors.
6. **IMPORTANT**: The latches must be placed in their closed position (similar to doors).  If using the prefabs, this will be taken care of for you.
7. Bind the latch components that cover the door to the door entity so they move with the door.
8. **IMPORTANT**: Add a target spawnarg on the latch entity for each door that it is associated with.  If it's a double door, the latch should target both doors.
9. If on map start you wish the latch start closed, set `locked` to `1` on the door(s).  For an open latch and unlocked door, just leave the door(s) unlocked. Ensure the door isn't pickable: you don't need to explicitly set `pickable` to `0`, but just don't set up the other lockpick spawnargs and it will remain unpickable.
10. If using location zones, ensure that the latch sits in the zone where you want it to be frobable for the player.

### Latch Entity Spawnargs
| name | type | description | default value |
| ---- | ---- |  ----------- | ------------- |
| move_time | float | elapsed time in seconds for latch to move | dependent on latch type |
| translate | vector | direction and distance to translate latch when opening | dependent on latch type |
| rotate | vector | direction and distance to rotate latch when opening | dependent on latch type |
| frob_bias | float | sets [frob_bias](https://wiki.thedarkmod.com/index.php?title=Frobbing#Entity_Settings) on latch | 3 |
| snd_rotate | string | name of sound shader that will play during latch rotation | dependent on latch type|
| snd_translate | string | name of sound shader that will play during latch translation | dependent on latch type |
| location_aware | float | if set to 1, will use the location system to only make the latch frobable if the player and the latch are in the same location.  Setting to 0 will make the latch always frobable. | 1 |

### Location and Frob context
One problem we wanted to solve in was how to make the latch frobable from only one side of the door.  The solution we arrived on was to use the location system.  Quite simply, if the map is using location entities then _the latch will only be frobable if it is in the same location zone as the player_.

If no location entities are present, by default the latches will always be frobable on closed doors.  The location check can also be disabled by setting the spawnarg `location_aware` on the latch to `0`.

### Latch / Door Mechanics
The latch state governs the door state to a large degree.  In summary:
* In general, latch and door frobability are mutually exclusive except when the door is closed and unlocked.
* If the player is on the other side of a door with a closed latch it will be frobable but locked, indicating a potential route.
* If the player is in front of a door with a closed latch only the latch will be frobable. This is to avoid frob conflicts between the latch and door.
* When the latch is closed, the door(s) will be locked.
* When the latch is opened, the door(s) will be unlocked.
* When the door/latch is closed, AI will not be able to use the door even if they have the 'can_unlock' spawnarg set.

### AI Interaction
AI cannot interact with a door latch entity of its own volition.  It is not aware of them. However, they can open them using a `path_interact` entity.  Aside from that, if a latch is open they can interact with the door as normal.

Tips for working with AI:
* If using a `path_interact`, immediately follow the `path_interact` entity with a `path_wait` that has a short wait time.
* Place the the `path_corner` for the `path_interact` well away from the door so the door doesn't hit the AI when they open it.
* Be aware that the location check does not apply to AI; they will be able to frob latches through walls and doors.




