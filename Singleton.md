# Singleton
The Annex framework operates largely on the singleton pattern. A lot of the background systems needed for your game to run exist as singleton instances which you can retrieve at any point in your code. Classes that are singleton instances should define a static accessor to the instance.

``` CSharp
// Retrieve a singleton
var events = GameEvents.Singleton;
```

The singletons already set up by Annex are
* Log
* GameEvents
* UI
* GameWindow
* AudioManager

If you are defining your own singletons, it's recommended to follow the convention that Annex uses which guarantees that a singleton will exist whenever you need it.

``` CSharp
using Annex;

public class Foo : Singleton
{
    // Define a static constructor which creates the singleton.
    static Foo() {
        Create<Foo>();
    }
    public static Foo Singleton => Get<Foo>();
}
```

Please note that singleton classes must have a default constructor.