# Movement
The Movement class simplifies handling inputs or instructions and determines a direction for an Actor (Sprite).

# interface Movement
The motion interface has the following methods.
* float getDirection()
  * returns the direction of the movement in degrees (0 to 360)
* float getCurrentSpeed()
  * Returns the current speed of the Movement.
* void handleCollision(SpriteUpdate spriteUpdate, BoundingBox other)
  * Handle the collision between the Sprite and a BoundingBox. All Sprites have BoundingBoxes
* boolean isChangingLayer()
  * Returns if the movement is going from one Screen layer to another.
* void update(float deltaTime, SpriteUpdate spriteUpdate)
  * This method takes the delta time since the last update and a SpriteUpdate. It determines the movement since the last update and allows setting the update amounts to the SpriteUpdate. The amount of the movement is also returned through the getXUpdate() and getYUpdate().
* void reset()
  * Reset the Movement to its original state.
* void setParent(Sprite sprite)
  * This sets a parent sprite that contains the Movement. This is needed for some movements to lock Inputs.
* void setSpeed(float speed)
  * Set the speed, as in pixels per second.

# abstract class BaseMovement implements Movement
The BaseMovement holds attributes common to Movement classes. It has: xUpdate, yUpdate, direction, speed, and parent. It implements the following methods.
* float getDirection()
* float getCurrentSpeed()
* Sprite getParent()
* boolean isChangingLayer()
* void reset()
* void setParent()
* void setSpeed(float speed)
* protected void calculateMagnitudesByDirection(float direction, float updateSpeed)
  * Calculates the X and Y update values based on the direction and updateSpeed. The updateSpeed is the number of pixels per second. If the updateSpeed is zero it does not calculate magnitudes, setting those to zero.
# abstract class BaseMouseMovement extends BaseMovement
This adds functionality related to mouse movements. It adds two flags, active and buttonActivated, and buttonID, xClickOffSet, yClickOffSet, xUpdateLoc, and yUpdateLoc. It implements the following methods.
* void setButtonActivated(boolean buttonActivated)
* isOverActor(int x, int y, SpriteUpdate spriteUpdate)

# class Direction
This is a utility class for aiding with Directions. It contains constants for 16 cardinal directions and the following static method.
* float getDirection(double originX, double originY, double destinX, double destinY)
  * Takes two points and finds the direction from the original to the destination.
* float nearest4thDirection(float degree)
  * Converts any degree into one of the four Cardinal directions
* float nearest8thDirection(float degree)
  * Converts any degree into one of the eight Cardinal directions
* float convertTo360Degrees(float degree)
  * Take a degree and ensure that it is between zero and 360.

# Movement classes
Most of these extend the BaseMovement. The mouse movements extend the BaseMouseMovement.
## NoMovement
This class has no action, but it does have direction. It implements the Movement interface.
## SingleMovement
This class performs a single directional movement, not stopping.
## TwoKeyMovement
This class takes two key codes and performs a movement in two opposing directions. Either Vertical or Horizontal.
## FourKeyMovement
This class takes four key codes and performs a movement in the four cardinal directions (north, south, east, and west).
## MouseMovement
This class takes a mouse code and, upon a click, moves an Actor to that location via a straight line.
## MouseDragMovement
This class takes a mouse code and, upon a click and hold, moves an Actor with the mouse cursor. It can be set to click and then move with the mouse.
## MouseLayerDragMovement
This class is like the MouseDragMovement, except that when the Actor is clicked, it will change layers, either up one or down one.
## ScriptMovement
This class takes ScriptActions and performs movement based on the script. This Movement stores a List of ScriptAction, playing them in sequence until all are done. The handleCollision() method will stop movement on a collision, but will retry to move until it completes the action. It implements the Movement interface.
  * void goToAction(int newIndex)
    * Sets the newIndex as the currentIndex and sets up that action. If the index is greater than the size of the array an IllegalArgumentException will be thrown. If the newIndex is set to zero or outside the number of ScriptActions, this will throw an IllegalArgumentException.
  * void nextAction()
    * this cause the current action to stop and proceed to the next action.
  * void reset()
    * Resets the ScriptMovement to its initial state so that it could start over.

# How to use
There are some convenience constructors that will create LoopAnimations when a Texture, tile size, and frame duration are passed in. Another constructor will also take the indices to use in creating the LoopAnimations.

Construction

    twoKeyMovement = new TwoKeyMovement(Input.Keys.RIGHT, Input.Keys.LEFT, 2.5f, true);
    movement = new MouseMovement(Input.Buttons.LEFT, 1f);

Within the Game Loop

    Update the Movement
        twoKeyMovement.update(deltaTime, this); // Where this is the Actor class.

ScriptMovement usage

    ScriptMovement movement = new ScriptMovement(new ChangeSpeedAction(0.8f, Direction.NORTH, 3f));
    movement.addAction(new TimeMoveAction(Direction.EAST, .8f, 4f));
    movement.addAction(new WaitAction(1f, Direction.SOUTH));