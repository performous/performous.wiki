_Currently web-server support is still experimental and only available through the webserver-branch, this page will be updated frequently_

at current state, the web-server listens to all incoming messages, this will become a configuration option later in development.

### Reading the database
You can get a JSON-list of all the songs in your database by loading [your-IP-address:8000/api/getDataBase.json] from any device (or use localhost if you're using the same machine to run performous)
A JSON-list of the current playlist can be obtained from [your-IP-address:8000/api/getCurrentPlaylist.json].

### Adding songs to the Playlist
You can add songs to the playlist by sending a post-request to [your-IP-address:8000/api/add] with a single JSON-object put in the request-body from the database-list above. It will return <success> if it has been added properly and it will return <failure> when the song doesn't exist, you can test this with curl:
`curl -X POST -H "Content-Type: application/json" -d '{ "Title": "ki-zu-na - haruka naru mono he",
 "Artist": "Wagaya No Oinari Sama", "Edition": "", "Language": "Japanese", "Creator": "Composer" }'
 http://localhost:8000/api/add`

### Removing songs from the playlist
You can remove songs from the playlist by sending the number of the song to /api/remove
pressing a song in the playlist-tab on the mobile website will display a confirm box, pressing OK will remove it from the list, pressing cancel, will do nothing.


### Controlling performous remotely _[not implemented yet!]_
Eventually you will be able to use your phone/tablet as a remote -control to navigate through performous' menu's and control the sound's volume.
This will be done by sending POST-requests to [your-IP-address:8000/api/control] with messages like NAV_ENTER, NAVMENU_B_NEXT, NAVMENU_B_PREV etc. in it's request-body.

### Known issues
program sometimes segfaults due to improper thread locking.