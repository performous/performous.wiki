In FOF format songs you may find many tracks like: `drums.ogg`, `rhythm.ogg`, `guitar.ogg` and `song.ogg`

In this case, song.ogg will keep all sounds different than drums, bass and guitar. That means that in many cases, song.ogg will just keep voice and maybe some other secondary sounds (you can check it hearing to that track). If you rename this file `song.ogg` to `vocals.ogg` then you can mute or activate this track while playing using `CTRL+v`. Within the Audio settings you can now define the default behavior of muting or unmuting the vocal track.

This also works for UltraStar songs. You'll need to have an instrumental track on the `#MP3` header while also having `#VOCALS` set to only the vocals.

There's a script you can find in [performous/tools repo](https://github.com/performous/performous-tools/blob/master/scripts) which you can use to do this in all songs that have many tracks. Then you can mute the track while singing and, if you see too much is being muted (for example if the track keeps an important track as a soloist flute xD), you can activate it again and continue playing.

Try combining this with [Microphone Pass-through](https://github.com/performous/performous/wiki/Microphone-pass-through)!!