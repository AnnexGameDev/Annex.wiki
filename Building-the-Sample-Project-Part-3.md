# Creating the Player

Create a new class inside of the Models folder called Player. The class should be an IDrawableObject, just like the grassy plain class.

``` CSharp
using Annex.Graphics;

namespace SampleProject.Models
{
    public class Player : IDrawableObject
    {
        public void Draw(IDrawableContext context) {

        }
    }
}
```

Just like the grassy plain, we'll make a texture context object, and pass it to the drawable context once it's time to draw. The texture that we'll use for the player is [this](https://github.com/MatthewChrobak/Annex/blob/master/Source/resources/textures/player.png) sprite. Download and add it to the Resources/Textures/ folder. 

```CSharp
using Annex.Graphics;
using Annex.Graphics.Contexts;

namespace SampleProject.Models
{
    public class Player : IDrawableObject
    {
        private readonly TextureContext _sprite;

        public Player() {
            this._sprite = new TextureContext("player.png");
        }

        public void Draw(IDrawableContext context) {
            context.Draw(this._sprite);
        }
    }
}
```

We'll also need to create a player object as a part of the Level1 scene, and add a draw statement in the scene's draw function.


``` CSharp
using Annex.Graphics;
using Annex.Scenes;
using Annex.Scenes.Components;
using SampleProject.Models;

namespace SampleProject.Scenes.Level1
{
    public class Level1 : Scene
    {
        private readonly GrassyPlain _grassyPlain;
        private readonly Player _player;

        public Level1() {
            this._grassyPlain = new GrassyPlain();
            this._player = new Player();
        }

        public override void HandleCloseButtonPressed() {
            SceneManager.Singleton.LoadScene<GameClosing>();
        }

        public override void DrawScene(IDrawableContext surfaceContext) {
            this._grassyPlain.Draw(surfaceContext);
            // It's important that the player gets drawn /after/ the plain does.
            // Otherwise, the plain would be drawn over the player.
            this._player.Draw(surfaceContext);
        }
    }
}
```

If you build and run the game, you should see the entire spritesheet being drawn to the screen. We want only a single frame of the texture to be drawn. We'll need to specify a sub-section of the original texture. If we want the top left frame, the sub-section should be starting 0 pixels from the top, 0 pixels from the left, spanning 96 pixels wide and 96 pixels high.

``` CSharp
using Annex.Data.Shared;
using Annex.Graphics;
using Annex.Graphics.Contexts;

namespace SampleProject.Models
{
    public class Player : IDrawableObject
    {
        private readonly TextureContext _sprite;

        public Player() {
            this._sprite = new TextureContext("player.png") {
                SourceTextureRect = new IntRect(0, 0, 96, 96)
            };
        }

        public void Draw(IDrawableContext context) {
            context.Draw(this._sprite);
        }
    }
}
```

# Drawing the player name

We'll also want to render the player's name above their head. We'll create a TextContext object in the player class, and we'll use it in a simlar way like we use the TextureContext.

We'll need a .ttf font file. Download [Augusta](https://github.com/MatthewChrobak/Annex/blob/master/Source/resources/fonts/Augusta.ttf) and place it in Resources/Fonts/.

``` CSharp
using Annex.Data.Shared;
using Annex.Graphics;
using Annex.Graphics.Contexts;

namespace SampleProject.Models
{
    public class Player : IDrawableObject
    {
        private readonly TextureContext _sprite;
        private readonly TextContext _hoverText;

        public Player() {
            this._sprite = new TextureContext("player.png") {
                SourceTextureRect = new IntRect(0, 0, 96, 96)
            };
            this._hoverText = new TextContext("Player name", "Augusta.ttf");
        }

        public void Draw(IDrawableContext context) {
            context.Draw(this._sprite);
            context.Draw(this._hoverText);
        }
    }
}
```

The text doesn't come out too clear, so we'll modify some of its properties.


``` CSharp
using Annex.Data;
using Annex.Data.Shared;
using Annex.Graphics;
using Annex.Graphics.Contexts;

namespace SampleProject.Models
{
    public class Player : IDrawableObject
    {
        private readonly TextureContext _sprite;
        private readonly TextContext _hoverText;

        public Player() {
            this._sprite = new TextureContext("player.png") {
                SourceTextureRect = new IntRect(0, 0, 96, 96)
            };
            this._hoverText = new TextContext("Player name", "Augusta.ttf") {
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

Although, best practice would be to create a shared string property as a part of the player, and bind its value to the TextContext. That way, if the player name ever changes, it'll be reflected when it renders.

```CSharp
using Annex.Data;
using Annex.Data.Shared;
using Annex.Graphics;
using Annex.Graphics.Contexts;

namespace SampleProject.Models
{
    public class Player : IDrawableObject
    {
        private readonly TextureContext _sprite;
        private readonly TextContext _hoverText;

        public readonly String Name;

        public Player() {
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

Build, and run the game, and verify the player and hover text gets drawn.