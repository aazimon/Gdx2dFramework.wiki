# Background

Backgrounds draw behind screen contents and receive screen origin and dimensions so they can account for the visible viewport.

## Background interface

- `addAnimation(Animation animation)` sets the background's visual content.
- `draw(SpriteBatch batch)` renders the background.
- `setScreenOrigin(int x, int y)` sets the visible screen origin.
- `setScreenSize(int width, int height)` supplies the visible area dimensions.
- `update(float deltaTime)` comes from `Updatable` and advances the background animation.

## FixedBackground

`FixedBackground(Animation animation, boolean stretch)` holds the image at the screen origin. When `stretch` is true, the animation is resized to the screen size. Otherwise, it tiles the animation across the area using the animation's dimensions.

## Use

```java
Background background = new FixedBackground(backgroundAnimation, false);
background.setScreenOrigin(viewX, viewY);
background.setScreenSize(viewWidth, viewHeight);
background.update(deltaTime);
background.draw(batch);
```

Set origin and size when the viewport changes, and draw while the SpriteBatch is active.
