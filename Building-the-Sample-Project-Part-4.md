# Player Position
Now that we have a player being drawn, let's hook it up to some user input so that it moves around the game world. Since we want the player to move around, we'll want to add a position vector to the player class.

```CSharp
using Annex.Data;
using Annex.Data.Shared;
using Annex.Graphics;
using Annex.Graphics.Contexts;

namespace SampleProject.Models
{
    public class Player : IDrawableObject
    {
        public readonly Vector Position;

        private readonly TextureContext _sprite;
        private readonly TextContext _hoverText;

        public readonly String Name;

        public Player() {
            this.Position = new Vector(0, 0);
            this.Name = "Player Name";
            
            this._sprite = new TextureContext("player.png") {
                SourceTextureRect = new IntRect(0, 0, 96, 96)
            };
            this._hoverText = new TextContext(this.Name, "Augusta.ttf") {
                FontColor = RGBA.White,
                BorderColor = RGBA.Black,
                BorderThickness = 3,
                FontSize = 16
            };
        }

        public void Draw(IDrawableContext context) {
            context.Draw(this._sprite);
            context.Draw(this._hoverText);
        }
    }
}
```

We'll also want to render the player sprite and the hover text based on the position.

``` CSharp
using Annex.Data;
using Annex.Data.Shared;
using Annex.Graphics;
using Annex.Graphics.Contexts;

namespace SampleProject.Models
{
    public class Player : IDrawableObject
    {
        public readonly Vector Position;

        private readonly TextureContext _sprite;
        private readonly TextContext _hoverText;

        public readonly String Name;

        public Player() {
            this.Position = new Vector(0, 0);
            this.Name = "Player Name";
            
            this._sprite = new TextureContext("player.png") {
                SourceTextureRect = new IntRect(0, 0, 96, 96),
                RenderPosition = this.Position
            };
            this._hoverText = new TextContext(this.Name, "Augusta.ttf") {
                RenderPosition = this.Position,
                FontColor = RGBA.White,
                BorderColor = RGBA.Black,
                BorderThickness = 3,
                FontSize = 16
            };
        }

        public void Draw(IDrawableContext context) {
            context.Draw(this._sprite);
            context.Draw(this._hoverText);
        }
    }
}
```

# Camera
For fun, let's have the camera follow the player around. Add this snippet to the Level1 scene constructor.

``` CSharp
var camera = GameWindow.Singleton.Context.GetCamera();
camera.Follow(this._player.Position);
```

# Keyboard Input
Now, let's figure out how we want to handle user input to modify the player position. There are two ways we can do this. 

## Approach 1: Event Handlers
Our first option is to override a user input function in the scene.

``` CSharp
public override void HandleKeyboardKeyPressed(KeyboardKey key) {
    float speed = 1;
    switch (key) {
        case KeyboardKey.Up:
            this._player.Position.Y -= speed;
            break;
        case KeyboardKey.Down:
            this._player.Position.Y += speed;
            break;
        case KeyboardKey.Left:
            this._player.Position.X -= speed;
            break;
        case KeyboardKey.Right:
            this._player.Position.X += speed;
            break;
    }
}
```

This will work, but try it out for yourself and see why it's not good. Computer keyboards have a delay mechanism in place so that your keypresses aren't spammed. It's why when you open up Notepad and hold the F key, it only writes one single character in the first second. It's followed by a small delay before spamming the rest of the F's. If you try and run the program using this event handling method for player movement, you'll see that same behavior if you hold any of the arrow keys. The player will jump for a brief moment, pause, and then keep moving. If this works for you, fine. But there's a much better approach we can take.

## Approach 2: Probing
What we'll do is add a game event to constantly probe the game window context to see if a particular key is down. If it's down, we'll modify the player position. Since this event is a part of the scene, if we switch scenes, the event won't be run.

```CSharp
public class Level1 : Scene
{
    private readonly GrassyPlain _grassyPlain;
    private readonly Player _player;

    public Level1() {
        this._grassyPlain = new GrassyPlain();
        this._player = new Player();

        var camera = GameWindow.Singleton.Context.GetCamera();
        camera.Follow(this._player.Position);

        this.Events.AddEvent(PriorityType.INPUT, HandlePlayerInput, 10);
    }

    private ControlEvent HandlePlayerInput() {
        var ctx = GameWindow.Singleton.Context;

        float speed = 1;
        if (ctx.IsKeyDown(KeyboardKey.Up)) {
            this._player.Position.Y -= speed;
        }
        if (ctx.IsKeyDown(KeyboardKey.Down)) {
            this._player.Position.Y += speed;
        }
        if (ctx.IsKeyDown(KeyboardKey.Left)) {
            this._player.Position.X -= speed;
        }
        if (ctx.IsKeyDown(KeyboardKey.Right)) {
            this._player.Position.X += speed;
        }

        return ControlEvent.NONE;
    }
```

