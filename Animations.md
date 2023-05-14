# Animation
The Animation classes are used for rendering images to the screen in a consistent way by encapsulating the difference in concrete implementations.

The Animation interface has four methods
* void draw(SpriteBatch batch, float x, float y)
  * draws the images to the screen at the x and y location
* float getHeight()
  * gets the height of the image in pixels
* float getWidth()
  * gets the width of the image in pixels
* void update(float deltaTime)
  * updates the Animation. This updates animation sequences through the images.



