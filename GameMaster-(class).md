# Documentation for GameMaster class

## `private static int height, width, score, life, level, state`

Values for width, height, score, life, level and GamesState

## `public static void setHeight(int _height)`

Sets height of screen

 * **Parameters:** `int` — height

## `public static void setWidth(int _width)`

Sets width of screen

 * **Parameters:** `int` — width

## `public static int getHeight()`

Gets height of screen

 * **Returns:** int height

## `public static int getWidth()`

Gets width of screen

 * **Returns:** int width

## `public static void setScore(int s)`

Sets score by incrementing with s

 * **Parameters:** `int` — score

## `public static void resetScore()`

Resets score to 0

## `public static int getScore()`

Gets current score

 * **Returns:** int score

## `public static void setState(int s)`

Sets GameState

 * **Parameters:** `int` — GamesState

## `public static int getState()`

Gets current GamesState

 * **Returns:** int GamesState

## `public static void setLife(int l)`

Sets lives by incrementing with int

 * **Parameters:** `int` — lives

## `public static int getLife()`

Gets current lives

 * **Returns:** int lives

## `public static void setLevel()`

Sets level: increments with 1 when called

## `public static void setLevel(int i)`

Sets level

 * **Parameters:** `int` — level

## `public static int getLevel()`

Gets level

 * **Returns:** int level

## `public static void resetGame()`

Resets the score, level, life and GamesState