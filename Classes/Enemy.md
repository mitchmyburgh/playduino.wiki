# Enemy Class

The enemy inherits many methods from [Entity](https://github.com/mitchmyburgh/playduino/wiki/Entity). Enemies are one point.

## Usage

The Enemy class can be used as follows

```c
// import
#include "Enemy.h"

// variables
Enemy* enemy;

// setup function
void setup() {
  Serial.begin(9600); // serial is for outputting to the console
  randomSeed(analogRead(0)); // intitilise th random number generator
  enemy = new Enemy((int)floor(random(8)), (int)floor(random(8))); // initialise the enemy
}

// loop function
void loop() {
  Serial.println(enemy->getX());
  Serial.println(enemy->getY());
  enemy->move(1, 1);
  if (enemy->checkCollision(0,0)) {
    Serial.println("collision");
  }
}
```

## Instance Variables

```c++
// The Enemy has the same instance variables as an Entity
```

## Methods

```c++
// Enemy has the same methods as Entity
```

### Constructor

```c++
Enemy(int x_ = 0, int y_ = 0, int screenWidth_ = 8, int screenHeight_ = 8);
```

Creates a new enemy object at `(x_, y_)` with screen size `screenWidth_ x screenHeight_`

#### Usage

```c++
Enemy* enemy = new Enemy(5, 4);
```

### Move

```c++
void move(int moveX = 0, int moveY = 0);
```

Move the enemy. This differs from the `move` function of [Entity](https://github.com/mitchmyburgh/playduino/wiki/Entity) as it does not wrap around the screen.

#### Usage

```c++
enemy->move(-1, 1);
```

### Delete

```c++
~Enemy();
```
Delete the enemy

#### Usage

```c++
delete enemy;
enemy = NULL;
```

## Implementation

### Header file

```c++
/*
 * Enemy header file
 * An Enemy
 */
#ifndef Enemy_h // preprocessor commands to ensure
#define Enemy_h // single import of header and code file
#include "Arduino.h" // include arduino functions
#include "Entity.h"

class Enemy : public Entity
{
   public:
      Enemy();
      Enemy(int x_, int y_);
      Enemy(int x_, int y_, int screenWidth_, int screenHeight_);
      void move(int moveX = 0, int moveY = 0);
};
#endif
```

### Class File

```c++
/*
 * Enemy header file
 * An Enemy
 */
 #include "Enemy.h"
 #include "Arduino.h"

/**
 * Constructor
 * int x_ - the x position of the entity
 * int y_ - the y position of the entity
 * int screenWidth_ - the number of pixels in the screen's width
 * int screenHeight_ - the number of pixels in the screen's height
 */
Enemy::Enemy() : Entity(0, 0, 8, 8) {
  randomSeed(analogRead(0));
}

/**
 * Constructor
 * int x_ - the x position of the entity
 * int y_ - the y position of the entity
 * int screenWidth_ - the number of pixels in the screen's width
 * int screenHeight_ - the number of pixels in the screen's height
 */
Enemy::Enemy(int x_ = 0, int y_ = 0) : Entity(x_, y_, 8, 8) {
  randomSeed(analogRead(0));
}

/**
 * Constructor
 * int x_ - the x position of the entity
 * int y_ - the y position of the entity
 * int screenWidth_ - the number of pixels in the screen's width
 * int screenHeight_ - the number of pixels in the screen's height
 */
Enemy::Enemy(int x_ = 0, int y_ = 0, int screenWidth_ = 8, int screenHeight_ = 8) : Entity(x_, y_, screenWidth_, screenHeight_) {
  randomSeed(analogRead(0));
}

/**
 * Move the entity with screen wrap around
 * int moveX - the number of pixels to move in the X direction
 * int moveY - the number of pixels to move in the Y direction
 */
void Enemy::move(int moveX, int moveY) {
  x += moveX;
  y += moveY;
  if (y >= screenHeight) {
    setY((int)(-1*floor(random(8))));
    setX((int)floor(random(8)));
  }
  if (x >= screenWidth) {
    setY((int)(-1*floor(random(8))));
    setX((int)floor(random(8)));
  }
}
```
