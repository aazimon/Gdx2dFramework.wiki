# Screens and Maps

The screen package owns screen-level rendering and coordinates sprite maps, collisions, and optional BSP spatial partitioning.

## BaseScreen and ScreenSettings

`BaseScreen` is the framework's LibGDX screen base. `setupScreen(ScreenSettings)` receives the game's SpriteBatch, Viewport, and GameState before the screen is installed. Screen implementations manage their sprite collections and resize dependent objects when the viewport changes.

`ScreenSettings` exposes the screen/game rendering context, including SpriteBatch and Viewport, and is implemented by `BaseGame`.

## Sprite maps and collision

- `SimpleSpriteMap(int layers)` is an abstract BaseScreen implementation that stores sprites by layer, updates and draws them, and handles collision checks. The layer count must be positive; sprites are placed according to their layer.
- `CollisionDetection` performs collision checks between sprites/bounds and delegates collision response to Sprite/Movement behavior.

## BSP types

- `BSPLine(int x1, int y1, int x2, int y2)` represents a partition line; `getSide(x, y)` returns -1 for back, 1 for front, or 0 on the line.
- `Node(BSPLine partition)` stores a partition and front/back nodes, plus actor and decor lists. Its current implementation exposes no public traversal or mutation methods.

## Use

To build a layered sprite screen, extend `SimpleSpriteMap` and implement its inherited `updateSprites`, `drawSprites`, and `addOffCycle` hooks required by `BaseScreen`. `BaseScreen` owns the render loop, input manager, background rendering, component drawing, and screen resource caches. Its `renderCycle` updates and draws the scene while protecting against collection changes during iteration.
