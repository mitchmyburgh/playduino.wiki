# Drop Dodge Assignment

Drop Dodge is a game where you dodge dropping objects. If you hit one you loose.

The final game can be seen in the following Youtube Video
[![Drop Dodge Video](https://img.youtube.com/vi/hP1w8Cg4eYU/0.jpg)](https://www.youtube.com/watch?v=hP1w8Cg4eYU)

## Primer

Please read the following [Primer](https://github.com/mitchmyburgh/playduino/wiki/Primer) before completing the assignment.

## Assignment
The goal of this assignment is build the dropDodge Game, while teaching object instantiation and loops.

You can access the documentation for the classes at [https://github.com/mitchmyburgh/playduino/wiki/Playduino-Documentation](https://github.com/mitchmyburgh/playduino/wiki/Playduino-Documentation)

In order for this game to work do the following:

1. Create a player of type [Entity](https://github.com/mitchmyburgh/playduino/wiki/Entity) and place it at the bottom of the screen, draw it using the [Screen](https://github.com/mitchmyburgh/playduino/wiki/Screen) class.

2. Create 2 [Button](https://github.com/mitchmyburgh/playduino/wiki/Button) objects for moving left and right. Set their pins to 6 and 4

3. Move the player with the buttons, try `isPressed` and `isPressedOnce` and see which one works better

4. Create 8 randomly positioned [Enemy](https://github.com/mitchmyburgh/playduino/wiki/Enemy) objects and have them move one pixel down every second. Position them randomly with a positive x < 8 and a negative y. Draw them using the [Screen](https://github.com/mitchmyburgh/playduino/wiki/Screen) class.

5. Check for collisions with the player and the enemies. If there is a collision reset the game and play the animation.

6. Add a score and print it to the console.

And are provided with the following skeleton code:

```c
//imports
#include "Screen.h"
#include "lib/elapsedMillis/elapsedMillis.h"

// variables
Screen* screen;
elapsedMillis timeElapsed;

// setup function
void setup () {
  screen = new Screen();
}

// loop function
void loop () {
  screen->loop();
  if (!screen->animationOn()){
    //put main code here
    if (timeElapsed > 1000){
      // code will fire here every second (1000 milliseconds)
      timeElapsed = 0;
    }
  }
}
```
