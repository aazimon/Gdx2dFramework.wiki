#ScriptActions
ScriptActions are used within the ScriptMovement to lay out a sequence of movements.

# abstract class ScriptAction
The ScriptAction is an abstract class (base class) for all Actions within the Script. ScriptAction runs in a sequence of events: setup, update, and completion. This base class has the following attributes:
  * xUpdate, yUpdate: the current movement update within the game loop.
  * duration: the time for this action, if set.
  * direction, speed: the values for this action.
  * currentTime: time tracker.
  * initialDirection, initialSpeed: the values when the ScriptAction starts.
  * changeInDirection, changeDirectionGradually: used in some actions to slowing change the direction over the action's duration, producing an arch.
  * done: flag for when the action has completed.

Methods in the ScriptAction
* getDirection(), getSpeed(), getXUpdate(), getYUpdate(), isDone(), setSpeed(float speed)
* void setup(float direction, float speed)
  * The ScriptMovement calls this to set values to begin, often taking the values from the previous action.
* void update(float deltaTime, SpriteUpdate spriteUpdate)
  * this is called from the ScriptMovement's update method, it in turn calls the abstract method updateChild() for detail implementation.
* void updateChild(float deltaTime, SpriteUpdate spriteUpdate)
* void calculateMagnitudesByDirection(float direction, float updateSpeed)
  * This is a convenient method to calculate a game loop's X and Y updates.
* float getUpdatedDirection(float deltaTime)
  * This calculates a gradual change in direction, base on the total duration.
* float getPercentComplete()
  * the calculates the percentage complete, based on the currentTime and total duration.

# ScriptAction classes
## abstract class AbstractDestinationAction<T> extends ScriptAction
This base class is for actions that move from one location to a specific destination action. It has code to insure it reaches the goal destination and not go over.
## class DestinationAction extends AbstractDestinationAction<Integer>
This class extends the AbstractDestinationAction, to move from the current location to a set destination. This class can have multiple locations to move to.
## class RandomDestinationAction extends AbstractDestinationAction<Supplier<Integer>>
This class extends the AbstractDestinationAction, to move from the current location to a random destination, base on the Supplier passed in. This class can have multiple locations to move to.
## class ChangeSpeedAction extends ScriptAction
This class accelerates or decelerates over a duration.
## class EasingAction extends ScriptAction
This class accelerates or decelerates over a duration, but eases into the destination, or eases out of the start location.
## class TimeMoveAction extends ScriptAction
This class moves the script for a set duration and speed, without guaranteeing its stopping point.
## class WaitAction extends ScriptAction
This class makes the Actor to wait for the set duration. It can also change the direction.
## class GoToAction extends ScriptAction
This class has the parent ScriptMovement and calls the parent's gotToAction() passing in the action to start next. The updateChild() method does nothing.
## class MoveAction extends ScriptAction
This class will move at the speed and direction passed in, without stopping.