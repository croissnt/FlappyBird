# Game

A Flappy Bird–style game written in Java using Swing/AWT. Press the space bar to make the bird jump, steer it through gaps in the pipes, and score points for each pipe you clear.

## Features

- Space-bar controlled bird that jumps on key press and tilts as it falls
- Pipe obstacles drawn as polygons
- Polygon-based collision detection between the bird and pipes
- Score tracking through a simple `ScoreBoardInt` interface

## Controls

| Key | Action |
| --- | ------ |
| `Space` | Make the bird jump |

## Project Structure

All code lives in the `game` package.

| Class / Interface | Description |
| ----------------- | ----------- |
| `Bird` | The player character. Implements `KeyListener` so it jumps when the space key is pressed. Paints itself and applies rotation while falling. |
| `Pipes` | The obstacle. Defined by a shape (an array of `Point`s) and a position, and painted to the screen. |
| `Point` | A simple 2D coordinate with `double` `x` and `y` values. Implements `Cloneable`. |
| `ScoreBoardInt` | Interface with a single method, `increaseScore()`, for incrementing the score. |

### Shared shape API

`Bird` and `Pipes` expose a similar set of geometry methods:

- `getPoints()` returns the shape's vertices as a `Point[]`
- `contains(Point point)` tests whether a point lies inside the shape
- `rotate(int degrees)` rotates the shape
- `collides(game.Polygon other)` tests for a collision with another polygon
- `paint(Graphics brush)` draws the shape

Both also have public `position` (`Point`) and `rotation` (`double`) fields.

### Creating objects

```java
// A bird is built from its shape, starting position, and starting rotation
Bird bird = new Bird(shapePoints, new Point(100, 200), 0);

// Pipes are built from a shape and a position
Pipes pipes = new Pipes(pipeShapePoints, new Point(400, 0));
```

`Bird` is a `KeyListener`, so register it with your window or panel to receive space-bar input:

```java
frame.addKeyListener(bird);
```

## Requirements

- Java Development Kit (JDK) 11 or newer (Swing/AWT is included in the JDK)

## Building and Running

Compile the sources and run the class that contains `main`:

```bash
javac game/*.java
java game.<MainClass>
```

Replace `<MainClass>` with the name of your entry-point class.

## Documentation

Full API documentation is generated with Javadoc. To regenerate it:

```bash
javadoc -d docs game/*.java
```

Then open `docs/index.html` in a browser.

## License

Add your license here.
