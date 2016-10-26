# Hardware

The Playduino hardware is shown below:

![Arduino Setup](img/circuitDiagramLabled.png "Connecting the Arduino")

## The parts of the Playduino Console are:

### The Arduino

The Arduino provides the processing power for the game and controls all the components. The Arduino connects to components via pins along the top and bottom. These pins can either be in the state `HIGH` or the state `LOW`, corresponding to `1` and `0` or `on` and `off` respectively. The Arduino is coded in its own programming language closely resembling C, but much of your experience with Java is transferable.

### The Shift Registers

The shift registers allow 3 pins to be converted to up to 16 pins. This allows the connecting to the screen's 16 pins without using up all of the pins in the Arduino. The implementation of the shift register is handled by the game engine in the `Screen` class, and only requires the three pin numbers. For more information about using the Shift Register see [https://www.arduino.cc/en/Tutorial/ShiftOut](https://www.arduino.cc/en/Tutorial/ShiftOut)

### 8x8 LED Matrix

The 8x8 LED Matrix is controlled by the `Screen` class and enables drawing points and matrices. The Matrix turns a light on when the row is `HIGH` and the column is `LOW` and does not display the light in any other combination. The screen is orientated with its origin in the top left when the buttons are directly in front of the user (i.e. rotating the above image 90 degrees clockwise).

### Button

The Buttons are able to control movement and their pins will output `HIGH` when the button is pressed and `LOW` otherwise. The `Button` class handles this and provides a number of methods for working with buttons.

### Resistor

The resistor is an essential piece of equipment when working with electronics. When placed in series with something it reduces the voltage to that part and prevents burn out.


## Building the Playduino console

An unlabled version of the circuit diagram is shown below:

![Arduino Setup](img/circuitDiagram.png "Connecting the Arduino")

Connecting the components as above will result in a working Playduino Console.

```
Note:The screen has no indication for directionality, so if one of the sample games produces incorrect results it can be fixed by flipping the screen
```

While Playduino was designed primarily as a software Educational Framework, student's can be provided with skeleton or no hardware and asked to build it themselves. Suggestions would be connecting the Buttons or Screen for an introductory level course, and connecting the shift registers for a more advanced course.
