# Documentation for ObjectHandler class

## `protected void runObject()`

Is called to run the methods of the ObjectHandler class.

## `private void spawnNew()`

Is called when the level is empty / completed

## `private void spawnUpdate()`

Is called when the level is NOT empty / completed

## `private void updateHeat()`

Method to update the over heat boolean as well as decrease the heat over time

## `protected boolean isImmune()`

Method to check whether the player is immune or not

 * **Returns:** Returns a boolean

## `private void spawnPlayer()`

Method for spawning player when he collides with an asteroid. The player will gain immunity for a short amount of time when spawned

## `private void mirror(SpaceObject object)`

Mirrors a SpaceObject

## `private boolean shotDecay (SpaceObject object)`

Makes sure that the shots fired will decay

 * **Parameters:** `SpaceObject` — 
 * **Returns:** boolean

## `private void updateMirror()`

Updates the mirror method for bullets, player and asteroids