# UML class diagram

![asteroids_uml](https://cloud.githubusercontent.com/assets/11420542/7516451/b8ffb1c2-f4cf-11e4-96fb-e3a3730491de.png)

The UML class diagram showcases the structure of the whole game. The game is built around 2 parentclasses to handle all the objects (SpaceObject and ObjectHandler) as well as a GameMaster class and a main class, from which everything is run.

## SpaceObject
The SpaceObject is a parent class for all moving objects within the scene (player, asteroids & bullets).
All of these objects have variables and methods in common, which are all defined in the SpacObject class. There are no SpaceObject objects.

The variables shared by all the SpaceObject children are direction (a 2D vector), shape (a slick2D shape), speed (a float) and a mirrorLimit (an integer). All variables are private, except for the mirror limit.

The SpaceObject contains getter methods - getX returns the x position of the object, getY returns the y position of the object and getShape returns the shape of the object. Likewise, the class contains similar functions for setting the speed, the direction, the x, and the y position of the objects. The class also contains a method for setting the aligment of the object as well as a function to move the object and a method to check for collision.

All variables and methods of SpaceObject are inherited by the Player class, the Shot class and the Asteroid class.

### Player
On top of the SpaceObject variables, the player class has the variables radians (float) and drag (float). The radians variable determines the rotation (direction) of the player while the drag is used to slow down the player over time.

The methods are thrust (used to move the player forward), move, rotate right, and rotate left.

### Shot
The shot class is a simple class that takes a direction and a rotation as input to its constructor. It inherits all methods from the SpaceObject class but has no method of it's own.

### Asteroid
The asteroid class has the variables scale (int - the size and state of the asteroid), the xCenter (float), the yCenter (float), diffAsteroids (int - the amount of different asteroid shapes), and a 2 dimensional array of points (floats) - an array of points for each different shape.
The constructor takes a scale, a direction and a position as input.
The initPoints method returns a random, pre defined array of floats, to draw create an asteroid.

## ObjectHandler
The ObjectHandler class is the class that handles all objects within the scene. The ObjectHandler class is a parent class for the InputListener, SoundHandler, and GUI classes.

The ObjectHandler class has the variables newLevel (boolean), immuneTime (float), heat (float), maxHeat (float) and overHeat (boolean). Furthermore, it contains a player, an ArrayList of asteroids and an ArrayList of shots as well as a soundhandler.

The runObject method in the ObjectHandler class is a method that is used to run the spawn and update methods within the class. The spawnNew method is a method that is called when it is time to spawn a new level. The spawnUpdate method updates the game whenever there is a collision between a player and an asteroid, or an asteroid and a bullet. The updateHeat method is used to determine if the player is in overHeat mode. The isImmune method returns a boolean for the players state of immunity. The spawnPlayer method spawns the player in the center of the scree, with immunity, when he collides with an asteroid. The mirror method makes all objects stay within scene, by mirroring their position. The shotDecay method returns a boolean, based on how many time the shots mirrored on the screen. The updateMirror method handles the mirror function for all objects (and removes bullets if they passed their mirrorLimit).

### InputListener
The InputListener class is a child class of the ObjectHandler class. The purpose of this class is to react to input from the user (key presses).
The updateMove method is called from the Main class, and is used to run the objecthandler as well as the other methods within InputListener.
The respondToInput method is the method that determines what action should be done, depending on what key was pressed.
The moveObjects method is used to move all objects within the scene.
The decideSpaceAction method is called within the respondToInput method. It is a method for determining what to when 'space' is pressed, as 'space' has several functions, depending on the game state.

### SoundHandler
The SoundHandler class is another child class of the ObjectHandler class. The purpose of this class is to handle the sounds of the game.
The class has five different sounds as variables, to be played at different times.
The class has unique methods to play the unique sounds, as well as a method to stop the thrust sound and a method to stop the overheat sound.

### GUI
The GUI class is another child class of the ObjectHandler class. The purpose of this class is to handle all graphics within the game. A GUI object is created in the Main class.
The class has one variable, time (int), which is used to make the player flicker while immune.
The class has a drawContent method, which is called when the game state is equal to one, and will draw the score, the player, the space objects and the heatingbar.
The class calls the drawStartScene method when the game loads initially.
The class calls the drawEndScene when the player is dead.

## GameMaster
The GameMaster class is the class that handles the screen size as well as several values of the game. All of it's variables are private and they are accessed by getters and setters.
The class has the variables height (int), width (int), score (int), life (int), level (int), and state (int).
The class has a setter method and a getter method for each of these variables, to make them accessable for other classes.
The class also has a method to reset all the values, which is called when the player restarts the game.

## Main
The Main class is the class from which the ObjectHandler (InputListener) class and the GUI class are called.
The method init initialises the scene.
The method update updates the scene (the updateMove from InputListener is called here).
The method render draws the scene, depending on the GameMaster state.

// MORE TO COME