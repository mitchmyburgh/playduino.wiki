# Screen Class

Note the screen is zero indexed with the origin in the top left corner, when the buttons are directly in front of the user (i.e. rotating the below image 90 degrees clockwise).

The coordinates of the screen are as follows:

```
[0,0],[1,0],[2,0],[3,0],[4,0],[5,0],[6,0],[7,0]
[0,1],[1,1],[2,1],[3,1],[4,1],[5,1],[6,1],[7,1]
[0,2],[1,2],[2,2],[3,2],[4,2],[5,2],[6,2],[7,2]
[0,3],[1,3],[2,3],[3,3],[4,3],[5,3],[6,3],[7,3]
[0,4],[1,4],[2,4],[3,4],[4,4],[5,4],[6,4],[7,4]
[0,5],[1,5],[2,5],[3,5],[4,5],[5,5],[6,5],[7,5]
[0,6],[1,6],[2,6],[3,6],[4,6],[5,6],[6,6],[7,6]
[0,7],[1,7],[2,7],[3,7],[4,7],[5,7],[6,7],[7,7]
```

The origin is in the top left corner when the buttons are orientated below the screen.

## Connecting a screen

Connect the screen as shown in this image:

![Screen](img/circuitDiagram.png "Connecting the Screen")

## Usage

The Screen class can be used as follows

```c
// import
#include "Screen.h"

// variables
Screen* screen;

// setup function
void setup() {
  Serial.begin(9600); // serial is for outputting to the console
  screen = new Screen(); // initialise the powerup
}

// loop function
void loop() {
  screen->loop();
  if (!screen->animationOn()) {
    screen->drawPoint(3, 5);
  }
}
```

## Instance Variables

```c++
//Pin connected to ST_CP of 74HC595
int latchPin;
//Pin connected to SH_CP of 74HC595
int clockPin;
//Pin connected to DS of 74HC595
int dataPin;
int mapping[16] = {/*columns*/15,14,10,2,9,4,5,12,/*rows*/8,13,0,11,7,1,6,3};
int smileMatrix[8][8] = {
  {1,0,0,0,0,0,0,0},
  {0,0,1,0,0,1,0,0},
  {0,0,1,0,0,1,0,0},
  {0,0,1,0,0,1,0,0},
  {1,0,0,0,0,0,0,1},
  {0,1,0,0,0,0,1,0},
  {0,0,1,1,1,1,0,0},
  {0,0,0,0,0,0,0,0}
};


int blankMatrix[8][8] = {
  {0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0}
};
int testMatrix[8][8] = {
  {1,1,1,1,1,1,1,1},
  {1,0,0,0,0,0,0,1},
  {1,0,0,0,0,0,0,1},
  {1,0,0,0,0,0,0,1},
  {1,0,0,0,0,0,0,1},
  {1,0,0,0,0,0,0,1},
  {1,0,0,0,0,0,0,1},
  {1,1,1,1,1,1,1,1}
};

int anim1Matrix[8][8] = {
  {0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0},
  {0,0,0,1,1,0,0,0},
  {0,0,0,1,1,0,0,0},
  {0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0}
};

int anim2Matrix[8][8] = {
  {0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0},
  {0,0,1,1,1,1,0,0},
  {0,0,1,0,0,1,0,0},
  {0,0,1,0,0,1,0,0},
  {0,0,1,1,1,1,0,0},
  {0,0,0,0,0,0,0,0},
  {0,0,0,0,0,0,0,0}
};

int anim3Matrix[8][8] = {
  {0,0,0,0,0,0,0,0},
  {0,1,1,1,1,1,1,0},
  {0,1,0,0,0,0,1,0},
  {0,1,0,0,0,0,1,0},
  {0,1,0,0,0,0,1,0},
  {0,1,0,0,0,0,1,0},
  {0,1,1,1,1,1,1,0},
  {0,0,0,0,0,0,0,0}
};

int anim4Matrix[8][8] = {
  {1,1,1,1,1,1,1,1},
  {1,0,0,0,0,0,0,1},
  {1,0,0,0,0,0,0,1},
  {1,0,0,0,0,0,0,1},
  {1,0,0,0,0,0,0,1},
  {1,0,0,0,0,0,0,1},
  {1,0,0,0,0,0,0,1},
  {1,1,1,1,1,1,1,1}
};
bool animOn;
```

## Methods

### Private Methods
```c++
int * convertArrayAndDraw(int data[16]);
void shiftOutArray(int myDataPin, int myClockPin, int* writeData);
```

### Public Methods

#### Constructor

```c++
Screen(int latchPin_ = 8, int clockPin_ = 12, int dataPin = 11);
```

#### Usage

```c++
Screen* screen = new Screen();
```

Creates a new Screen object.

#### Play Animation

```c++
void playAnimation();
```

#### Usage

```c++
screen->playAnimation();
```

Play the animation.

#### Loop

```c++
void loop();
```
Loop the screen - displays the animation if necessary.

#### Usage

```c++
screen->loop();
```

### Draw Matrix

```c++
void drawMatrix(int matrix[8][8], int displayTime = 1);
```
Draw a matrix to the screen, for displayTime in milliseconds.

