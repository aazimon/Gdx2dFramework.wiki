# BaseScreen
This implements the Screen object form LibGdx. It creates the Background Color and a Map storing loaded images so they may be disposed of correctly. It also holds the SpriteBatch object for rendering.
* public void dispose()
  * This overridden method will loop through all the loaded images and call their dispose method.
* public Texture getTexture(String fileName)
  * This will create a Texture object from the file name passed in and store the image in a Map for correct disposal.
* public void render(float deltaTime)
  * This overridden method will clear the screen, and render the background color, then call SpriteBatch's start and end, while calling a renderChild() method.
* protected abstract void renderChild(float deltaTime)
  * This abstract method is implemented in child classes, where the developer will implement rendering of their game.
* public void setBatch(SpriteBatch batch)
  * This method is used to set the Spritebatch object.
* public void setBackgroundColor(Color color)
  * Sets the color of the Screen's background, taking a LigGdx Color. The default is Black.
* public void setBackgroundColor(float red, float green, float blue)
  * Sets the color of the Screen's background by percentage (0.0 to 1.0). The default is 0, 0, 0, or Black.
* public void setBackgroundColor(int red, int green, int blue)
  * Sets the color of the Screen's background by RGB 0-255 range. The range is converted to decimal 0.0 to 1.0.
