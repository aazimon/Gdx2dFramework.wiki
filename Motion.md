# Motion
The Motion class simplifies the updating and determining which animation to render when a sprite moves in a given direction. It uses an Animation array and an index for rendering and updated the current Animation.

# interface Motion
The motion interface has the following methods, which is similar to Animation.

* void addEffects(Effects effect);
  * adds Effects to the underlying Animations.
* void draw(SpriteBatch batch, float x, float y);
  * calls the Animation associated with the current direction index.
* Animation getAnimation(int index);
  * returns the Animation at the direction index, null if not valid.
* int getHeight()
  * Returns the Height of this Motion, based on the current Animation.
* int getWidth()
  * Returns the Width of this Motion, based on the current Animation.
* void reset()
  * Resets the Motion, including any Effects. This method is implemented in the BaseMotion. Any class that overrides the reset() should call the BaseMotion reset() method, or implement Effects resets if needed.
* void setColor(Color color)
  * Set the color for all the Animations in this Motion, by the LibGdx Color object. The default is White.
* void setColor(float red, float green, float blue)
  * Set the color for all the Animations in this Motion by percentage (0.0 to 1.0). The default is 1, 1, 1, or white.
* void setColor(int red, int green, int blue)
  * Set the color for all the Animations in this Motion from RGB 0-255 range. The range is converted to a decimal 0.0 to 1.0.
* void setDirection(float direction)
  * Sets the direction of the Motion. This is useful if another motion sets a direction, and the Actor then flips to this motion, they will end up having the same direction.
* void setSize(int width, int height)
  * Sets the size of all the Animations in this Motion to the size that it will be drawn, resizing the image. This will also set the rotation origin to the center of the image.
* void setSound(Sound sound)
  * Sets a Sound on all the Animation in the Motion.
* void setTranslucency(float percent)
  * Sets the translucency of all the Animations in this Motion. This is the percentage that you can see through the image. 1 is normal, no translucency. 0 is fully transparent.
* void update(float deltaTime, float direction);
  * determines the index to use the current Animation based on the direction passed in.
  * updates the current Animation using the current index.

# abstract class BaseMotion implements Motion
The BaseMotion holds common attributes that are shared by all classes: Animation array and currentIndex (for direction). It implements:
  * addEffects(). Adds the effect to the child Animations
  * getAnimation(), returns the animation from the array
  * getHeight() and getWidth() returns values from currentIndex Animation.
  * reset() calls reset on all Animations
  * setColor() calls all the Animations setColor()
  * setSize() calls all the Animations setSize()
  * setSound() calls all the Animations setSound()
  * setTranslucency() calls all the Animations setTranslucency()

# Motion classes
## class SingleMotion extends BaseMotion
This class will render a single Animation, no matter what direction the sprite is moving in.
## class TwoWayMotion extends BaseMotion
This class will determine if the sprite is moving in one of two directions. This Motion could render either up and down directions or right and left directions.
## class FourWayMotion extends BaseMotion
This class will determine if the sprite is moving in one of four Cardinal directions. It will take the direction and determine the closest of the four directions of North, East, South or West.
## class EightWayMotion extends BaseMotion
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

