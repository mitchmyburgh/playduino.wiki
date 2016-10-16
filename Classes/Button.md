# Button Class

## Connecting a button

Connect the button as shown in this [image](https://www.arduino.cc/en/Tutorial/Button):

![Button](img/button.png "Connecting the button")

## Usage

The Button class can be used as follows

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

#### Usage

```c++
Button* button = new Button(4);
```

### Loop

```c++
void loop();
```

Should be called within the arduino loop function. It polls the button for its status and sets the variables.

#### Usage

```c++
button->loop();
```


### Is the button pressed

```c++
bool isPressed();
```

Returns `pressed`, indicating if the button is currently down.

#### Usage

```c++
if (button->isPressed()) {
  Serial.println("Pressed");
}
```

### Is the button pressed once

```c++
bool isPressedOnce();
```
Returns `pressedOnce`, indicating if the button has been tapped.

#### Usage

```c++
if (button->isPressedOnce()) {
  Serial.println("Pressed Once");
}
```

### Delete

```c++
~Button();
```
Delete the button

#### Usage

```c++
delete button;
button = NULL;
```

## Implementation

### Header file

```c++
/*
 * Button header file
 * The button
 */
#ifndef Button_h // preprocessor commands to ensure
#define Button_h // single import of header and code file
#include "Arduino.h" // include arduino functions

class Button
{
   private:
     int buttonPin // the pin the button is connected to
     bool pressedOnce; // is true when only immediately after the button has been pressed down after relese
     bool pressed; // is the button currently down
     bool buttonPressed = false; //internal variable for dealing with pressedOnce
   public:
      Button(int buttonPin_ = 0);
      void loop();
      bool isPressed();
      bool isPressedOnce();
};
#endif
```

### Class File

```c++
/*
 * Button class file
 * The button
 */
 #include "Button.h"
 #include "Arduino.h"

/**
 * Constructor
 * int buttonPin_ - the Pin that the button is connected to
 */
Button::Button(int buttonPin_) {
  buttonPin = buttonPin_;
  pressed = false;
  pressedOnce = false;
  pinMode(buttonPin, INPUT);
}

/**
 * Loop code for the button - must be places in the arduino loop
 */
void Button::loop() {
  if (digitalRead(buttonPin) == HIGH){ //button pressed
    pressed = true; // button is down
    pressedOnce = false; // this is false because the button is being held down
    if (!buttonPressed) { //if they button is being pressed for the first time we want to know that
      pressedOnce = true;
      buttonPressed = true;
    }
  } else {
    pressed = false; // button has been released
    if (buttonPressed) { // button has been released
      buttonPressed = false;
      pressedOnce = false;
    }
  }
}

/**
 * Returns if the button is currently being pressed
 * bool pressed - is the button being pressed
 */
bool Button::isPressed() {
  return pressed;
}

/**
 * Returns if the button is currently being pressed for the first time after being released
 * bool pressed - is the button being pressed
 */
bool Button::isPressedOnce() {
  return pressedOnce;
}
```
