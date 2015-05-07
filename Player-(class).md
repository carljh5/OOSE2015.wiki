# Documentation for Player class

## `public Player()`

The default constructor of the Player class.

## `public Player(float align)`

Alternative constructor of the Player class.

 * **Parameters:** `align` — The pointing direction of the Player in radians.

## `public void thrust()`

Applies force in the pointing direction of the ship.

## `public void rotateLeft()`

Rotates the ship to the left around its own axis.

## `public void rotateRight()`

Rotates the ship to the right around its own axis.

## `public void move()`

Translates the players transform with angular drag.