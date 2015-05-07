# UML class diagram

![asteroids_uml](https://cloud.githubusercontent.com/assets/11420542/7516451/b8ffb1c2-f4cf-11e4-96fb-e3a3730491de.png)

The UML class diagram showcases the structure of the whole game. The game is built around 2 parentclasses to handle all the objects (SpaceObject and ObjectHandler) as well as a GameMaster class and a main class, from which everything is run.

### SpaceObject
The SpaceObject is a parent class for all moving objects within the scene (player, asteroids & bullets).
All of these objects have variables and methods in common, which are all defined in the SpacObject class. There are no SpaceObject objects.

The variables shared by all the SpaceObject children are direction (a 2D vector), shape (a slick2D shape), speed (a float) and a mirrorLimit (an integer). All variables are private, except for the mirror limit.

The SpaceObject contains getter methods - getX returns the x position of the object, getY returns the y position of the object and getShape returns the shape of the object. Likewise, the class contains similar functions for setting the speed, the direction, the x, and the y position of the objects. The class also contains a method for setting the aligment of the object as well as a function to move the object and a method to check for collision.

All variables and methods of SpaceObject are inherited by the Player class, the Shot class and the Asteroid class.

### Player
On top of the SpaceObject variables, the player class has the variables radians (float) and drag (float). The radians variable determines the rotation (direction) of the player while the drag is used to slow down the player over time.

The methods are thrust (used to move the player forward), move, rotate right, and rotate left.

### Shot
The shot class is a simple class that takes a direction and a rotation as input. It inherits all methods from the SpaceObject class but has no method of it's own.

### Asteroid


// MORE TO COME