#### Usage

```c++
int smileMatrix[8][8] = {
  {1,0,0,0,0,0,0,0},
  {0,0,1,0,0,1,0,0},
  {0,0,1,0,0,1,0,0},
  {0,0,1,0,0,1,0,0},
  {1,0,0,0,0,0,0,1},
  {0,1,0,0,0,0,1,0},
  {0,0,1,1,1,1,0,0},
  {0,0,0,0,0,0,0,0}
};
sceen->drawMatrix(smileMatrix, 5000); //5 seconds
```

#### Draw Point

```c++
void drawPoint(int x, int y);
```

Draw a point at `(x,y)`. Multiple calls to this function can be used to produce and image.

#### Usage

```c++
sceen->drawPoint(1, 1);
```

#### Check if the animation is running
```c++
bool animationOn();
```
returns `animOn`;

#### Usage

```c++
if (sceen->animationOn()) {
  Serial.print("Animation Playing");
}
```

### Delete

```c++
~Screen();
```
Delete the screen

#### Usage

```c++
delete screen;
screen = NULL;
```

## Implementation

### Header file

```c++
/*
 * Screen header file
 * Handles screen related functions
 */
#ifndef Screen_h // preprocessor commands to ensure
#define Screen_h // single import of header and code file
#include "Arduino.h" // include arduino functions

class Screen
{
  private:
    //Pin connected to ST_CP of 74HC595
    int latchPin;
    //Pin connected to SH_CP of 74HC595
    int clockPin;
    //Pin connected to DS of 74HC595
    int dataPin;
    int mapping[16] = {/*columns*/15,14,10,2,9,4,5,12,/*rows*/8,13,0,11,7,1,6,3};
    int smileMatrix[8][8] = {
      {1,0,0,0,0,0,0,0},
      {0,0,1,0,0,1,0,0},
      {0,0,1,0,0,1,0,0},
      {0,0,1,0,0,1,0,0},
      {1,0,0,0,0,0,0,1},
      {0,1,0,0,0,0,1,0},
      {0,0,1,1,1,1,0,0},
      {0,0,0,0,0,0,0,0}
    };


    int blankMatrix[8][8] = {
      {0,0,0,0,0,0,0,0},
      {0,0,0,0,0,0,0,0},
      {0,0,0,0,0,0,0,0},
      {0,0,0,0,0,0,0,0},
      {0,0,0,0,0,0,0,0},
      {0,0,0,0,0,0,0,0},
      {0,0,0,0,0,0,0,0},
      {0,0,0,0,0,0,0,0}
    };
    int testMatrix[8][8] = {
      {1,1,1,1,1,1,1,1},
      {1,0,0,0,0,0,0,1},
      {1,0,0,0,0,0,0,1},
      {1,0,0,0,0,0,0,1},
      {1,0,0,0,0,0,0,1},
      {1,0,0,0,0,0,0,1},
      {1,0,0,0,0,0,0,1},
      {1,1,1,1,1,1,1,1}
    };

    int anim1Matrix[8][8] = {
      {0,0,0,0,0,0,0,0},
      {0,0,0,0,0,0,0,0},
      {0,0,0,0,0,0,0,0},
      {0,0,0,1,1,0,0,0},
      {0,0,0,1,1,0,0,0},
      {0,0,0,0,0,0,0,0},
      {0,0,0,0,0,0,0,0},
      {0,0,0,0,0,0,0,0}
    };

    int anim2Matrix[8][8] = {
      {0,0,0,0,0,0,0,0},
      {0,0,0,0,0,0,0,0},
      {0,0,1,1,1,1,0,0},
      {0,0,1,0,0,1,0,0},
      {0,0,1,0,0,1,0,0},
      {0,0,1,1,1,1,0,0},
      {0,0,0,0,0,0,0,0},
      {0,0,0,0,0,0,0,0}
    };

    int anim3Matrix[8][8] = {
      {0,0,0,0,0,0,0,0},
      {0,1,1,1,1,1,1,0},
      {0,1,0,0,0,0,1,0},
      {0,1,0,0,0,0,1,0},
      {0,1,0,0,0,0,1,0},
      {0,1,0,0,0,0,1,0},
      {0,1,1,1,1,1,1,0},
      {0,0,0,0,0,0,0,0}
    };

    int anim4Matrix[8][8] = {
      {1,1,1,1,1,1,1,1},
      {1,0,0,0,0,0,0,1},
      {1,0,0,0,0,0,0,1},
      {1,0,0,0,0,0,0,1},
      {1,0,0,0,0,0,0,1},
      {1,0,0,0,0,0,0,1},
      {1,0,0,0,0,0,0,1},
      {1,1,1,1,1,1,1,1}
    };
    bool animOn;
    int * convertArrayAndDraw(int data[16]);
    void shiftOutArray(int myDataPin, int myClockPin, int* writeData);
  public:
    Screen(int latchPin_ = 8, int clockPin_ = 12, int dataPin = 11);
    void playAnimation();
    void loop();
    void drawMatrix(int matrix[8][8], int displayTime = 1);
    void drawPoint(int x, int y);
    bool animationOn();
};
#endif
```

