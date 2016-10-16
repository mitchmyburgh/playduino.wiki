# Snake Class

The snake class is a linked list that handles movement and collision checking for the snake

## Usage

The Entity class can be used as follows

```c
// import
#include "Snake.h"

// variables
Snake* snake;

// setup function
void setup() {
  Serial.begin(9600); // serial is for outputting to the console
  randomSeed(analogRead(0)); // intitilise the random number generator
  snake = new Snake(4,7); // initialise the entity
}

// loop function
void loop() {
  Snake* currentNode = snake;
  do{
   Serial.println(currentNode->getNode()->getX());
   Serial.println(currentNode->getNode()->getY());
   currentNode = currentNode->getNext();
  } while (currentNode != NULL);
  snake->addNode();
  snake->move(1, 0);
  if (snake->checkCollision()){
    Serial.println("Collision");
  }
}
```

## Instance Variables

```c++
Entity* node; // each snake has an entity as a node
Snake* next; // the next snake in the linked list
int moveX = 0; // the previous x move from propogating down the snake
int moveY = 0; // teh previous y move for propogation down the snake
bool collidable = false; // is the current snake allowed to collide with other snakes
```

## Methods

### Constructor

```c++
Snake(int x_ = 0, int y_ = 0, int screenWidth_ = 8, int screenHeight_ = 8);
```

Creates a new snake object at `x_`, `y_`.

#### Usage

```c++
Snake* snake = new Snake(1,1);
```

### Move

```c++
void move(int moveX = 0, int moveY = 0);
```

Move the Snake such that its new position of its head is `(x + moveX, y + moveY)`, and all other snake nodes are moved by the previous movement of the node above them. If `moveX` and `moveY` are both 0 then teh snake moves in its current direction. Wraps around the screen.

#### Usage

```c++
snake->move(1,1);
```

### Add node
```c++
void addNode();
```
Adds a node to the tail of the snake.

#### Usage

```c++
snake->addNode();
```

### Get Next

```c++
Snake* getNext();
```

Get next snake. (next item in linked list)

#### Usage

```c++
snake->getNext();
```

### Get Node
```c++
Entity* getNode();
```
Get the current snake's node, which is an entity and handles its own movement and collision detection.

#### Usage

```c++
int x = snake->getNext()->getNode()->getX();
```


### Add Next
```c++
void addNext();
```

Add a tail to the current snake node. Preference shoudl be given to using `addNode`.

#### Usage

```c++
int x = snake->getNext()->addNext();
```

### Check Collision

```c++
bool checkCollision();
```

Check collision with Snake and itself.

#### Usage

```c++
bool col = snake->checkCollision();
```

### Set Collidable

```c++
void setCollidable(bool col);
```
Setting collidable to false means that and collision with this node in `checkCollision()` will be ignored.

#### Usage

```c++
snake->setCollidable(true);
```

### Get Collidable

```c++
bool getCollidable();
```
Get if the snake node is collidable

#### Usage

```c++
bool col = snake->getCollidable();
```

### Destructor

```c++
~Snake();
```

#### Usage

```c++
delete snake;
snake = NULL;
```

## Implementation

### Header file

```c++
/*
 * Snake header file
 * The The snake is a linked list of Entities
 */
#ifndef Snake_h // preprocessor commands to ensure
#define Snake_h // single import of header and code file
#include "Arduino.h" // include arduino functions
#include "Entity.h"

class Snake
{
  private:
      Entity* node; // each snake has an entity as a node
      Snake* next; // the next snake in the linked list
      int moveX = 0; // the previous x move from propogating down the snake
      int moveY = 0; // the previous y move for propogation down the snake
      bool collidable = false; // is the current snake allowed to collide with other snakes
   public:
      Snake(int x_ = 0, int y_ = 0, int screenWidth_ = 8, int screenHeight_ = 8);
      void move(int moveX = 0, int moveY = 0);
      void addNode();
      Snake* getNext();
      Entity* getNode();
      void addNext();
      bool checkCollision();
      void setCollidable(bool col);
      bool getCollidable();
      // destructor : destroy objects at end of runtime
      ~Snake();
};
#endif

```

### Class File

```c++
/*
 * Snake class file
 * The The snake is a linked list of Entities
 */
 #include "Snake.h"
 #include "Arduino.h"
 #include "Entity.h"

/**
 * Constructor
 * int x_ - the x position of the entity
 * int y_ - the y position of the entity
 * int screenWidth_ - the number of pixels in the screen's width
 * int screenHeight_ - the number of pixels in the screen's height
 */
Snake::Snake(int x_, int y_, int screenWidth_, int screenHeight_) {
  node = new Entity(x_, y_, screenWidth_, screenHeight_);
  //hold the previous move for propogation down the snake
  moveX = 0;
  moveY = 0;
  next = NULL;
}

/**
 * Add node to the snake
 * Adds teh node to the end of the snake and at the same position as the last node
 */
void Snake::addNode() {
  Snake* currentNode = this;
  while (currentNode->getNext() != NULL){
    currentNode = currentNode->getNext();
  }
  currentNode->addNext();
}

/**
 * Get teh ndoe for the current snake part
 */
Entity* Snake::getNode() {
  return node;
}

/**
 * Get the next snake part
 */
Snake* Snake::getNext() {
  return next;
}

/**
 * Add a node after the current one (in the same position)
 */
void Snake::addNext() {
  next = new Snake(node->getX(), node->getY());
  next->setCollidable(false); //the node is currently under another node so dont make it collidable
}

/**
 * Move the snake
 * int x_ - the number of pixels in the x-direction to move
 * int y_ - the number of pixels in the y direction to move
 */
void Snake::move(int x_, int y_){
  if (x_ == 0 && y_ == 0){ //continue moving in the same direction
    x_ = moveX;
    y_ = moveY;
  } else {
    collidable = true;  //the last pixel becomes collidable when it is no longer covered by a pixel
  }
  if (moveX != 0 || moveY != 0){
    node->move(x_, y_);
  }
  if (this->getNext() != NULL){
    this->getNext()->move(moveX, moveY); //propogate movement down the linked list
  }
  //store current movement for next loop
  moveX = x_;
  moveY = y_;
}

/**
 * Check collision of the snake with itsself
 */
bool Snake::checkCollision() {
  int prevX = this->getNode()->getX();
  int prevY = this->getNode()->getY();
  Snake* currentNode = this->getNext();
  while (currentNode != NULL) { //loop over nodes
     if (currentNode->getNode()->checkCollision(prevX, prevY) && currentNode->getCollidable()){
       return true;
     }
     currentNode = currentNode->getNext();
  }
  return false;
}

/**
 * Get if the current node is able to collide
 */
bool Snake::getCollidable(){
  return collidable;
}

/**
 * Set if the current node is able to collide
 */
void Snake::setCollidable(bool col){
  collidable = col;
}
 /*
  * Destructor
  */
Snake::~Snake(){
  delete node;
  delete next; // delete single object pointer
}
```
