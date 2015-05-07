# Documentation for SpaceObject class

## `public Shape getShape()`

Used to get the shape object for rendering.

 * **Returns:** Returns the Shape object

## `public void setDirection(float rads)`

Sets the moving direction and speed of the object.

 * **Parameters:** `rads` — The direction of the movement in radians.

## `public void setSpeed(float s)`

Sets the speed of the objects.

 * **Parameters:** `s` — The amount of speed.

## `public void alignment(float rads)`

Rotates the object Shape.

 * **Parameters:** `rads` — Rotation in radians.

## `public float getX()`

 * **Returns:** The position of the object on the objects center x-coordinate.

## `public void setX(float x)`

Sets the position of the object on the objects center x-coordinate.

 * **Parameters:** `x` — The x coordinate.

## `public float getY()`

 * **Returns:** The position of the object on the objects center y-coordinate.

## `public void setY(float y)`

Sets the position of the object on the objects center y-coordinate.

 * **Parameters:** `y` — The y coordinate.

## `public void move()`

Translates the object's transform.

## `public boolean isColliding(Shape object)`

Checks if this object intersects or is inside another object.

 * **Parameters:** `object` — The Shape to be compared to.
 * **Returns:** Returns true if the shapes intersects or is inside another object.