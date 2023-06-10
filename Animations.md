# Animation
The Animation classes are used for rendering images to the screen in a consistent way by encapsulating the difference in concrete implementations.

The Animation interface has eight methods.
* void draw(SpriteBatch batch, float x, float y)
  * draws the images to the screen at the x and y location
* float getHeight()
  * gets the height of the image in pixels
* float getWidth()
  * gets the width of the image in pixels
* void setColor(Color color)
  * Set the color for the Animation, taking a LigGdx Color. The default is White.
* void setColor(float red, float green, float blue)
  * Set the color for the Animation, by percentage (0.0 to 1.0). The default is 1, 1, 1, or white.
* void setColor(int red, int green, int blue)
  * Set the color for the Animation by RGB 0-255 range. The range is converted to a decimal 0.0 to 1.0.
* void setSize(float width, float height)
  * Sets the size of the Animation to the size that it will be drawn as, resizing the image. This will also set the rotation origin to the center of the image, if the Animation can be rotated.
* void update(float deltaTime)
  * updates the Animation. This updates animation sequences through the images.

# BaseAnimation
The BaseAnimation holds common attributes that are shared by all classes.
* width and height of the image
* originX and originY of the image for rotation
* rotation of the image in degrees

# Animation classes
## StaticAnimation
This class is for a single image.
## LoopAnimation
This class is for a sequence of images that loops continuously. It can also loop a set number of times.
## BounceAnimation
This class is for a sequence of images that bounces back and forth continuously. It can also bounce a set number of times, each duration being one bounce. For example, a bounce of one will go through the sequence forward once.
## RandomAnimation
This class is for a sequence of images that randomly displays an image continuously. It can also randomly display images a set number of times. The number of images is based on the length of the total duration.
## LayeredAnimation
This class takes Animations classes and adds them to a list, for updating and rendering. The first Animation added will be at the bottom and additional Animations will render on top of them.

# How to use
Most Animation classes take the duration of each frame and a TextureRegion. An alternate constructor also takes the number of "loops."
Within your code, you will call the update() and draw() methods in the Game loops.

Construction of a LoopAnimation
* loopAnimation1 = new LoopAnimation(0.1f, textureRegions1[0], 3);

Within the Game loop
* Update the Animation sequence.
  * loopAnimation1.update(deltaTime);
* Render the Animation.
  * loopAnimation1.draw(batch, 10, 100);