# Offset Vectors
This works, but there's some tweaking we need to do. The RenderPosition for any TextContext or TextureContext is the top left position. 

![](https://i.imgur.com/pz9a625.png)

This is where offset vectors come in handy. If we're drawing at position (0,0), then we want the ACTUAL player position to be roughly (48, 90). Another way to think about it is, if our player position is at (48, 90), then the place we want to draw is at position (0, 0). Wherever our player is, we want to offset where we draw by (-48, -90). Since we're applying a flat offset, we'll use an OffsetVector.

``` CSharp
using Annex.Data;
using Annex.Data.Shared;
using Annex.Graphics;
using Annex.Graphics.Contexts;

namespace SampleProject.Models
{
    public class Player : IDrawableObject
    {
        public readonly Vector Position;

        private readonly TextureContext _sprite;
        private readonly TextContext _hoverText;

        public readonly String Name;

        public Player() {
            this.Position = new Vector(0, 0);
            this.Name = "Player Name";
            
            this._sprite = new TextureContext("player.png") {
                SourceTextureRect = new IntRect(0, 0, 96, 96),
                RenderPosition = new OffsetVector(this.Position, new Vector(-48, -90))
            };
            this._hoverText = new TextContext(this.Name, "Augusta.ttf") {
                RenderPosition = this.Position,
                FontColor = RGBA.White,
                BorderColor = RGBA.Black,
                BorderThickness = 3,
                FontSize = 16
            };
        }

        public void Draw(IDrawableContext context) {
            context.Draw(this._sprite);
            context.Draw(this._hoverText);
        }
    }
}
```

If you run the game, you'll see that this change gives us our desired result. We can know this because the hover text is still rendering using the player position. Because of this, we can expect the text to start to render right underneath the player position. And, this is what we see.

![](https://i.imgur.com/ywHImJB.png)

Now, all we need to do is change where the hover text is rendering. We can use the OffsetVector again to move the text to above the player. Although, I offset the hover text a little bit higher than the player sprite just so that the text is actually above the player.

``` CSharp
using Annex.Data;
using Annex.Data.Shared;
using Annex.Graphics;
using Annex.Graphics.Contexts;

namespace SampleProject.Models
{
    public class Player : IDrawableObject
    {
        public readonly Vector Position;

        private readonly TextureContext _sprite;
        private readonly TextContext _hoverText;

        public readonly String Name;

        public Player() {
            this.Position = new Vector(0, 0);
            this.Name = "Player Name";
            
            this._sprite = new TextureContext("player.png") {
                SourceTextureRect = new IntRect(0, 0, 96, 96),
                RenderPosition = new OffsetVector(this.Position, new Vector(-48, -90))
            };
            this._hoverText = new TextContext(this.Name, "Augusta.ttf") {
                RenderPosition = new OffsetVector(this.Position, new Vector(-48, -100)),
                FontColor = RGBA.White,
                BorderColor = RGBA.Black,
                BorderThickness = 3,
                FontSize = 16
            };
        }

        public void Draw(IDrawableContext context) {
            context.Draw(this._sprite);
            context.Draw(this._hoverText);
        }
    }
}
```

![](https://i.imgur.com/NXOJIey.png)

# Aligning Text

You may notice that the text above the player is not perfectly centered above the player. We can fix this by using the Alignment property for the TextContext.

``` CSharp
using Annex.Data;
using Annex.Data.Shared;
using Annex.Graphics;
using Annex.Graphics.Contexts;

namespace SampleProject.Models
{
    public class Player : IDrawableObject
    {
        public readonly Vector Position;

        private readonly TextureContext _sprite;
        private readonly TextContext _hoverText;

        public readonly String Name;

        public Player() {
            this.Position = new Vector(0, 0);
            this.Name = "Laurie";
            
            this._sprite = new TextureContext("player.png") {
                SourceTextureRect = new IntRect(0, 0, 96, 96),
                RenderPosition = new OffsetVector(this.Position, new Vector(-48, -90))
            };
            this._hoverText = new TextContext(this.Name, "Augusta.ttf") {
                RenderPosition = new OffsetVector(this.Position, new Vector(-48, -100)),
                Alignment = new TextAlignment() {
                    HorizontalAlignment = HorizontalAlignment.Center,
                    Size = new Vector(96, 0)
                },
                FontColor = RGBA.White,
                BorderColor = RGBA.Black,
                BorderThickness = 3,
                FontSize = 16
            };
        }

        public void Draw(IDrawableContext context) {
            context.Draw(this._sprite);
            context.Draw(this._hoverText);
        }
    }
}
```

Using the Alignment property, you can specify horizontal and vertical alignment. Alignment depends on two properties: RenderPosition and Size.

RenderPosition is the top-left point. Size specifies xy distance away from the RenderPosition. 
![]( https://i.imgur.com/9o03SPB.png)

We could specify VerticalAlignment if we wanted to, but since we don't really care, you can put anything for Size.Y. 0 works fine.

Build, and run the game, and verify that the text gets centered.