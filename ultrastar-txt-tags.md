Ultrastar txt is a karaoke format that starts with the song metadata followed by the notes/lyrics.
the metadata is put on top of the textfile and all values start with # and followed by a value
performous supports the following tags:

-#TITLE: the song's title

-#ARTIST: the song's artist

-#GENRE: the song's genre

-#EDITION: edition of the song, when a song comes from a tv show, you can add that here.

-#CREATOR: the guy who timed/created the song.

-#LANGUAGE: the song's language.

-#COVER: the filename of the cover image, any image is valid as long as it's in the same folder as the txt-file.

-#MP3: the filename of the music, this is a bit misleading since a ogg, m4a, flac or anything audio is ok.

-#VOCALS: if you have a instrumental version put at #MP3 you can add the vocals audio file here.

-#VIDEO: the filename of the video, any video is valid as long as it's in the same folder as the txt-file.

-#BACKGROUND: the filename of the background image, even if the song has a video, old pc's might fallback to this.

-#BPM: the BPM number the song's notes are timed to.

-#RELATIVE: relative timing value

-#GAP: add a number in milliseconds to shift the karaoke-text along the mp3-track.
       In case the text appears too late you can enter a negative value here.

-#VIDEOGAP: enter a number in seconds to delay the video playback for example: a videogap of 5 will cause the 
       video to start after the music has been playing for 5 seconds.

-#PREVIEWSTART: performous will by default play a preview music in the song selector at 50% of the songs duration.

       Change this if you want a different part of the song to be played in the song browser.


there are many more ultrastar tags out there, but these are ignored by performous, some examples are:

-#DUETSINGERP1

-#DUETSINGERP2

-#COMPOSER
