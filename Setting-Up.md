# Referencing Annex as a DLL
Annex exists as a .dll file which your game project should reference.
(Project -> Add reference -> browse)
All Annex related classes and code is located in the **Annex** namespace.

# Referencing Annex as a project
If you're interested in more fine-grain control over Annex, you have the option of cloning the repo and adding the Annex .proj to your game's solution.

# Project structure
Create a new .Net Core project and inherit from the AnnexGame class.
In your main, instantiate it and call the Start() function to let Annex take over.

``` CSharp
using Annex;

public class Game : AnnexGame
{
    private static void Main(string[] args) {
        new Game().Start();
    }

    ...
```

If you want to add any additional setup for your game, like instantiating a few singletons or loading a few files, you can implement the Game constructor and add that logic there.

``` CSharp
using Annex;

public class Game : AnnexGame
{
    private static void Main(string[] args) {
        new Game().Start();
    }

    public Game() {
        // Additional setup stuff here.
    }

    ...
```