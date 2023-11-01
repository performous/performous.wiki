
![performous-web-ui2](https://github.com/performous/performous/assets/63517874/a5a1df5b-d3a2-4bef-b338-72ce6b2768ec)

### Compiling the webserver branch
For the webserver branch you need `cpp-netlib`, installing `cpp-netlib` is as easy as copying the "boost" folder from the `cpp-netlib` archive to `/usr/include` (when using MXE place it in `/where/mxe/is/installed/usr/i686-W64-mingw32.shared/include`).
Note that `cpp-netlib 0.10` needs `boost 1.54` to work and `cpp-netlib 0.11` needs `boost 1.57` and `libssl-dev` to work!

### Enabling the webserver
You can enable the webserver in options -> game -> Webserver access. By default it's disabled, you can choose to either:
* enable it for localhost only, this way you can open up a browser on a second screen for adding songs.
* enable it for all connections, this will allow you to access it from any device in your current network by accessing the IP-address of the pc that is running performous.

Note: the default web interface uses Jquery mobile and is therefore not compatible with android 2.3's default browser, however you can install an updated version of firefox or google chrome which does work.
for full compatibility list see: http://jquerymobile.com/gbs/.

### API
An API spec of the webserver can be found here: [Webserver API](https://github.com/performous/performous/wiki/Webserver-API)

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


### Customizable options
The web interface is a single index.html file inside the themes folder, if you create a different theme you can change the web interface too.
in the options you can also specify the port on which the server should listen.

### Search 2.0
for improved speed we'll migrate to "server-sided-search" instead of "client-side-search" (which turned out to be slow with large song databases).
this works by sending a string to /api/search
you can test this with:
`curl -X POST -H "Content-Type: application/json" -d 'search-string' http://localhost:8000/api/search`