# Powerup Class

A powerup is a single pixel object that does not move.

## Usage

The Powerup class can be used as follows

```c
// import
#include "Powerup.h"

// variables
Powerup* pup;

// setup function
void setup() {
  Serial.begin(9600); // serial is for outputting to the console
  randomSeed(analogRead(0)); // intitilise the random number generator
  pup = new Powerup((int)floor(random(8)), (int)floor(random(8))); // initialise the powerup
}

// loop function
void loop() {
  Serial.println(pup->getX());
  Serial.println(pup->getY());
  if (pup->checkCollision(0,0)) {
    delete pup;
    pup = new Powerup((int)floor(random(8)), (int)floor(random(8)));
  }
}
```


## Instance Variables

```c++
int x; // the x position of the powerup
int y; // the y position of the powerup
```

## Methods

### Constructor

```c++
Powerup(int x_ = 0, int y_ = 0);
```

Creates a new powerup object at `(x_, y_)`.

#### Usage

```c++
Powerup* powerup = new Powerup(5, 4);
```

### Check Collision

```c++
bool checkCollision(int checkX, int checkY);
```

Check collision with Powerup and point.

#### Usage

```c++
powerup->checkCollision(5, 4);
```

### Get X

```c++
int getX();
```
Get the x position of the Powerup.

#### Usage

```c++
int x = powerup->getX();
```

### Get Y

```c++
int getY();
```
Get the y position of the Powerup.

#### Usage

```c++
int y = powerup->getY();
```

### Delete

```c++
~Powerup();
```
Delete the powerup

#### Usage

```c++
delete powerup;
powerup = NULL;
```

## Implementation

### Header file

```c++
/*
 * Powerup header file
 * The powerup is an object that can be picked up but not moved
 */
#ifndef Powerup_h // preprocessor commands to ensure
#define Powerup_h // single import of header and code file
#include "Arduino.h" // include arduino functions

class Powerup
{
  private:
      int x; // the x position of the powerup
      int y; // the y position of the powerup
   public:
      Powerup(int x_ = 0, int y_ = 0);
      bool checkCollision(int checkX, int checkY);
      int getX();
      int getY();
      ~Powerup();
};
#endif
```

### Class File

```c++
/**
 * Powerup class
 * The entity can be used to represent a player or enemy - anything that moves independently
 */
 #include "Powerup.h"
 #include "Arduino.h"

/**
 * Constructor
 * int x_ - the x position of the entity
 * int y_ - the y position of the entity
 */
Powerup::Powerup(int x_, int y_) {
  x = x_;
  y = y_;
}

/**
 * checkCollision for point with entity
 * int checkX - x value of point to checkX
 * int checkY - the y vlaue of point to checkY
 * return bool - does the point collide with entity
 */
bool Powerup::checkCollision(int checkX, int checkY) {
  return (checkX == x && checkY == y);
}

/**
 * getX - returns the x value of the entity
 * return int x
 */
int Powerup::getX() {
  return x;
}

/**
 * getY - returns the y value of the entity
 * return int y
 */
int Powerup::getY() {
  return y;
}

/**
 * Destroy the powerup
 */
Powerup::~Powerup() {

}
```
