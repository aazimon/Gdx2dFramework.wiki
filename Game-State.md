# Game and States

`BaseGame` supplies the LibGDX game loop setup and connects screens and high-level game states. The state package is for game flow such as menu, play, win, and lose states.

## BaseGame

`BaseGame` extends LibGDX `Game` and implements `GameStateController` and `ScreenSettings`. It creates a SpriteBatch and camera/Viewport, clears and renders the active screen, resizes the viewport, disposes shared resources, and offers `getGlobalTexture(String fileName)` for cached textures disposed with the game.

Use `setScreen(Screen)` with a `BaseScreen`, which receives the game rendering context through `setupScreen`. `setGameState(GameState)` installs and activates a non-null state.

## State types

- `GameState` is an abstract `Updatable` state with `activateState()`, `deactivateState()`, and `update(float deltaTime)`. It can transition through `changeState(GameState)` and receives a `GameStateController` from the game.
- `GameStateController` lets a state request `setGameState(GameState)` or `setScreen(Screen)`.
- `NullState` is an empty default state with no activation, update, or deactivation work.
- `Updatable` is the common `update(float deltaTime)` contract; delta time is in seconds.

## Use

```java
public final class PlayingState extends GameState {
    @Override public void activateState() { }
    @Override public void deactivateState() { }
    @Override public void update(float delta) {
        if (playerWon()) changeState(new WonState());
    }
}
```

Install the initial screen and state from the concrete game's lifecycle after `BaseGame.create()` has initialized the batch and viewport.
