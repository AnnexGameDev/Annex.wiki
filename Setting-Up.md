# Referencing Annex as a DLL
Annex exists as a .dll file which your game project should reference.
(Project -> Add reference -> browse)
All Annex related classes and code is located in the **Annex** namespace.
You can find the latest version of Annex on the [releases](https://github.com/MatthewChrobak/Annex/releases) page.

# Referencing Annex as a project
If you're interested in more fine-grain control over Annex, you have the option of cloning the repo and adding the Annex .proj to your game's solution.

# Project structure
Create a new .Net Core project and reference Annex using one of the two above methods.
In your main, instantiate a new AnnexGame object and call the Start() function to let Annex take over.

``` CSharp
using Annex;

public class Game
{
    private static void Main() {
        new AnnexGame().Start();
    }
}
```

If you want to add any additional setup for your game, like instantiating a few singletons or loading a few files, you can add that logic between the instantiation and the Start() function call.

``` CSharp
using Annex;

public class Game
{
    private static void Main() {
        var game = new AnnexGame();

        // Additional setup here.

        game.Start();
    }
}
```