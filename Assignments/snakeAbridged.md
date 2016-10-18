# Snake Assignment

An implementation of the classic game, Snake.

The final game can be seen in the following Youtube Video
[![Snake Video](https://img.youtube.com/vi/NcnEfSD1Al0/0.jpg)](https://www.youtube.com/watch?v=NcnEfSD1Al0)

## Primer

Please read the following [Primer](https://github.com/mitchmyburgh/playduino/wiki/Primer) before completing the assignment.

## Assignment
The goal of this assignment is build the dropDodge Game, while teaching object instantiation and introducing linked lists.

You can access the documentation for the classes at [https://github.com/mitchmyburgh/playduino/wiki/Playduino-Documentation](https://github.com/mitchmyburgh/playduino/wiki/Playduino-Documentation)

In order for this game to work do the following (fill in the code after the `//?` comments) (you can compile and run the code after each step):

1. Create the snake of type [Snake](https://github.com/mitchmyburgh/playduino/wiki/SnakeClass) and add it anywhere on the screen

2. Move the snake with the buttons ([Button](https://github.com/mitchmyburgh/playduino/wiki/Button)), left (x = -1), right (x = +1), up (y = -1) and down (y = +1)

3. Draw the powerup on the screen using the [Screen](https://github.com/mitchmyburgh/playduino/wiki/Screen) class.

4. Create a new powerup at a random position after the snake has 'eaten' it.

5. Add a node to the snake if it collides with a [Powerup](https://github.com/mitchmyburgh/playduino/wiki/Powerup)

6. Reset the [Snake](https://github.com/mitchmyburgh/playduino/wiki/Snake) on collision

And are provided with the following skeleton code:

```c
//imports
#include "Snake.h"
#include "Screen.h"
#include "Button.h"
#include "Powerup.h"
#include "lib/elapsedMillis/elapsedMillis.h"

//variables
Snake* snake;
Screen* screen;

Button* upButton;
Button* downButton;
Button* leftButton;
Button* rightButton;

Powerup* powerup;

elapsedMillis timeElapsed;

int score = 0;

void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
  screen = new Screen(); //initialise the screen
  upButton = new Button(7); //initialise the up button on pin 7
  downButton = new Button(6); //initialise the down button on pin 7
  leftButton = new Button(5); //initialise the left button on pin 5
  rightButton = new Button(4); //initialise the right button on pin 4
  randomSeed(analogRead(0)); //initialise random
  powerup = new Powerup((int)floor(random(8)), (int)floor(random(8))); //create the powerup at a ranom position
  //? create the snake

}

void loop() {
  // put your main code here, to run repeatedly:
  screen->loop(); //loop the screen
  if(!screen->animationOn()) { //while the animation is not running - play the game
    // loop the buttons
    upButton->loop();
    downButton->loop();
    leftButton->loop();
    rightButton->loop();
    //handle button presses
    if (upButton->isPressedOnce()) {
      //? move the snake

    }
    if (downButton->isPressedOnce()) {
      //? move the snake

    }
    if (leftButton->isPressedOnce()) {
      //? move the snake

    }
    if (rightButton->isPressedOnce()) {
      //? move the snake

    }
    //? draw the powerup

    //draw the snake
    Snake* currentNode = snake;
    do{
     screen->drawPoint(currentNode->getNode()->getX(), currentNode->getNode()->getY());
     currentNode = currentNode->getNext();
    } while (currentNode != NULL);
    //move the snake so it moves without pressing buttons
    if (timeElapsed > 500){
      snake->move();
      timeElapsed = 0;
    }
    // check collision and end game
    if (snake->checkCollision()){
      Serial.println("Well done! You scored:");
      Serial.println(score);
      //? reset the snake

      powerup = new Powerup((int)floor(random(8)), (int)floor(random(8))); //reset the powerup
      screen->playAnimation(); // play the animation
    }
    //check collision with powerup
    if (powerup->checkCollision(snake->getNode()->getX(), snake->getNode()->getY())){
      //? add a node to the snake

      //? randomly place a new powerup

      score++;
    }
  }
}
```
