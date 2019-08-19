# Creating a new game project
To demonstrate the process behind starting a game, I've decided to write a small tutorial series on creating a very simple game. The goal is to get a character walking around on screen.

We'll start off by creating a .Net Core console application. We'll add a reference to the Annex.dll assembly. You see how to do this on [Setting Up](https://github.com/MatthewChrobak/Annex/wiki/Setting-Up). 

The auto-generated class that came with the project should look something like this.

```CSharp
using System;

namespace SampleProject
{
    class Program
    {
        static void Main(string[] args) {
            Console.WriteLine("Hello World!");
        }
    }
}
```

We'll remove the print statement and create a new AnnexGame object. This game object is responsible for instanciating necessary sub-systems, and for managing the life-cycle of your game.

```CSharp
using Annex;

namespace SampleProject
{
    class Program
    {
        static void Main(string[] args) {
            var game = new AnnexGame();
        }
    }
}
```

At this point, the game exists but has not yet started. To do that, we'll need to call the game object's Start function. But in order to do that, we'll need to establish a starting scene. We'll make a new folder to store our scenes called Scenes, and we'll make another folder inside that one called Level1.

# Level 1
Inside your Level1 folder, create a new class and call it Level1. This class should inherit from the Scene class found in Annex.Scenes.Components. 

``` CSharp
using Annex.Scenes.Components;

namespace SampleProject.Scenes.Level1
{
    public class Level1 : Scene
    {
    }
}
```

To make it so that this scene is loaded on startup, go to your main and just before you call game.Start(), add these lines.

``` CSharp
var scenes = SceneManager.Singleton;
scenes.LoadScene<Level1>();
```

Your Program.cs should now be looking something like this.

``` CSharp
using Annex;
using Annex.Scenes;
using SampleProject.Scenes.Level1;

namespace SampleProject
{
    class Program
    {
        static void Main(string[] args) {
            var game = new AnnexGame();

            game.Start<Level1>();
        }
    }
}
```

You can build the game project by hitting ctrl + shift + b. Your project should at this point build without any issues. You can hit F5 to run it. But as of right now, you shouldn't see more than a console window and a black screen. 

Now that we have a scene to play around with, let's make our game actually close when we hit the window's X button. Head over to your Level1 scene class and override the HandleCloseButtonPressed function. There are a lot of other methods that we can override to get different types of input, which you can see in the [scenes](https://github.com/MatthewChrobak/Annex/wiki/Scenes) summary, but for now we'll just need HandleCloseButtonPressed method.

To close the game, all we need to do is load the GameClosing scene. 

``` CSharp
using Annex.Scenes;
using Annex.Scenes.Components;
using Annex.Scenes.Scenes;

namespace SampleProject.Scenes.Level1
{
    public class Level1 : Scene
    {
        public override void HandleCloseButtonPressed() {
            SceneManager.Singleton.LoadScene<GameClosing>();
        }
    }
}
```

Now you can build and run the game, and verify the change.