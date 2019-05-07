
For the optimal experience when using performous we recommend using some good audio equipment.
This guide is here to offer some suggestions, it is not meant as a hard requirement.
Performous may have some issues with microphones built into webcams or other equipment, but this equipment is not meant for singing/karaoke in the first place and is therefore not recommended.

### Planning ###
First question you should ask yourself is how you're planning to use performous. You may use performous in
* karaoke mode - no scoring, no pitch detection

  In theory you don't really need microphone if you're just sitting at the computer and want to learn lyrics or singing "into" speakers is not desired. For more true-karaoke-like feeling you should buy an external mixer. In this case USB mixer output is *not* required. Pass-through mode can be used as an alternative for mixer but usually gives sub-optimal results. 

* pitch-detection mode - scoring, voice visualization

  Here a single microphone is an absolute minimum. In addition if you want to mix your voice with the song track (preferably containing suppressed original voice) you'll need a mixer with USB outputs. What you are aiming for is a mixer with direct USB outputs, one direct output port for each microphone input.

### Basic requirements
For the absolute basics you only need a microphone and some way to connect it to a PC.
There are several types of microphones but the most common are the dynamic and condenser microphones.
* Dynamic microphones - recommended.
    - Use a spool connected to a membrane.
    - Only picks up sound directly in front of it, therefore resists noise.
    - Used for singing in a live environment.
* Condenser microphones - not recommended.
    - Uses a plate connected to an amplification circuit.
    - Requires 48V phantom power.
    - Picks up a large area around the mic.
    - Mainly used for phone calls, studio-recording or live youtube broadcasts.

Other types like ribbon microphones or carbon microphones are usually very expensive and mainly used for instruments.
For performous we recommend dynamic microphones as they are most commonly used with live singing performances
and are the best in suppressing environment noise like for example the speakers you're using to play back the music.
Some examples of good quality dynamic microphones:
 - Behringer XM8500S (sold as single unit)
 - Behringer XM1800S (sold in a pack of 3)
 - Samson R21S
 - American audio VPS-20
 - Numark WM200
 - Shure SM58

Next up you need some way of connecting it to your PC.
There are a lot of cheap USB audio interfaces that offer [XLR inputs](https://en.wikipedia.org/wiki/XLR_connector) (most mics use XLR cables).
Some examples:
- Behringer U-Phoria UM2 USB (1 input)
- Behringer Xenyx 302USB (1 input)
- ESI MAYA 22 USB (1 input)
- Behringer U-Phoria UMC202HD (2 inputs)
- Presonus AudioBox USB 96 (2 inputs)
- Singstar adapter (2 inputs) -> the USB adapter that came with the PS2 game Singstar.

This however does only provide a microphone input to your PC, it does not allow you to echo your voice over the speakers. For that you need a mixer. Most, if not all USB audio interfaces are HID-compliant meaning that they will work with any operating system. They'll just appear as another sound card in your system's audio settings.

### Advanced equipment
Going up from a simple audio interface we have an audio mixer, most cheap analog mixers will do.
Keep in mind that most of these mixers only have a single stereo USB output (if any) so they may still require additional USB audio interfaces if you plan to use performous' pitch recognition. 

If you use performous in karaoke mode (without pitch recognition) 
you can ignore the audio interface requirement and only use the mixer instead.
Some mixers to start with:
- Behringer Xenyx 802 / Xenyx 802 USB (only USB variant has 2ch USB recording)
- Power Dynamics PDM-D301BT (with 2ch USB)
- Samson MDR430 (NO USB)
- Alesis Multimix 4 USB FX (with 2ch USB)

These are fine for small scale karaoke at home comparable to a karaoke box in Asia where you get a small room with 2 mics. If you want more than 2 microphones however we start expanding to bigger mixers like for example the Midas DM12 (no USB) or the Behringer XENYX UFX1604 (16 track USB recording) 
Please do some research on the USB capabilities of your mixer if you want to use performous' built-in pitch recognition! to use that you need some way of routing the raw microphone input to your pc. this can be done either with seperate USB audio interfaces using direct output, aux send or subgroup channels connected to them. or you can get a mixer that has multichannel recording like the Behringer XENYX UFX1604, but these are usually more expensive.
Some mixers like, for example, the Xenyx X2442, only have 2 channel USB but they provide direct outputs on the
mic channels which you can connect to USB audio interfaces for multitrack recording.
Most mixers also have one or more aux-send/fx channels, which can be routed to either a PC (for pitch recognition) or a monitor speaker.
This is especially useful when you run performous in a stage setup where the performers will face the public.
As seen in this picture:
![](https://i.imgur.com/VR2328v.jpg)
Usually the monitor speaker will have the microphone volume higher than the main mix for the public.
Because the monitor speaker is facing the microphones it is essential to have dynamic microphones in this setup since they are less likely to end up in a feedback loop.

### Completely over the top
If you're going really professional we recommend a digital mixer. 
some examples are:
- Behringer X32 (X32 / X32 compact / X32 producer / X32 RACK) 
- Allen & heath QU-16 / QU-32
- QSC Touchmix-30 Pro

Most, if not all, digital mixers offer multitrack USB recording for performous' pitch recognition.
These digital mixers also offer the ability to connect stage boxes to them.
This allows you to dump this box under the stage or under a table and connect all your mics and speakers to this box,
which is then connected to your console via a single Ethernet cable.
This also opens up the possibilities for using multiple monitor speakers and giving each participant it's own mix.
This results in the following setup:
![](https://i.imgur.com/RgVOmgR.jpg)

## Considerations for going wireless ##

There are certain benefits of using wireless equipment - less clutter, avoiding tripping over cables and better flexibility to name a few. However some limitations should be taken into account as well:
- latency

  Several types of latency issues can be compensated in Performous, there is one type that cannot be. It is the time drift between a player singing into microphone and hearing his/her voice in the speakers. This problem is often seen when using bluetooth protocol with A2DP profile where latency typically achieve 100-150 ms. A possible solution is to use aptX low-latency codec (if the device supports it) but this is yet to be confirmed by a Performous user.

- interference

  Consider getting wireless microphones with configurable frequencies - especially if you want to use more than one unit at once. Note that older wireless microphones with fixed frequency of 800MHz are likely to get in trouble sharing the same bandwidth as 5G cellular networks. 

- range, battery life, time to charge, etc.

## Example configurations

### Setup using TV-internal speakers

Requirements:
- TV with AV RCA input for audio and video (this is sadly becoming less of a standard)
- HDMI2AV adapter (you definitely want one with a power supplied by a USB port)

Benefits:
- you do not need a separate (set of) speakers saving some space in the room

Limitations:
- HDMI2AV adapter only outputs SD resolution (some tv's also have audio in for VGA video which is another option)
![](https://i.ibb.co/VYv87pW/hdmiav-performous.jpg)