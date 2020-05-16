Using **spritegroup** is simple when it comes to creating sprite groups in-game.


(**This tutorial assumes you are only using Lua for object definitions.**)

For this example, we will just create a box.


First, you need to _freeslot_ your object type, state, and sprite needed:

`freeslot("MT_SKULLBOX", "S_SKULLBOX", "MT_SKULLBOXFRONT", "S_SKULLBOXFRONT", "SPR_BXSK", ...)`

Afterwards, define your object/states normally, along with a spawner mobj:

```
mobjinfo[MT_SKULLBOX] = {

    doomednum = 2970,
    spawnhealth = 10,
    spawnstate = S_SKULLBOX,
    speed = 8,
    radius = 32*FRACUNIT,
    height = 32*FRACUNIT,
    damage = 0,
    mass = 10,
    flags = MF_SCENERY,
}
states[S_SKULLBOX] = {SPR_NULL,A,-1,A_None,0,0,S_NULL}

mobjinfo[MT_SKULLBOXFRONT] = {

    doomednum = -1,
    spawnhealth = 10,
    spawnstate = S_SKULLBOXFRONT,
    speed = 8,
    radius = 32*FRACUNIT,
    height = 32*FRACUNIT,
    damage = 0,
    mass = 10,
    flags = MF_SCENERY,
}
states[S_SKULLBOXFRONT] = {SPR_BXSK,A|FF_PAPERSPRITE,-1,A_None,0,0,S_NULL}
```

(I intentionally leave out the side pieces because the process is the same, except for setting the side state sprite frame to B (1) )

Now that your objects are freeslotted, open a new empty map and place your object. Save the map if you haven't already. 
(The object placed should be the reference ie. MT_SKULLBOX)

Once that is finished, we can begin building an actual sprite group. 

Start by making a _MobjThinker_ hook with your object, then place **P_UpdateSpriteGroup()** inside of the hook:
```
addHook("MobjThinker", function(mo)
    P_MoveMobjGroup(mo)
end, MT_SKULLBOX)
```
(You may also place this function inside of a state action instead of a thinkframe)

Running the game with only this thinkframe will not display anything yet (or throw an error?)

Create a _MobjSpawn_ hook now. This is where you will be setting up your sprite group.

```
addHook("MobjSpawn", function(mo)
end, MT_SKULLBOX)
```
(You can choose to use _MobjSpawn_ or another way to build the group for more advanced purposes, but this is the most simple way to create an object specifically made for it.)

To start displaying anything at all, you will need to call `P_CreateMobjGroup` with its arguments filled- where 'mo' is the mobj you are setting it to:
```
P_CreateMobjGroup(mo, {...})
```
In order for the game to properly form a sprite group, the following table **must** contain the index 'mobj', and must not be named any other way.

To start, we will fill in the front mobj:
```
P_CreateMobjGroup(mo, {
    {mobj = P_SpawnMobj(mo.x, mo.y, mo.z, MT_SKULLBOXFRONT},
})
```
Without any other properties such as _offset_, _angle_, or _rotation_, the default values will always be 0 and spawn the object at the center of the reference mobj 'mo' with it's default angle.

To offset the front of the box, we want to set the offset x and y to 32 (merge these later maybe?), and leave out rotation or set it to 0. Since our object is a papersprite, its angle needs to be set to 90 for the front of it to be facing the correct way.
```
P_CreateMobjGroup(mo, {
    {mobj = P_SpawnMobj(mo.x, mo.y, mo.z, MT_SKULLBOXFRONT), offset = {x = 32, y = 32, z = 0}, angle = 90, rotation = 0},
})
```
![Front-side display in-game](https://i.imgur.com/2ZfVjce.png)


Repeat this step to add the back-side, except setting the table _offset_ to -32 and keeping _angle_ as 90.
```
P_CreateMobjGroup(mo, {
    {mobj = P_SpawnMobj(mo.x, mo.y, mo.z, MT_SKULLBOXFRONT), offset = {x = 32, y = 32, z = 0}, angle = 90, rotation = 0},
    {mobj = P_SpawnMobj(mo.x, mo.y, mo.z, MT_SKULLBOXFRONT), offset = {x = -32, y = -32, z = 0}, angle = 90, rotation = 0},
})
```
(_offset_ can be kept as 32, with _angle_ set to 270 and _rotation_ set to 180 to achieve the same result)
![Back and front sides display in-game](https://i.imgur.com/FirvKqj.png)



For the sides of the box, we need to rotate the group item to be on the side of the reference mobj. The _rotation_ variable is used to rotate the item around the reference mobj relative to its facing angle.
Set the rotation to 90 to have it placed directly to the left (?) of the reference:
```
P_CreateMobjGroup(mo, {
    {mobj = P_SpawnMobj(mo.x, mo.y, mo.z, MT_SKULLBOXFRONT), offset = {x = 32, y = 32, z = 0}, angle = 90, rotation = 0},
    {mobj = P_SpawnMobj(mo.x, mo.y, mo.z, MT_SKULLBOXFRONT), offset = {x = -32, y = -32, z = 0}, angle = 90, rotation = 0},
    {mobj = P_SpawnMobj(mo.x, mo.y, mo.z, MT_SKULLBOXSIDE), offset = {x = 16, y = 16, z = 0}, angle = 0, rotation = 90},
})
```
Repeat for the opposite side reversing the offset. Or, you can set angle to 180, and rotation to -90.
```
P_CreateMobjGroup(mo, {
    {mobj = P_SpawnMobj(mo.x, mo.y, mo.z, MT_SKULLBOXFRONT), offset = {x = 32, y = 32, z = 0}, angle = 90, rotation = 0},
    {mobj = P_SpawnMobj(mo.x, mo.y, mo.z, MT_SKULLBOXFRONT), offset = {x = -32, y = -32, z = 0}, angle = 90, rotation = 0},
    {mobj = P_SpawnMobj(mo.x, mo.y, mo.z, MT_SKULLBOXSIDE), offset = {x = 16, y = 16, z = 0}, angle = 0, rotation = 90},'
    {mobj = P_SpawnMobj(mo.x, mo.y, mo.z, MT_SKULLBOXSIDE), offset = {x = -16, y = -16, z = 0}, angle = 0, rotation = 90},
})
```
If you start the game with your map, the box sprite-group will be completed!
![Completed box](https://i.imgur.com/fK3y7KT.png)

The completed WAD can be downloaded [(here)](https://github.com/sprkizard/srb2-lua-lib/blob/master/Examples/SpriteGroupExample.wad)


TODO: make this more readable, jeez...