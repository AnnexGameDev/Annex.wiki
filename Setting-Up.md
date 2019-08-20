# Installing Annex Through NuGet
[How to install packages with NuGet](https://docs.microsoft.com/en-us/nuget/quickstart/install-and-use-a-package-in-visual-studio)

[Annex.Game package link](https://www.nuget.org/packages/Annex.Game/)

# Main
Create a new .Net Core project and reference Annex the above method.
In your main, instantiate a new AnnexGame object and call the Start function to let Annex start running your game. It is important to specify the starting scene when calling the Start function. For more information about scenes, read [here](https://github.com/MatthewChrobak/Annex/wiki/Scenes).

``` CSharp
using Annex;

public class Game
{
    private static void Main() {
        new AnnexGame().Start<StartingScene>();
    }
}
```

# Game Resources
When working on a debug build, replace and store resource files in the Resources/ folder located in your solution folder (same place as the .sln file) before running your application. Files located in the Resources/ folder will be copied to the location of the game binary on startup.

When working on a release build, replace and store audio files in the Resources/ folder located in your game binary folder.

* Audio files (.flac) should be stored in Resources/Audio/
* Texture files (.png) should be stored in Resources/Textures/
* Font files (.ttf) should be stored in Resources/Fonts/