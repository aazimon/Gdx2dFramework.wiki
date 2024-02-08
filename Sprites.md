# Sprite
These classes are the base sprite classes for all objects on the game screen. They include the Decor and Actor classes

# abstract class Sprite implements Updatable, SpriteUpdate
This is the class that holds all common attributes and methods for game objects. It holds the x and y location, height and width of the object, a BoundingBox, and a flag if this Sprite should be removed.
It has the following methods:
* int getHeight()
* int getWidth()
* float getX()
* float getY()
* Bounds getBounds()
* boolean isRemove()
* void setHeight(int height)
* void setLocation(float x, float y)
* void setRemove(boolean remove)
* void setSize(int width, int height)
* void setWidth(int width)
* void setX(float x)
* void setY(float y)
* abstract boolean doesImpact()
  * Returns if this Sprite moves and can impact other Sprites
* abstract void draw(SpriteBatch batch)
  * Draws the Sprite on the Screen. Location of the Sprite is held internal to the Sprite class, and those values are passed down to the Animation class. Each child class must implement this method for how the child should be drawn.
* abstract void update(float deltaTime)
* boolean contains(Sprite other)
  * Determines if this Sprite contains any points from the other Sprite.
* boolean contains(BoundingBox other)
* void handleCollision(Sprite other)
  * Handle the collision with the other sprite.

# interface Bounds
This interface defines the methods for determining the edges of a Sprite.

# class BoundingBox implements Bounds
This implements the Bounds, including x and y insets from the location, and width and height from the insets.
* boolean contains(BoundingBox other)
  * checks if the other is within, either part of whole, of this BoundingBox.

# interface SpriteUpdate
This interface is used within Movement classes to set the new x and y locations.

# class Decor extends Sprite
This sprite is an object that does not move on the Game screen (It has no Movement attribute). It has an Animation which is rendered to the screen at its location.

# class Actor extends Sprite
This sprite is an object that moves on the Game screen. It has a Movement, a moving Motion and a still Motion.

# abstract class ActorFactory<T extends ForgedActor>
This is a base class for creating multiple Actors on a screen. The ForgedActor extends the Actor class.

# How to use
Constructor
  * decor = new Decor(animation);
  * actor = new Actor(new TwoKeyMovement(Input.Keys.D, Input.Keys.A, 0.3f, true), motion, motionStill);

Within the Game loop
  * decor.update(deltaTime);
  * actor.update(deltaTime);
