You can interact with Annex's audio module by using the Audio Manager singleton. 

``` CSharp
var audio = AudioManager.Singleton;
```

_**When working on a debug build**, replace and store audio files in the **Resources/Audio/ folder located in your solution folder** (same place as the .sln file) before running your application. Files located in the Resources/ folder will be copied to the location of the game binary._

_**When working on a release build**, replace and store audio files in the **Resources/Audio/ folder located in your game binary folder.**_

# Music vs Sound

In Annex, there are two types of audio that you can play: music, and sound. 

* **Music**: Larger in size, played for longer periods of time. Audio is buffered.
* **Sound**: Lightweight, short-lived. Audio is loaded fully into memory.

# Playing and Stopping Audio
To differentiate between the two, just call their respective functions for playing and stopping. Keep in mind that currently, only .flac files ares supported.

``` CSharp
// Playing and stopping music.
audio.PlayMusic("music.flac");
audio.StopAllMusic();

// Playing and stopping sound.
audio.PlaySound("sfx.flac");
audio.StopAllSound();
```

You can specify two other optional parameters when playing music or sound.

``` CSharp
// whether or not the audio loops. 
// By default, loop is set to false.
bool loop = true; 

// how loud the audio is ranging from 0 (no volume) to 100 (max volume).
// By default, volume is set to 100.
float volume = 100.0f; 

audio.PlayMusic("music.flac", loop, volume);
```