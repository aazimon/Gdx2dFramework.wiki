# Motion
The Motion class simplifies the updating and determining which animation to render when a sprite moves in a given direction. It uses an Animation array and an index for rendering and updated the current Animation.

The motion interface has two method.

* void draw(SpriteBatch batch, float x, float y);
  * calls the Animation associated with the current direction index.

* void update(float deltaTime, float direction);
  * determines the index to use the current Animation based on the direction passed in.
  * updates the current Animation using the current index.

# Motion classes
## SingleMotion
This class will render a single Animation, no matter what direction the sprite is moving in.
## TwoWayMotion
This class will determine if the sprite is moving in one of two directions. This Motion could render either up and down directions or right and left directions.
## FourWayMotion
This class will determine if the sprite is moving in one of four Cardinal directions. It will take the direction and determine the closest of the four directions of North, East, South or West.
## EightWayMotion
This class will determine if the sprite is moving in one of eight Cardinal directions. It will take the direction and determine the closest of the eight directions of North, North East, East, South East, South, South West, West or North West.

# How to use
There are some convenience constructors that will create LoopAnimations when a Texture, tile size, and frame duration are passed in. Another constructor will also take the indices to use in creating the LoopAnimations.

Construction
* fourWayMotion = new FourWayMotion(loopAnimationUp, loopAnimationRight, loopAnimationDown, loopAnimationLeft);
* fourWayMotion = new FourWayMotion(getTexture("DemoCharacter.jpg"), 64, 64, 0.2f, 3, 2, 0, 1);

Within the Game Loop
* Update the Motion
  * fourWayMotion.update(deltaTime, direction);
* Render the Motion
  * fourWayMotion.draw(batch, cx, cy);

