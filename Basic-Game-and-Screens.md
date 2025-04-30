# class BaseGame extends Game
This extends the Game object from LibGdx. Creating the SpriteBatch and OrthographicCamera for 2D game development.
* public void create()
  * This overridden method creates the SpriteBatch and OrthographicCamera objects
* public void dispose()
  * This overridden method calls the dispose method of the SpriteBatch and parent.
* public void render()
  * This overridden method calls the ScreenUtils' clear method and sets the SpriteBatch's projection matrix, then the parent's render() method.
* public void resize(int width, int height)
  * This overridden method calls the parent's resize method and also updates the camera, calling setToOrtho() with the new width and height.
* public void setScreen(Screen screen)
  * This overridden method sets the SpriteBatch into the screen and calls the parent's method.
* static Texture getGlobalTexture(String fileName)
  * This static method is used for Texture that will live beyond a single Screen. It will store them in a HashMap, and when the Game is disposed, the images will be disposed of as well.

# interface Updatable
* update(float deltaTime)

# abstract class BaseScreen implements Screen
This implements the Screen object from LibGdx. It creates the Music, Sound, and Texture objects; storing them in a HashMap and will dispose of them when the Screen is disposed. It also holds the SpriteBatch object for rendering.
* public void addUpdatable(Updatable updatable)
  * This takes updatable objects that don't render to the screen but need to be updated each cycle.
* public void dispose()
  * This overridden method will loop through all the loaded images and call their dispose method.
* public Music getMusic(String fileName)
  * This will create a Music object from the file name passed in and store the music in a Map for correct disposal.
* public Sound getSound(String fileName)
  * This will create a Sound object from the file name passed in and store the sound in a Map for correct disposal.
* public Texture getTexture(String fileName)
  * This will create a Texture object from the file name passed in and store the image in a Map for correct disposal.
* public void render(float deltaTime)
  * This overridden method will clear the screen and render the Background object, then call the GameMap's renderCycle() method.
* public void setupScreen(SpriteBatch batch, Viewport viewport)
  * This method is used within the BaseGame when calling setScreen().
* public void setBackground(Background background)
  * Sets the Background object for the Screen. If the Background is not set, it will render Black.
* public void setGameMap(GameMap gameMap)
  * Sets the GameMap for his Screen.

# InputLocks
This class has static methods for locking Input ID (Keys are Mouse Buttons) so that they only respond to a specific Sprite.

# ScreenInput
This is a utility class for helping with the Y-axis orientation and for getting if button is pressed or just clicked by calling the InputLocks class.
