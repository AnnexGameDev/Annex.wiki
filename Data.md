# Shared
Shared data structures are customized reference-type wrappers around primitive data types which help different objects in your game look at the same primitive data type. They function exactly as pointers, but can be more complex.

The goal of shared data structures is to share values across multiple objects.

``` CSharp
public class Player
{
    public string Name;
}

public static void Main() {
    var player1 = new Player();
    var player2 = new Player();

    player1.Name = "Bob";
    player2.Name = player1.Name;
    player1.Name = "Alice";

    Console.WriteLine(player2.Name); // Prints Bob
    Console.WriteLine(player1.Name); // Prints Alice
}
```

To help share string values between different objects, Annex introduces the shared string.

``` CSharp
using Annex.Data.Shared;

public class Player
{
    public String Name;
}

public static void Main() {
    var player1 = new Player();
    var player2 = new Player();

    player1.Name = new String("Bob");
    player2.Name = player1.Name;
    player1.Name.Set("Alice");

    Console.WriteLine(player2.Name); // Prints Alice
    Console.WriteLine(player1.Name); // Prints Alice
}
```
There is a lot of use for shared data types in graphical components when attributes can change dynamically. For example, if you're rendering a player, where you render his sprite depends on where the player is.

``` CSharp
// This is not valid Annex code.
public class Player : IDrawableObject
{
    private readonly SurfaceContext _sprite;

    // Put the player at 0,0
    public Vector Position = new Vector(0, 0);

    public Player() {
        this._sprite = new SurfaceContext("sprite.png") {
            RenderSize = new Vector(100, 100),
            Position = this.Position
        };
    }

    public void Draw(IDrawableContext surfaceContext) {
        // Each time we draw the player, we need to manually update the position of
        // where we render the sprite, otherwise the player will not appear to move.
        this._sprite.Position = this.Position;
        surfaceContext.Draw(this._sprite);
    }
}

With a shared vector, however, things get a lot simpler.

``` CSharp
using Annex.Data.Shared;

// Still not valid Annex code.
public class Player : IDrawableObject
{
    private readonly SurfaceContext _sprite;

    // Put the player at 0,0
    public Vector Position = new Vector(0, 0);

    public Player() {
        this._sprite = new SurfaceContext("sprite.png") {
            RenderSize = new Vector(100, 100),
            RenderPosition = this.Position
        };
    }

    public void Draw(IDrawableContext surfaceContext) {
        // With a shared vector, we no longer need to manually update the position here.
        surfaceContext.Draw(this._sprite);
    }
}
```

If that hasn't fully convinced you to use these shared vector types, I encourage you to use them anyways. Once you realize you need them, you'll be glad that you have been using them.

## String
Defines a string that can be shared across objects.

Example: Rendering a player name above their head.
``` CSharp
using Annex.Data.Shared;

public class Player : IDrawableObject
{
    public readonly String PlayerName;
    private readonly String PlayerNameFont;

    public readonly Vector Position;
    
    private readonly TextContext _hoverName;

    public Player() {
        this.Position = new Vector(0, 0);
        this.PlayerName = new String("Alex");
        this.PlayerNameFont = new String("Open Sans.ttf");

        this._hoverName = new TextContext(this.PlayerName, this.PlayerNameFont) {
            RenderPosition = this.Position,
            FontColor = RGBA.White,
            FontSize = 14
        };
    }

    // Since the PlayerName field is a shared string, the game will always render whatever
    // the player name is, even if its value has been changed at any RenderPosition.
    public void Draw(IDrawableContext surfaceContext) {
        surfaceContext.Draw(this._hoverName);
    }
}
```

## Vector
Defines a two-dimentional vector that can be shared across objects.

## OffsetVector
A type of shared vector which applies an offset (which can also be a shared vector) to the base vector.

> OffsetVector = BaseVector + OffsetVector

## ScalingVector
A type of shared vector which applies a scale (which can also be a shared vector) to the base vector.

> ScalingVector = BaseVector * OffsetVector

## ScallingOffsetVector
A type of shared vector which applies a scaling offset to a base vector.

> ScallingOffsetVector = BaseVector + (OffsetVector * ScalingVector)

## OffsetScalingVector
A type of shared vector which applies an offset to a scaling vector.

> OffsetScalingVector = OffsetVector + (BaseVector * ScalingVector)

# Other
There are other data structures that could be considered shared, but shouldn't really be used as such.

## Entity
Useful for camera internals.

## IntRect
Useful for graphics internals.

## RGBA
Useful for graphics.