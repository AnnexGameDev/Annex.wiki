# Making the Game World
Before we get to making our character, we'll need a game world first. We'll start small and just make a grassy plain. Download the grassy plain texture [here](https://github.com/MatthewChrobak/Annex/blob/master/Source/resources/textures/plain.png), and add it to your Resources/Textures/ folder. 

Let's create a new folder called Models and create a new class called GrassyPlain. This class should inherit from the IDrawableObject interface. 

``` CSharp
using Annex.Graphics;

namespace SampleProject.Models
{
    public class GrassyPlain : IDrawableObject
    {
        public void Draw(IDrawableContext context) {

        }
    }
}
```

We'll create a texture context object for the texture, and pass it to the context when it's time to draw.

``` CSharp
using Annex.Graphics;
using Annex.Graphics.Contexts;

namespace SampleProject.Models
{
    public class GrassyPlain : IDrawableObject
    {
        private readonly SurfaceContext _plainTexture;

        public GrassyPlain() {
            this._plainTexture = new SurfaceContext("plain.png");
        }

        public void Draw(IDrawableContext context) {
            context.Draw(this._plainTexture);
        }
    }
}
```

Let's now make our Level1 scene have a grassy plain object.

``` CSharp
using Annex.Scenes;
using Annex.Scenes.Components;
using SampleProject.Models;

namespace SampleProject.Scenes.Level1
{
    public class Level1 : Scene
    {
        private readonly GrassyPlain _grassyPlain;

        public Level1() {
            this._grassyPlain = new GrassyPlain();
        }

        public override void HandleCloseButtonPressed() {
            SceneManager.Singleton.LoadScene<GameClosing>();
        }
    }
}
```

In order to get the plain drawn, we need to override the Draw function for the scene.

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

        public Level1() {
            this._grassyPlain = new GrassyPlain();
        }

        public override void HandleCloseButtonPressed() {
            SceneManager.Singleton.LoadScene<GameClosing>();
        }

        public override void DrawScene(IDrawableContext surfaceContext) {
            this._grassyPlain.Draw(surfaceContext);
        }
    }
}
```

Build, and run the game, and verify that the world gets drawn.