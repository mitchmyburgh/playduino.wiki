# Button Class

## Connecting a button

Connect the button as shown in this [image](https://www.arduino.cc/en/Tutorial/Button):

![Button](img/button.png "Connecting the button")

## Instance Variables

```c++
int buttonPin // the pin the button is connected to
bool pressedOnce; // is true when only immediately after the button has been pressed down after relese
bool pressed; // is the button currently down
bool buttonPressed = false; //internal variable for dealing with pressedOnce
```

## Methods

### Constructor

```c++
Button(int buttonPin_ = 0);
```

Creates a new button object connected to the button pin

### Loop

```c++
void loop();
```

Should be called within the arduino loop function. It polls the button for its status and sets the variables.

### Is the button pressed

```c++
bool isPressed();
```

Returns `pressed`, indicating if the button is currently down.

### Is the button pressed once

```c++
bool isPressedOnce();
```
Returns `pressedOnce`, indicating if the button has been tapped.

## Implementation

The Button class can be implemented as follows

```c
// import
#include "Button.h"

// variables
Button* button;

// setup function
void setup() {
  Serial.begin(9600); // serial is for outputting to the console
  button = new Button(2); // initialise the button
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
