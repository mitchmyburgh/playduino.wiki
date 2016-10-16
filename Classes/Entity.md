# Entity Class

The enity is a single pixel object.

## Usage

The Entity class can be used as follows

```c
// import
#include "Entity.h"

// variables
Entity* player;

// setup function
void setup() {
  Serial.begin(9600); // serial is for outputting to the console
  randomSeed(analogRead(0)); // intitilise the random number generator
  player = new Entity((int)floor(random(8)), (int)floor(random(8))); // initialise the entity
}

// loop function
void loop() {
  Serial.println(player->getX());
  Serial.println(player->getY());
  player->move(1, 1);
  if (player->checkCollision(0,0)) {
    Serial.println("collision");
  }
}
```


## Instance Variables

```c++
int x; // the x position of the entity
int y; // the y position of the entity
int screenWidth; // the screen width in pixels
int screenHeight; // the screen height in pixels
```

## Methods

### Constructor

```c++
Entity(int x_ = 0, int y_ = 0, int screenWidth_ = 8, int screenHeight_ = 8);
```

Creates a new entity object at `(x_, y_)` with screen size `screenWidth_ x screenHeight_`.

#### Usage

```c++
Entity* entity = new Entity(5, 4);
```

### Move

```c++
void move(int moveX = 0, int moveY = 0);
```

Move the Entity such that its new position is `(x + moveX, y + moveY)`. Wraps around the screen. Relative to current position and takes negative numbers.

#### Usage

```c++
entity->move(-1, 1);
```

### Check Collision

```c++
bool checkCollision(int checkX, int checkY);
```

Check collision with Entity and point.

#### Usage

```c++
entity->checkCollision(1, 1);
```

### Get X

```c++
int getX();
```
Get the x position of the entity.

#### Usage

```c++
int x = entity->getX();
```

### Get Y

```c++
int getY();
```
Get the y position of the entity.

#### Usage

```c++
int y = entity->getY();
```


### Set X

```c++
void setX();
```
Set the x position of the entity.

#### Usage

```c++
entity->setX(4);
```

### Set Y

```c++
void setY();
```
Set the y position of the entity.

#### Usage

```c++
entity->setY(4);
```

### Delete

```c++
~Entity();
```
Delete the entity

#### Usage

```c++
delete entity;
entity = NULL;
```

## Implementation

### Header file

```c++
/*
 * Entity header file
 * The entity can be used to represent a player or enemy - anything that moves independently
 */
#ifndef Entity_h // preprocessor commands to ensure
#define Entity_h // single import of header and code file
#include "Arduino.h" // include arduino functions

class Entity
{
   protected:
     int x; // the x position of the entity
     int y; // the y position of the entity
     int screenWidth; // the screen width in pixels
     int screenHeight; // the screen height in pixels
   public:
      Entity(int x_ = 0, int y_ = 0, int screenWidth_ = 8, int screenHeight_ = 8);
      void move(int moveX = 0, int moveY = 0);
      bool checkCollision(int checkX, int checkY);
      int getX();
      int getY();
      void setX(int x_);
      void setY(int y_);
};
#endif

```

### Class File

```c++
/**
 * Entity class
 * The entity can be used to represent a player or enemy - anything that moves independently
 */
 #include "Entity.h"
 #include "Arduino.h"
/**
 * Constructor
 * int x_ - the x position of the entity
 * int y_ - the y position of the entity
 * int screenWidth_ - the number of pixels in the screen's width
 * int screenHeight_ - the number of pixels in the screen's height
 */
Entity::Entity(int x_, int y_, int screenWidth_, int screenHeight_) {
  x = x_;
  y = y_;
  screenWidth = screenWidth_;
  screenHeight = screenHeight_;
}

/**
 * Move the entity with screen wrap around
 * int moveX - the number of pixels to move in the X direction
 * int moveY - the number of pixels to move in the Y direction
 */
void Entity::move(int moveX, int moveY) {
  x = abs(screenWidth+(x+moveX))%screenWidth;
  y = abs(screenHeight+(y+moveY))%screenHeight;
}

/**
 * checkCollision for point with entity
 * int checkX - x value of point to checkX
 * int checkY - the y vlaue of point to checkY
 * return bool - does the point collide with entity
 */
bool Entity::checkCollision(int checkX, int checkY) {
  return (checkX == x && checkY == y);
}

/**
 * getX - returns the x value of the entity
 * return int x
 */
int Entity::getX() {
  return x;
}

/**
 * getY - returns the y value of the entity
 * return int y
 */
int Entity::getY() {
  return y;
}

/**
 * setX - set the x position of the Entity
 * int x_ - the x position
 */
void Entity::setX(int x_) {
  x = x_;
}

/**
 * setY - set the y position of the Entity
 * int y_ - the y position
 */
void Entity::setY(int y_) {
  y = y_;
}
```
