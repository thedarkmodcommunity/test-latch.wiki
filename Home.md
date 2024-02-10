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


* When the latch is frobable, the door(s) will not be frobable
* When the latch is not frobable, the door(s) will be frobable
* When the latch is open, the door will be frobable
* When the latch is closed, the door will be locked
* When the latch is open, the door will be unlocked
* the latch will be specified to start in the open position using the spawnarg 'open' on the latch entity
* If the latch is started in open position, it should move to the open position on map start
* If the latch is open but the door is closed, the latch must be able to be closed or the door opened.

## Spawnargs

| name | type | required | description | default value |
| ---- | ---- | -------- | ----------- | ------------- |
| move_time | float | yes | elapsed time in seconds for latch to move | 1 |
| translate | vector | yes | direction and distance to translate latch when opening | 10 0 0 |
| rotate | vector | yes | direction and distance to rotate latch when opening | 0 0 0 |
| frob_bias | float | no | sets [frob_bias](https://wiki.thedarkmod.com/index.php?title=Frobbing#Entity_Settings) on latch | 3 |
| snd_rotate | string | no | name of sound shader that will play during latch rotation | silence |
| snd_translate | string | no | name of sound shader that will play during latch translation | silence |
| location_aware | float | no | if set to 1, will use the location system to only make the latch frobable if the player and the latch are in the same location.  Setting to 0 will make the latch always frobable. | 1 |