### Class File

```c++
/**
 * Screen class
 * Handles screen related functions
 */
 #include "Screen.h"
 #include "Arduino.h"
 #include "lib/elapsedMillis/elapsedMillis.h"

 elapsedMillis timeElapsedScreen; // timer

/**
 * Constructor
 * int x_ - the x position of the entity
 * int y_ - the y position of the entity
 * int screenWidth_ - the number of pixels in the screen's width
 * int screenHeight_ - the number of pixels in the screen's height
 */
Screen::Screen(int latchPin_, int clockPin_, int dataPin_) {
  latchPin = latchPin_;
  clockPin = clockPin_;
  dataPin = dataPin_;
  animOn = true;
  pinMode(latchPin, OUTPUT);
}
/**
 * Play the default animation
 */
void Screen::playAnimation() {
  animOn = true;
}

bool Screen::animationOn() {
  return animOn;
}

/**
 * Loop for the screen - should be called from the main Arduino loop
 */
void Screen::loop() {
  if (animOn){
    //drawMatrix(smileMatrix, 400);
    drawMatrix(blankMatrix, 400);
    drawMatrix(anim1Matrix, 400);
    drawMatrix(anim2Matrix, 400);
    drawMatrix(anim3Matrix, 400);
    drawMatrix(anim4Matrix, 400);
    drawMatrix(anim3Matrix, 400);
    drawMatrix(anim2Matrix, 400);
    drawMatrix(anim1Matrix, 400);
    drawMatrix(blankMatrix, 400);
    animOn = false;
    //gameOn = true;
  }
}

/**
 * Draw a matrix
 * int matrix[8][8] - 8x8 matrix representing the pixels to display
 * int displayTime - how long to display the matrix for
 */
void Screen::drawMatrix(int matrix[8][8], int displayTime) {
  timeElapsedScreen = 0;
  while(timeElapsedScreen < displayTime){
    int writeData[] = {/*columns*/0,0,0,0,0,0,0,0,/*rows*/0,0,0,0,0,0,0,0};
    for (int i = 0; i < 8; i++){
      for (int j = 0; j < 16; j++){
        writeData[j] = 0;
      }
      for (int j = 0; j < 8; j++){
        if (matrix[j][i] == 1) {
          writeData[i+8] = 1;
          writeData[j] = 0;
        } else {
          writeData[j] = 1;
        }
      }
      /*for (int j = 0; j < 16; j++){
          Serial.println(writeData[j]);
      }*/
      convertArrayAndDraw(writeData);
    }
  }
  timeElapsedScreen = 0;
}

/**
 * Draw point on the screen - successive calls can be used to create an image
 * int x - the x coordinate of the point
 * int y - the y coordinate of the point
 */
void Screen::drawPoint(int x, int y) {
  int writeData[] = {/*columns*/0,0,0,0,0,0,0,0,/*rows*/0,0,0,0,0,0,0,0};
  // intersection of on off column and on row will switch the light on
    for (int i = 0; i < 8; i++){
      if (y == i) {
        writeData[i] = 0;
      } else {
        writeData[i] = 1;
      }
      if (x == i) {
        writeData[i+8] = 1;
      } else {
        writeData[i+8] = 0;
      }
    }
    convertArrayAndDraw(writeData);
    delay(1);
}

/**
 * Converts an array of points to the mapping used by the screen's pins
 * where data[0] to data[7] represents the rows 0 to 7
 * and data[8] to data[15] represents teh columns 0 to 7
 * int data[16] - the array of rows and columns and their off and on states
 */
int * Screen::convertArrayAndDraw(int data[16]) {
  int drawData[] = {0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0};
  for (int i = 0; i < 16; i++) {
      drawData[mapping[i]] = data[i];
  }
  digitalWrite(latchPin, 0);
  shiftOutArray(dataPin, clockPin, drawData);
  digitalWrite(latchPin, 1);
  delay(1);
}

/**
 * Writes an array pointer to the screen, must be converted by convertArray First
 * int myDataPin - the data pin for the shift register
 * int myClockPin - the clock pin for the shift register
 * int * writeData - the converted data showing the rows and columns to write to
 */
void Screen::shiftOutArray(int myDataPin, int myClockPin, int* writeData) {
  // This shifts 8 bits out MSB first,
  //on the rising edge of the clock,
  //clock idles low

  //internal function setup
  int i=0;
  pinMode(myClockPin, OUTPUT);
  pinMode(myDataPin, OUTPUT);

  //clear everything out just in case to
  //prepare shift register for bit shifting
  digitalWrite(myDataPin, 0);
  digitalWrite(myClockPin, 0);

  for (i=0; i<16; i++)  {
    digitalWrite(myClockPin, 0);

    //Sets the pin to HIGH or LOW depending on pinState
    digitalWrite(myDataPin, *(writeData+i));
    //register shifts bits on upstroke of clock pin
    digitalWrite(myClockPin, 1);
    //zero the data pin after shift to prevent bleed through
    digitalWrite(myDataPin, 0);
  }

  //stop shifting
  digitalWrite(myClockPin, 0);
}
```
