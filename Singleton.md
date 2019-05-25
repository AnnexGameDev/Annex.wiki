# Singleton
The Annex framework operates largely on the singleton pattern. A lot of the background systems needed for your game to run exist as singleton instances which you can retrieve at any point in your code. Just make sure they are created first!

``` CSharp
// Create a singleton (can only be done once)
var events_1 = Singleton.Create<EventQueue>();

// Retrieve a singleton (must be created first)
var events_2 = Singleton.Get<EventQueue>();
```

The Annex framework is responsible for creating a few of the necessary system singletons for you. These are

* Log
* EventQueue
* UI
* GameWindow

All other singletons must be created by you in your game code.