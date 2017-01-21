# GET `/`
Retrieves homepage of the webserver. This is hardcoded `index.html`.

# GET `/api/getDataBase.json`
Retrieves the whole loaded database.
## JSON Response
```
[
   {
      "Artist" : "Thee Michelle Gun Elephant",
      "Creator" : "Composer",
      "Edition" : "",
      "Language" : "Japanese",
      "Title" : "Revolver Junkies"
   },
   {
      "Artist" : "Savage Genius",
      "Creator" : "Composer",
      "Edition" : "",
      "Language" : "Japanese",
      "Title" : "Forever... - Karaoke Ver."
   }
]
```
# GET `/api/getCurrentPlaylist.json`
Gets the current playlist as JSON in order.
## JSON Response
```
[
   {
      "Artist" : "The Black Mages",
      "Creator" : "Composer",
      "Duration" : 932,
      "Edition" : "",
      "Language" : "Japanese",
      "Title" : "Darkness And Starlight"
   },
   {
      "Artist" : "Savage Genius",
      "Creator" : "Composer",
      "Duration" : 220,
      "Edition" : "Elemental Gerad",
      "Language" : "Japanese",
      "Title" : "Ameagari"
   }
]
```
# GET `/api/getplaylistTimeout`
Gets configurable playlist timeout. The time to wait between songs.
## Response
```
15
```
# POST `/api/add`
Adds a song to back the current playlist.
## Request post-data
```
{
  "Artist" : "Savage Genius",
  "Creator" : "Composer",
  "Duration" : 220,
  "Edition" : "Elemental Gerad",
  "Language" : "Japanese",
  "Title" : "Ameagari"
}
```
## Response message
### Success
```
success
```
### Failure
```
failure
```
# POST `/api/remove`
Remove a song from the current playlist. Where post-data is the song to remove.
## Request post-data
```
0
```
## Response message
### Success
```
success
```
### Failure
```
failure
```
# POST `/api/moveup`
Moves a song up in the current playlist. Where post-data is the current place of the song in the playlist starting at 0.
# Request post-data
```
1
```
### Success
```
ok
```
### Failure
```
failure
```
# POST `/api/movedown`
Moves a song down in the current playlist. Where post-data is the current place of the song in the playlist starting at 0.
# Request post-data
```
0
```
### Success
```
ok
```
### Failure
```
failure
```
# POST `/api/setposition`
Sets a song to a specific position in the current playlist.
# Request JSON post-data
Move song from 5 to place 0.
```
{ 
    "songId": 5,
    "position": 0 
}
```
## Response messages
### Failures
If no valid JSON post-data was used.
```
No valid JSON
```
If playlist is empty and trying to move a song.
```
Playlist is empty, can't move the song you've provided: 5
```
If trying to move a song not in the playlist.
```
Not gonna move the unknown song you've provided: 5
```
If trying to move a known song to an unknown positition (longer than the list).
```
Not gonna move the song to 500 since the list ain't that long.
```
If all other checks have failed, something went terribly wrong.
```
failure
```
### Success
```
Succesfuly moved the song from 5 to 0
```

# POST `/api/autocomplete`
Generates a list of 10 suggested songs. Starts after typing 3 characters.
## Request post-data
```
ame
```
## JSON Response
List of all songs that matched
```
[
   {
      "Artist" : "Savage Genius",
      "Creator" : "Composer",
      "Edition" : "Elemental Gerad",
      "Language" : "Japanese",
      "Title" : "Ameagari"
   }
]
```
# POST `/api/search`
Generates a list of 10 suggested songs. Starts after typing 3 characters.
## Request post-data
```
savage
```
## JSON Response
List of all songs that matched
```
[
   {
      "Artist" : "Savage Genius",
      "Creator" : "Composer",
      "Edition" : "",
      "Language" : "Japanese",
      "Title" : "Forever..."
   },
   {
      "Artist" : "Savage Genius",
      "Creator" : "Composer",
      "Edition" : "",
      "Language" : "Japanese",
      "Title" : "Forever... - Karaoke Ver."
   },
   {
      "Artist" : "Savage Genius",
      "Creator" : "Composer",
      "Edition" : "Elemental Gerad",
      "Language" : "Japanese",
      "Title" : "Ameagari"
   }
]
```