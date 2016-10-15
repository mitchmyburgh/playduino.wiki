# Drop Dodge Assignment

Drop Dodge is a game where you dodge dropping objects. If you one hits you loose.

The final game can be seen in the following Youtube Video
[![Drop Dodge Video](https://img.youtube.com/vi/hP1w8Cg4eYU/0.jpg)](https://www.youtube.com/watch?v=hP1w8Cg4eYU)

## Primer

Please read the following [Primer](https://github.com/mitchmyburgh/playduino/wiki/Primer) before completing the assignment.

## Assignment

The goal of this assignment is build the dropDodge Game, while teaching object instantiation and loops.

You can access the documentation for the classes at [https://github.com/mitchmyburgh/playduino/wiki/Playduino-Documentation](https://github.com/mitchmyburgh/playduino/wiki/Playduino-Documentation)

In order for this game to work do the following (fill in the code after the `//?` comments) (you can compile and run the code after each step):

1. Create a player of type [Entity](https://github.com/mitchmyburgh/playduino/wiki/Entity) and place it at the bottom of the screen

3. Move the player with the buttons ([Button](https://github.com/mitchmyburgh/playduino/wiki/Button)), left (x = -1) and right (x = 1).

4. Draw the enemies to the screen using the [Screen](https://github.com/mitchmyburgh/playduino/wiki/Screen) class, enemies are a single point.

5. Move the enemies down one pixel every 1 second ([Enemy](https://github.com/mitchmyburgh/playduino/wiki/Enemy))

6. Reset the player's position when the game ends, using `setX` and `setY`.

And are provided with the following skeleton code:

```c
//imports
#include "Screen.h"
#include "Entity.h"
#include "Enemy.h"
#include "Button.h"
#include "lib/elapsedMillis/elapsedMillis.h"

// variables
Screen* screen;
Entity* player;
Button* leftButton;
Button* rightButton;

Enemy* enemies[8];

elapsedMillis timeElapsed;

int score = 0;

// setup function
void setup() {
  // put your setup code here, to run once
  Serial.begin(9600); // for printing
  randomSeed(analogRead(0)); // for random number generation
  screen = new Screen();
  leftButton = new Button(6); // bottom left button
  rightButton = new Button(4); // bottom right button

  // generate the enemies
  for (int i = 0; i < 8; i++) {
    enemies[i] = new Enemy((int)floor(random(8)), (int)(-1*floor(random(8))));
  }

  //? create the player

}

// loop function - called continously
void loop() {
  screen->loop();
  if(!screen->animationOn()) {
    leftButton->loop();
    rightButton->loop();
    if (leftButton->isPressedOnce()) {
      //? move the player

    }
    if (rightButton->isPressedOnce()) {
      //? move the player

    }
    screen->drawPoint(player->getX(), player->getY());
    for (int i = 0; i < 8; i++) {
      //? draw the enemies

      if (player->checkCollision(enemies[i]->getX(), enemies[i]->getY())){ // game ends
        for (int i = 0; i < 8; i++) {
          enemies[i] = new Enemy((int)floor(random(8)), (int)(-1*floor(random(8))));
        }
        Serial.println("Well done! You scored:");
        Serial.println(score);
        score = 0;
        //? reset the player's position

        screen->playAnimation();
        break;
      }
    }
    // fires every second
    if (timeElapsed > 1000){
      score++;
      //? move the enemies

      timeElapsed = 0;
    }
  }
}
```
