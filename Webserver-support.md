# Webserver support

_Currently web-server support is still experimental and only available through the webserver-branch, this page will be updated frequently_

at current state, the web-server listens to all incoming messages, this will become a configuration option later in development.

### Reading the database
You can get a JSON-list of all the songs in your database by loading [your-IP-address:8000/api/getDataBase.json] from any device (or use localhost if you're using the same machine to run performous)
A JSON-list of the current playlist can be obtained from [your-IP-address:8000/api/getCurrentPlaylist.json].

### Adding songs to the database
_Note: The page you get from loading [your-IP-address:8000] doesn't do anything at the moment, this will be implemented once the api is done._

You can add songs to the playlist by sending a post-request to [your-IP-address:8000/api/add] with a single JSON-object put in the request-body from the database-list above. It will return <success> if it has been added properly and it will return <failure> when the song doesn't exist, you can test this with curl:
`curl -X POST -H "Content-Type: application/json" -d '{ "Title": "ki-zu-na - haruka naru mono he",
 "Artist": "Wagaya No Oinari Sama", "Edition": "", "Language": "Japanese", "Creator": "Composer" }'
 http://localhost:8000/api/add`

_Note: At moment of writing the parser works, but it won't add it to the list yet, this will be implemented in a couple of days._

### Controlling performous remotely <not implemented yet!>
Eventually you will be able to use your phone/tablet as a remote -control to navigate through performous' menu's and control the sound's volume.
This will be done by sending POST-requests to [your-IP-address:8000/api/control] with messages like NAV_ENTER, NAVMENU_B_NEXT, NAVMENU_B_PREV etc. in it's request-body.