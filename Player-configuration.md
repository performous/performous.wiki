Some info about how i can personalizing the players

## Add Custom Avatar
Here some info about how change the default avatar.

Put an image (`*.png` maybe also in `svg`,`jpg`) on the data path (ex. `~/.local/share/games/performous/pictures/` or `%APPDATA%/performous/pictures` for windows. If not exist you have to create it)
after that, go to `~/.config/performous/` open `database.xml`, you have to found something similar on the top:
```xml
   <player name="USERNAME" id="1"/>
```
ok you have to change it to
```xml
    <player name="USERNAME" id="1">
      <picture>NAME_OF_IMAGE.png</picture>
    </player>
```
save it, and now you have your custom avatar.