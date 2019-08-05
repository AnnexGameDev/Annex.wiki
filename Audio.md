Audio is an important component of any game. You can interact with Annex's audio module by using the Audio Manager singleton. 

``` CSharp
var audio = AudioManager.Singleton;
```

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