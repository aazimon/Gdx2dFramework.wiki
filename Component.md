# Components

The component package provides drawable, updateable interface elements that receive input events through the framework's InputManager.

## Component base class

`Component` is the base type for UI elements. Components have bounds, enabled and visible state, name, and common event-handling/update behavior. `draw(SpriteBatch)` renders the component and `update(float deltaTime)` advances its state. Use `Container` to group child components.

## Component classes

- `Container` is an abstract component that draws a background and routes input to child components. Subclasses implement child drawing and input forwarding.
- `Button` is a clickable component with status-specific animations and font colors, optional click sound, enabled state, and `ClickableListener` callbacks.
- `CheckBox` is a selectable component with status-specific animation and click callbacks.
- `Label` displays text using a BitmapFont and can optionally display an Animation. `makeParagraph(...)` creates wrapped paragraph text.
- `FontComponent` is the shared text-rendering component used by text controls.
- `Status` identifies the visual states `DEFAULT`, `ROLLOVER`, `PRESSED`, and `DISABLED`; supply an Animation for the states used by the component.
- `ClickableListener` receives click notifications from clickable components.

## Use

Register components with the screen, then set their bounds and state animations.

```java
Button button = new Button(normalAnimation, font, "Start");
button.setAnimation(Status.ROLLOVER, hoverAnimation);
button.addButtonListener(name -> startGame());
screen.addComponent(button);
```

`BaseScreen.addComponent` registers the component with its InputManager and draws visible components over the screen's sprites. Update and draw calls are handled by the BaseScreen lifecycle.
