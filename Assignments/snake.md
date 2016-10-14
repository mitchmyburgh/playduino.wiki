# Snake Assignment

An implementation of the classic game, Snake.

The final game can be seen [here](https://www.youtube.com/watch?v=NcnEfSD1Al0)

The final game can be seen in the following Youtube Video
[![Snake Video](https://img.youtube.com/vi/NcnEfSD1Al0/0.jpg)](https://www.youtube.com/watch?v=NcnEfSD1Al0)

## Primer

Please read the following [Primer](https://github.com/mitchmyburgh/playduino/wiki/Primer) before completing the assignment.

## Assignment
The goal of this assignment is build the dropDodge Game, while teaching programming concepts.

You can access the documentation for the classes at [https://github.com/mitchmyburgh/playduino/wiki/Playduino-Documentation](https://github.com/mitchmyburgh/playduino/wiki/Playduino-Documentation)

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
    if (timeElapsed > 500){
      // code will fire here every second (500 milliseconds)
      timeElapsed = 0;
    }
  }
}
```

In order for this game to work do the following:

1. Create a snake of type `Snake` and place it at the bottom of the screen

2. Create 4 `Button` objects for moving left (pin 5), right (pin 4), up (pin 7) and down (pin 6).

3. Create a power up at a random position on the screen and draw it to the screen in `loop()`.

3. Move the snake with the buttons, try `isPressed` and `isPressedOnce` and see which one works better. Remember to use `Button->loop()`

4. Draw the snake to the screen (requires knowledge of linked lists).

5. Move the snake every 500 milliseconds

6. Check collision of the snake with itself and reset the game and play the animation if there is a collision.

7. check collision of the snake with the power up and add a node.

8. Add a score and print it to the console.
