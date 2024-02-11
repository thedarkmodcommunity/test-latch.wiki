# TDM Latch Pack by Frost_Salamander and Wellingtoncrab

Tired of picking another lock or hunting for that missing key? Imagine The City is itself an elaborate lock, and _you_ are the key.

Embrace a new progression through careful exploration and navigation of the environment. 

Embrace the latch pill.

![](https://cdn-tp3.mozu.com/24645-37138/cms/37138/files/a665cfe2-c3c0-4ca3-a9ee-d89ed6087354?quality=60&max=480&_mzcb=_1703879152693)

[![Example Video](https://img.youtube.com/vi/r30m3pc2nYc/maxresdefault.jpg)](https://youtu.be/r30m3pc2nYc)

[Example Video](https://youtu.be/r30m3pc2nYc)

Included is a new entity type and scripting for a door mounted toggle lock, or "latch", as well as new CC0 assets and prefabs:
![](https://cdn.discordapp.com/attachments/830506323270697001/1206010892718833694/image.png?ex=65da742b&is=65c7ff2b&hm=40076b76f14574ee98b639e44f717b93bdc28df60b1fa3b16682f627132a5d3b&)
![](https://cdn.discordapp.com/attachments/830506323270697001/1206011735295795281/image.png?ex=65da74f4&is=65c7fff4&hm=e6f4cce19dcbf9d43d488f64b6097f12c859eb708b541a075e0c115ac7d1ff95&)

Latch Lock features:
* Supports single and double doors across all cardinal directions, as well as trap doors
* Uses the location system to handle context sensitive door and latch frob highlights
* Automatically determines the correct latch state on map start based on the target doors "locked" spawnarg
* Options for latch rotate, translate, or both with unique sound slots for each
* Supports any model or func_static

Latch Limitations
* Without use of the location system it may be possible to interact with the latch from the wrong side of the door. Use of location entities is recommended.
* AI will move through doors with an open latch, but will not interact with the latch or latched doors in the course of normal gameplay. 

## Usage

It is recommended to make use of the included latch prefabs in order to take advantage of preconfigured spawnargs for movement direction.  However, the standalone entities are also available should you need them.

### Quickstart

1. Select one of the latch_door prefabs in prefabs/doors/door_related and add it to your map.  Note that there are currently 2 flavors of latch, and they each come in a regular and small version along with a prefab for each cardinal direction.
2. Align the latch to your door. Typically one section of the latch would cover the door and the other section would cover the door frame.  In the case of a double door, the latch should span both doors.
3. **IMPORTANT**: The latches must be placed in their closed position (similar to doors).  If using the prefabs, this will be taken care of for you.
4. Bind the latch components that cover the door to the door entity so they move with the door.
5. **IMPORTANT**: Add a target spawnarg on the latch entity for each door that it is associated with.  If it's a double door, the latch should target both doors.
6. If on map start you wish the latch start closed, set 'locked' = 1 on the door(s).  For an open latch and unlocked door, just leave the door(s) unlocked.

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

***
everything below this line to be deleted
# TDM Latch Entity

Test map for a prototype door latch entity. 

# Concept: 
Offer players a means of challenge and progression through careful exploration and navigation of the environment as opposed to things like lock picking (which at a certain point is boring) and key collecting (which can be tedious and frustrating). Offer them a way after progressing to easily return to areas they have already explored, this is sometimes referred to as the "unlockable shortcut".

This can be achieved through a "latch" style lock.

![](https://cdn-tp3.mozu.com/24645-37138/cms/37138/files/a665cfe2-c3c0-4ca3-a9ee-d89ed6087354?quality=60&max=480&_mzcb=_1703879152693)

[Concept Video](https://youtu.be/tTVMPTfJ4QU)

# Requirements:

* Must work with double and single doors
* Must only be frobable from correct aide of door
* Must be able to move latch freely between open/closed but only when door is closed
* AI cannot open/close the latch in normal play, unless this is handled via a script or path_interact
* Though latch must pass the correct flag to the door when it is unlocked so AI can move through it
* Must be able spawn in either locked or unlocked position
* Must be able to handle latch being bound to door or targeting it from frame

# Implementation Details

![image](https://github.com/thedarkmodcommunity/test-latch/assets/108145197/f6560108-808e-4d21-8adf-3c1e647d4149)




## Spawnargs




