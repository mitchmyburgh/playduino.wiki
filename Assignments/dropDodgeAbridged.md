# Drop Dodge Assignment

Drop Dodge is a game where you dodge dropping objects. If you hit one you loose.

The final game can be seen [here](https://www.youtube.com/watch?v=hP1w8Cg4eYU)

## What is an Arduino?

An Arduino is a microcontroller used by hobbyists, designers an students to prototype and build hardware designs. It can be used with a variety of hardware modules to build devices such as game consoles and Internet of Things devices.

## Arduino Primer

You will have an Arduino board setup as follows:

![Arduino Setup](img/circuitDiagramLabled.png "Connecting the Arduino")

The parts are as follows:

### The Arduino

The Arduino provides the processing power for the game and controls all the components. The Arduino connects to components via pins along the top and bottom. These pins can either be in the state `HIGH` or the state `LOW`, corresponding to `1` and `0` or `on` and `off` respectively. The Arduino is coded in its own programming language closely resembling C, but much of your experience with Java is transferable.

### The Shift Registers

The shift registers allow 3 pins to be converted to up to 16 pins. This allows the connecting to the screen's 16 pins without using up all of the pins in the Arduino. The implementation of the shift register is handled by the game engine in the `Screen` class, and only requires the three pin numbers. For more information about using the Shift Register see [https://www.arduino.cc/en/Tutorial/ShiftOut](https://www.arduino.cc/en/Tutorial/ShiftOut)

### 8x8 LED Matrix

The 8x8 LED Matrix is controlled by the `Screen` class and enables drawing points and matrices. The Matrix turns a light on when the row is `HIGH` and the column is `LOW` and does not display the light in any other combination.

### Button

The Buttons are able to control movement and their pins will output `HIGH` when the button is pressed and `LOW` otherwise. The `Button` class handles this and provides a number of methods for working with buttons.

### Resistor

The resistor is an essential piece of equipment when working with electronics. When placed in series with something it reduces the voltage to that part and prevents burn out.

## Arduino IDE

The Arduino IDE, with a small "Hello World" program, is shown below:

![Arduino IDE](img/arduinoIDE.png "The Arduino IDE")

The first step is to select `Tools>Port` and choose the correct port for the Arduino.

Note that Arduino programming refers to a program as a sketch.

The parts of the IDE are:

1. Verify Code: Checks your code for errors

2. Run Code: compiles and runs your code on the connected Arduino

3. New: creates a new sketch

4. Open: opens a previously saved sketch

5. Save: save the sketch

6. The setup function: this function is run once and is used for setting up variables

7. The loop function: this function is looped over continuously and shoudl contain your main application code.

8. `Serial.begin(9600);`: this allows you to make use of print statements, which can be viewed by selecting `Tools>Serial Monitor`

8. `Serial.println("Hello world");`: this is a print statement in the Arduino Programming language


## C Primer

This assignment will require you to code in a C-like language, the following things are important:

### Print statements

As you have seen above the print statement requires you to initialise `Serial` in the `setup` function as follows:
```c
void setup () {
  Serial.begin(9600); // 9600 is the band, and while you can use other bands, it is best to stick with 9600
}
```
The `println` command can then be called from anywhere, as follows:
```c
Serial.println("Hello World!");
```
Which will print `Hello World!` to the Serial Monitor.

### If statements

If statements in C take on the following form
```c
if (cond) {
  //statement
} else if (cond2) {
  //statement2
} else {
  //statement3
}
```

### For loops

For loops in C take the following form
```c
for (int i = 0; i < 8; i++){
  //statement
}
```

### While loops
While loops in c take the following form
```c
while (cond){
  //statement
}
```

### Import statements
To import the `Button` class use the following line of code:
```c
#include "Button.h"
```

### Pointers
This assignment requires you to make use of pointers. They are not hard and are similar to objects you know from Java and C.

For example to create and use a `Button` you can use the following code:
```c
// import
#include "Button.h"

// variables
Button* button;

// setup function
void setup() {
  Serial.begin(9600); // serial is for outputting to the console
  button = new Button(2); // initialise the button which is connected to pin 2
}

// loop function
void loop() {
  button->loop(); // loop the button to ensure variables are setup
  if (button->isPressedOnce()) {
    Serial.println("Button Pressed");
  }
  if (button->isPressed()) {
    Serial.println("Button down");
  }
}
```
Note the use of * after the class name (`Buttton*`) and the use of `->` instead of `.` for accessing class methods.

### Arrays

Construct an array as follows:
```c
Button *buttons[4];
```
creates an array of 4 buttons. The buttons can be access as follows:
```c
buttons[0]->isPressedOnce();
```

## Random

Initialise the random object as follows:
```c
void setup () {
  randomSeed(analogRead(0));
}
```
You can then get an int from 0 to 8 (including 0 and not including 8) using:
```c
(int)floor(random(8));
```
This chooses a random float from 0 to 8 (including 0 and not including 8), rounds it down and casts it to an int.

## Assignment

Please complete the Questionairre at [https://goo.gl/forms/btEqao68uqMbrk9C2](https://goo.gl/forms/btEqao68uqMbrk9C2) before and this Questionairre [https://goo.gl/forms/3nUEbTFUsbuHckwZ2](https://goo.gl/forms/3nUEbTFUsbuHckwZ2) after completeing this assignment.

The goal of this assignment is build the dropDodge Game, while teaching programming concepts.

You can access the documentation for the classes at [https://github.com/mitchmyburgh/playduino/wiki/Playduino-Documentation](https://github.com/mitchmyburgh/playduino/wiki/Playduino-Documentation)

In order for this game to work do the following (fill in the code after the `//?` comments) (you can compile and run the code after each step):

1. Create a player of type `Entity` and place it at the bottom of the screen

3. Move the player with the buttons.

4. Draw the enemies to the screen using the `Screen` class.

5. Move the enemies down one pixel every 1 second

6. Reset the player's position when the game ends.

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

Enemy *enemies[8];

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
