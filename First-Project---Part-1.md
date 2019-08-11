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

At this point, the game exists but has not yet started. To do that, we'll call the game object's Start function.

```CSharp
using Annex;

namespace SampleProject
{
    class Program
    {
        static void Main(string[] args) {
            var game = new AnnexGame();
            // Any additional setup should be done here. 
            game.Start();
        }
    }
}
```

The annex game object will not handle anything that is particular to your game and does not make assumptions on what flow your game should have. Does your game have settings that need to be loaded before your game starts? Does your game start on a loading screen or go straight to the main menu? Should your game verify that its resources have not been tampered with? Annex leaves all these types of questions up to the developer to answer and implement themselves. If there's any logic that has to be handled before your game is opened up to the user, it would be a good idea to do it right before the game.Start() statement.

You can build the game project by hitting ctrl + shift + b. Your project should at this point build without any issues. You can hit F5 to run it. But as of right now, you shouldn't see more than a console window and a black screen.

# External Resources
Most games use external resources. Game music and textures are usually not embedded into your application but are files stored somewhere (usually) in the same folder as the game application. With Annex, we'll have all these resources (audio, textures, fonts) stored in a Resources/ folder in the same place as your solution file (.sln). Whenever you're adding new resources, or modifying old ones, always use the Resources/ folder located in your solution directory.

Your game can be built under different configurations. Generally, there are two: debug, and release. Applications built in the Debug configuration (debug mode) are usually a little bit slower than the release versions. The resulting .exe file isn't optimized for speed, but makes debugging easier. When testing out your game, debug mode is fine to use. Once your game is ready to be shipped out to the public, it would be a good idea to build your game in release mode.

When you build your application, there's a few places it will be built. If our solution is called GameSolution and our project is called GameProject, you can find your builds in these folders.

* GameSolution/GameProject/bin/Debug/
* GameSolution/GameProject/bin/Release/

The architecture target for these builds are labled as Any CPU. If you modify your build configuration to optimize for x64 or x86 architecture, you can find your builds in any of these folders.

* GameSolution/GameProject/bin/x86/Debug/
* GameSolution/GameProject/bin/x86/Release/
* GameSolution/GameProject/bin/x32/Debug/
* GameSolution/GameProject/bin/x32/Release/

When your game is built in debug mode, it's assumed that you're going to be adding and modifying assets quite a bit. So when you run a game in debug mode, all the resources from the solution folder will be copied into the build folder.