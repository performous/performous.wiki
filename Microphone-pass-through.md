# Microphone pass-through

Currently Performous doesn't support echoing the singer's voice through the speakers. It is a planned feature, but high latency (delay between singing and actually hearing the sound) is problematic. However, the git repository has a branch <code>pass-through</code> that contains an experimental implementation. If you try that, you should set the ''Suggested latency'' setting as low as possible to reduce of delay in the voice.

Preferrably you should use hardware for this, e.g. see if you can adjust your volume controls to allow this, if the microphones are connected to your sound card. With separate USB microphones you may try to use some external software for forwarding but that hasn't been tested.

## ALSA
Feel free to try:
```
19:53 < Vermind1> fyi, I got it to work with 1 mic. To have a Linux machine
                  echo mic sound and performous receive it, you need an alsa
                  cfg file like this: http://pastebin.com/m50f800bb and then
                  have a sound playing loop like this: arecord -f cd -D usbrec
                  | aplay -D default and then start performous like this:
                  performous --mics alsa:usbrec --pdev alsa:default
19:53 < Vermind1> the problem now is that only the red singstar mic is echoed,
                  even as I try to tell alsa it's stereo...
20:32 < Vermind1> works with both mics using something like: arecord -f dat -D
                  usbrec | aplay -B 8 -D default and  
                  http://pastebin.com/m50f800bb and performous --mics
                  alsa:usbrec --pdev alsa:default
                 
http://pastebin.com/m50f800bb:

$ cat .asoundrc
pcm.usbrec {
  type dsnoop
  ipc_key 1023
  ipc_key_add_uid 1
  slave {
    pcm "hw:1,0"
    channels 2
    period_size 1024
        buffer_size 4096
        rate 48000
        periods 0
        period_time 0
  }
}
```

## JACK Audio Connection Kit
To have lowest latency when using USB microphones, it's probably best to use the JACK Audio Connection Kit. It can be installed from package 'jackd' in Debian or Ubuntu. The simplest configuration is provided here for reference, assuming the use of the original Singstar red/blue USB microphones.<br><br>

### Configuration
It is strongly recommended to deactivate Pulseaudio prior to starting jack daemon. You can do using these commands:
* `systemctl --user mask pulseaudio.socket`
* `pacmd exit`

Make sure you see no `pulseaudio` processes in output of `ps aux` command.

Run `qjackctl` via app menu or terminal emulator. Edit the following settings located on the Settings tab behind the Setup button:
* Input device: select you mic hardware
* Output device: select the output device
* Sample rate: change to 48000, 44100 doesn't seem to be supported by Performous (connection to JACK will fail)
* Channels I/O: set both to 2

### Connection
For microphone pass through, system capture and playback must be connected for both channels (left/right). Create a file called `jackd_connections.xml` in your home dir with the following contents:
```
<!DOCTYPE patchbay>
<patchbay version="0.3.12" name="jackd_connections">
 <output-sockets>
  <socket exclusive="off" client="system" type="jack-audio" name="system">
   <plug>capture_1</plug>
   <plug>capture_2</plug>
  </socket>
 </output-sockets>
 <input-sockets>
  <socket exclusive="off" client="system" type="jack-audio" name="system">
   <plug>playback_1</plug>
   <plug>playback_2</plug>
  </socket>
 </input-sockets>
 <slots/>
 <cables>
  <cable output="system" input="system" type="jack-audio"/>
 </cables>
</patchbay>
</pre>
```
Configure JACK to auto-load these connections by enabling "Activate Patchbay persistence" on the Options tab behind the Setup button, and entering the path to the file `jackd_connections.xml` there.

### Start JACK

JACK must be started using the Start button. Tapping the microphone should now be audible on the speakers. If not, check the volume levels in the mixer and verify that mute is disabled.

### Use JACK in Performous

In Performous:
* choose "Configure"
* choose "Audio Devices"
* change the output device to "system (2 in, 2 out)" (do *NOT* select jack)
* change two mic devices to "system (2 in, 2 out)"

If there is an error in opening the system device:
* verify in JACK that the sample rate was set to 48000
* click the "Messages" button in JACK to check the log for connections and possible errors
* delete or rename the current Performous configuration (`~/.config/performous/config.xml`)
* start Performous from a terminal window to and check the output for possible errors

When finished, you may reenable Pulseaudio using these commands:
* `systemctl --user unmask pulseaudio.socket`
* `systemctl --user start pulseaudio`
