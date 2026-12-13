# Input

The input package adapts LibGDX input callbacks into framework events, viewport-aware coordinates, listener dispatch, and per-Sprite input locks. Movement classes and UI components can consume input through this layer.

## InputEvent and listeners

`InputEvent` carries the event details delivered to listeners. `InputListener` defines the event callbacks. `KeyInputListener` and `MouseInputListener` specialize the listener contracts for keyboard and pointer events.

## InputManager

`InputManager` is the LibGDX input processor and listener dispatcher. Add listeners with `addInputListener(InputListener)`; it dispatches key down/up/typed, mouse move, scroll, touch down/up/drag/cancel events. `resize(Viewport)` updates coordinate conversion and viewport bounds. Call `dispose()` when the manager is no longer needed.

## InputLocks

Tracks which Sprite owns an input ID. `add(inputId, sprite)` locks it to a Sprite; `isLocked` and `isLockedOn` query ownership. `remove`, `removeAll`, `clear`, and `cancelRemove` manage lock lifecycle.

## ScreenInput

Stores screen pointer location and delta, exposes `getX()`, `getY()`, `getDeltaX()`, and `getDeltaY()`, and checks button press state with `isButtonJustPressed(buttonID, sprite)` / `isButtonPressed(buttonID, sprite)`. Call `resize(Viewport)` when the screen viewport changes.

## Use

```java
InputManager input = new InputManager(viewport);
input.addInputListener(component);
Gdx.input.setInputProcessor(input);
```

Keep input registration and coordinate conversion aligned with the active screen's viewport. Detach or dispose the manager when replacing the screen if its listeners should no longer receive events.
