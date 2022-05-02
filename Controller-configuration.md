Performous supports and autodetects guitars and drumkits from Guitar Hero and Rock Band and also some generic dance pads. For help on configuring microphones, see [[Audio Configuration]].

## General notes
* Guitar Hero World Tour guitar/drums cannot be differentiated automatically, so if Performous detects them wrong, use [[Controller Configuration#wiki-Forcing_instrument_type|instrument type forcing.]]
* Linux kernel driver doesn't allow detecting the tilt sensor from Guitar Hero guitars.
* Ensure that CONFIG_INPUT_JOYSTICK=y if you've compiled your kernel from source.

## Remote controls
[Main article](https://github.com/performous/performous/wiki/remote-controls)

## Changing mappings
From 0.6.0 version onwards, it is possible to change the button mappings of the various joystick-based controllers. Note that as of 0.6.1, this still applies only for buttons, not axes or hats. Performous still uses auto-detection and the goal is to have as good out-of-the-box experience as is possible, but sometimes that fails so this option is provided. The procedure is as follows:
1. Find out your instruments name.
    - Start Performous from command line and look for a line starting with "SDL joystick:".
2. Locate the controllers.xml file.
    - On Windows: <code>C:\Program Files (x86)\Performous\config</code>
    - On Linux: <code>/usr/share/games/performous/config</code> (or something similar depending on the distro)
3. Copy the file to your User's config directory for editing.
    - On Windows: <code>C:\Users\USERNAME\AppData\Roaming\performous</code>
    - On Linux: <code>~/.config/performous</code>
4. Edit the file to suit your needs.
    - It's fairly understandable XML.
    - If Performous reported a detection in step 1, edit that instrument's configuration.
    - If Performous didn't auto-detect the instrument in step 1, add a new controller entry with a regexp matching your instruments name.
    - Note that you don't need to have all the entries in there, you can just delete the ones that don't need modifications and the defaults from the master `controllers.xml` are used.


## Forcing instrument type
As described in the previous section, it is possible to add new auto-detections or modify the existing ones. Alternatively, you can force Performous to detect a joystick as a certain type. You may need to do this with e.g. Guitar Hero World Tour instruments or if you want to try if your officially non-supported dancepad works.

### Editing config.xml
If you haven't done so already, go to the Configuration screen in the main menu and press Ctrl+S to create your local config file. In Linux, it will be located at `~/.config/performous/config.xml` Edit the file with a text editor and add the following entry inside the `<performous>` and `</performous>` tags.
```
 <entry name="game/instruments" type="string_list">
   <stringvalue>SDL_ID:INSTRUMENT_TYPE</stringvalue>
 </entry>
```

Where `SDL_ID` is an integer id number for the instrument (Performous reports it in console output and it is typically 0, if you have just one instrument connected).

`INSTRUMENT_TYPE` is the desired type, one of the following. These strings can also be looked up from `controllers.xml` file:

- GUITAR_GUITARHERO 
- GUITAR_GUITARHERO5
- GUITAR_GUITARHERO_XPLORER
- GUITAR_HAMA_PS2
- GUITAR_ROCKBAND_PS3
- GUITAR_ROCKBAND_XBOX360
- GUITAR_ROCKBAND_XBOXADAPTER
- DRUMS_GUITARHERO
- DRUMS_GUITARHERO5
- DRUMS_ROCKBAND_PS3
- DRUMS_ROCKBAND_XBOX360
- DRUMS_ROCKBAND_WII
- DRUMS_MIDI
- DANCEPAD_GENERIC
- DANCEPAD_EMS2
- DANCEPAD_TIGERGAME
- DANCEPAD_2TECH
- DANCEPAD_THRUST

### Notes
* Starting with version 0.6.0, user can dynamically add new types and mappings (take a look at controllers.xml file for more information).

## New mappings
We are happy to add new mappings and auto-detections to controllers. Follow these steps to get your instrument added:
1. Check if one of the existing mappings work, e.g. for a dance pad, try forcing each of the available DANCEPAD_* values in turn.
2. If that didn't work, launch Performous with parameter <code>--jstest</code> and identify the button/axis IDs (printed on the console, the black window is there to be able to capture the events) of your controller. That means writing down what button you just pressed together with the corresponding line printed to the console (containing the IDs).
3. The name of the controller is also required (as reported to Performous), so check the terminal output (near beginning) and look for a line starting with "SDL joystick:".
4. See if you can make your instrument work by adding an entry (or modifying an existing one) to the <code>controllers.xml</code> as described above in the [[Controller Configuration#wiki-Changing_mappings|Changing mappings]] section.
5. The final step is to come to [irc://irc.freenode.net/performous IRC] with all that information and if there is no problems, we add it to the next release.
6. If axis configuration is needed and you feel adventurous, you can also try mapping them yourself - the code is in joystick.cc.

## Xbox / Xbox360 Controllers
Your Linux kernel might not have a proper driver for XBox360 (or XBox) instruments, so in order for them to work, you must install a [https://help.ubuntu.com/community/Xbox360Controller kernel module] or a [http://pingus.seul.org/~grumbel/xboxdrv/ userspace driver]. At least for the latter, you must also use instrument type forcing (the driver reports wrong names) and supply a custom button mapping. E.g. for Rock Band drums, start the userspace driver with

`./xboxdrv --buttonmap green=dd,red=dl,yellow=dr,blue=du,orange=back,start=yellow,back=red,dd=green,du=blue,dl=red,dd=green`

''Note:'' After Xbox360 mapping improvements in 0.5.1, the custom mapping might not be needed (the given one applies for PS3-type). Testing needed.

For additional information about mapping the buttons with userspace driver, see http://github.com/Grumbel/xboxdrv/blob/master/README

### An example spell with userspace driver

The following seems to work in Ubuntu 9.10, with performous 0.5.1,  xboxdrv-linux-0.5.0 and [http://www.amazon.co.uk/Rock-Band-Box-Xbox-360/dp/B0017J6RY6 Rock Band: Band in a Box]. (A drum set and a guitar). The usb ID:s are the following:
```
 user@host:~$ sudo lsusb | grep Harmo
 Bus 002 Device 009: ID 1bad:0003 Harmonix Music Harmonix Drum Kit for Xbox 360
 Bus 002 Device 007: ID 1bad:0002 Harmonix Music Harmonix Guitar for Xbox 360
 user@host:~$ 
```

After compiling the xbox driver a separate userspace instance of the driver is started for each instrument:
```
 user@host:~/xboxUserSpace/xboxdrv-linux-0.5.0$ sudo modprobe uinput
 user@host:~/xboxUserSpace/xboxdrv-linux-0.5.0$ sudo ./xboxdrv --buttonmap green=du,red=dd,yellow=dr,blue=dl,orange=back,start=yellow,back=red,dd=green,du=blue,dl=red,dd=green --name "Harmonix Drum Kit for Xbox360" -D
 user@host:~/xboxUserSpace/xboxdrv-linux-0.5.0$ sudo ./xboxdrv --device-by-id 1bad:0002  --type xbox360 --name "Harmonix Guitar for Xbox" -D
```

Please note, that you have to specify the `--device-by-id` for the guitar to make the `--type xbox360` to take effect.

After these commands performous should be automatically detecting your instruments. If not, you could try adding the following to `~/.config/perfomous/config.xml`.
```
  <entry name="game/instruments" type="string_list">
    <stringvalue>0:DRUMS_ROCKBAND_XB360</stringvalue>
  </entry>
  <entry name="game/instruments" type="string_list">
    <stringvalue>1:GUITAR_ROCKBAND_XB360</stringvalue>
  </entry>
```

## Wii Dance Pad with the 3 in 1 Magic Joy Box adapter
It will be recognized as `DANCEPAD_TIGERGAME` 

To use it you need to hold the + button of the dance pad 3 seconds to switch to the digital mode

## PS2 Dance Pad with the EMS usb2 adapter
It will be recognized as `DANCEPAD_EMS2`

To use it you need to hold the up, select and start buttons of the dance pad 3 seconds to switch to the digital mode

## Tested controllers

### Instruments

#### Note: Most of these are not tested on Mac.
<table>
<thead>
<tr class="header">
<th><p>Console</p></th>
<th><p>Game</p></th>
<th><p>Instrument</p></th>
<th><p>USB id</p></th>
<th><p>Status (with version)</p></th>
<th><p>Tester</p></th>
<th><p>Notes</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>PS3</p></td>
<td><p>Guitar Hero III - Legends of Rock</p></td>
<td><p>Official Guitar</p></td>
<td><p>12ba:0100</p></td>
<td><p>(0.5.1)</p></td>
<td><p><a href="User:Yoda" title="wikilink">Yoda</a></p></td>
<td><p>[1]</p></td>
</tr>
<tr class="even">
<td><p>PS3</p></td>
<td><p>Guitar Hero - Metallica</p></td>
<td><p>Official Guitar</p></td>
<td><p>12ba:0100</p></td>
<td><p>(0.5.1)</p></td>
<td><p><a href="User:Lordheavy" title="wikilink">Lordheavy</a></p></td>
<td><p>[2]</p></td>
</tr>
<tr class="odd">
<td><p>PS3</p></td>
<td><p>Guitar Hero World Tour</p></td>
<td><p>Official Guitar</p></td>
<td><p>12ba:0100</p></td>
<td><p>(0.5.1)</p></td>
<td><p><a href="User:Yoda" title="wikilink">Yoda</a></p></td>
<td><p>[3][4]</p></td>
</tr>
<tr class="even">
<td><p>PS3</p></td>
<td><p>Guitar Hero 5 Band Hero</p></td>
<td><p>Official Guitar</p></td>
<td><p>12ba:0100</p></td>
<td><p>(&gt;0.5.1)</p></td>
<td><p><a href="User:Darkmagister" title="wikilink">Darkmagister</a></p></td>
<td><p>[5]</p></td>
</tr>
<tr class="odd">
<td><p>PS3</p></td>
<td><p>Guitar Hero World Tour</p></td>
<td><p>Official Drumkit</p></td>
<td><p>12ba:0120</p></td>
<td><p>(0.5.1)</p></td>
<td><p><a href="User:Yoda" title="wikilink">Yoda</a></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>PS3</p></td>
<td><p>Guitar Hero 5 Band Hero</p></td>
<td><p>Official Drumkit</p></td>
<td><p>12ba:0120</p></td>
<td><p>(&gt;0.5.1)</p></td>
<td><p><a href="User:Darkmagister" title="wikilink">Darkmagister</a></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>PS3</p></td>
<td><p>The Beatles RockBand</p></td>
<td><p>Official Guitar (Bass design)</p></td>
<td><p>12ba:0200</p></td>
<td><p>(0.5.1)</p></td>
<td><p><a href="User:Yoda" title="wikilink">Yoda</a></p></td>
<td><p>[6]</p></td>
</tr>
<tr class="even">
<td><p>PS3</p></td>
<td><p>The Beatles RockBand</p></td>
<td><p>Official Drumkit</p></td>
<td><p>12ba:0210</p></td>
<td><p>(0.5.1)</p></td>
<td><p><a href="User:Yoda" title="wikilink">Yoda</a></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>PS3</p></td>
<td><p>Rock Band</p></td>
<td><p>Official Guitar</p></td>
<td><p>12ba:0200</p></td>
<td><p>(&gt;=0.4.0)</p></td>
<td><p><a href="User:Aave" title="wikilink">Aave</a></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>PS3</p></td>
<td><p>Rock Band</p></td>
<td><p>Official Drumkit</p></td>
<td><p>12ba:0210</p></td>
<td><p>(&gt;=0.4.0)</p></td>
<td><p><a href="User:Aave" title="wikilink">Aave</a></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>PS2</p></td>
<td><p>Rock Band Hardware Bundle</p></td>
<td><p>Hardware Bundle</p></td>
<td><p>????:????</p></td>
<td><p>(0.5.0)</p></td>
<td><p>h3ndrik</p></td>
<td><p>[7]</p></td>
</tr>
<tr class="even">
<td><p>Xbox360</p></td>
<td><p>Rock Band</p></td>
<td><p>Official Guitar</p></td>
<td><p>1bad:0002</p></td>
<td><p>mostly (&gt;=0.5.1)</p></td>
<td><p><a href="User:Aave" title="wikilink">Aave</a></p></td>
<td><p>[8]</p></td>
</tr>
<tr class="odd">
<td><p>Xbox360</p></td>
<td><p>Rock Band</p></td>
<td><p>Official Drumkit</p></td>
<td><p>1bad:0003</p></td>
<td><p>(&gt;=0.5.1)</p></td>
<td><p><a href="User:Aave" title="wikilink">Aave</a></p></td>
<td><p>[9]</p></td>
</tr>
<tr class="even">
<td><p>Xbox360</p></td>
<td><p>Guitar Hero II</p></td>
<td><p>X-plorer guitar</p></td>
<td><p>1430:4748</p></td>
<td><p>(&gt;=0.5.0)</p></td>
<td><p>zaddo</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Xbox360</p></td>
<td><p>Rock Band</p></td>
<td><p>Mad Catz Portable Drum Kit</p></td>
<td><p>????:????</p></td>
<td><p>(&gt;=0.5.1)</p></td>
<td><p>fatdogem</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Wii</p></td>
<td><p>GHWT</p></td>
<td><p>Official Guitar</p></td>
<td><p>-</p></td>
<td><p>(&gt;=0.5.1)</p></td>
<td><p><a href="User:Esver" title="wikilink">Esver</a></p></td>
<td><p>[10][11]</p></td>
</tr>
<tr class="odd">
<td><p>Wii</p></td>
<td><p>RockBand</p></td>
<td><p>Official Guitar</p></td>
<td><p>????:????</p></td>
<td><p>(&gt;=0.5.1)</p></td>
<td><p>fbert68</p></td>
<td><p>[12]</p></td>
</tr>
<tr class="even">
<td><p>Wii</p></td>
<td><p>RockBand</p></td>
<td><p>Official Drumkit</p></td>
<td><p>????:????</p></td>
<td><p>(&gt;=0.5.1)</p></td>
<td><p>fbert68</p></td>
<td><p>[13]</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

### Dance pads

<table>
<thead>
<tr class="header">
<th><p>Console</p></th>
<th><p>Game</p></th>
<th><p>Name</p></th>
<th><p>USB id</p></th>
<th><p>Status (with version)</p></th>
<th><p>Tester</p></th>
<th><p>Notes</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>PC / PS2</p></td>
<td><p>-</p></td>
<td><p>Play.com PS2 Controller Converter</p></td>
<td><p>0b43:0003</p></td>
<td><p>(&gt;=0.5.2)</p></td>
<td><p><a href="User:Lordheavy" title="wikilink">Lordheavy</a></p></td>
<td><p>[14]</p></td>
</tr>
<tr class="even">
<td><p>PC / PS2</p></td>
<td><p>-</p></td>
<td><p>RedOctane USB Pad</p></td>
<td><p>?</p></td>
<td><p>(&gt;=0.4.0)</p></td>
<td><p><a href="User:Aave" title="wikilink">Aave</a></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Wii</p></td>
<td><p>-</p></td>
<td><p>TigerGame USB adapter</p></td>
<td><p>0926:2526</p></td>
<td><p>(&gt;=0.5.1)</p></td>
<td><p><a href="User:Esver" title="wikilink">Esver</a></p></td>
<td><p>[15]</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

### Microphones

Any Alsa capable devices should work under Linux (this includes PS2 Singstar mics, wireless PS2/PS3 mics, GHWT/GH5/BH mic, Rock Band mics, Wii mic)