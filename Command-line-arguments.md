The available command line options are documented here. If you have trouble with the program (no songs found, audio not working, etc), try running it on a terminal. Some useful debug information is printed there.

## Generic options

| Option | Description |
| ----------- | ----------- |
| **-h [--help]** | you are viewing it|
| **-l [--log] _arg (=.*/error)_** | selects log level for given subsystem |
| **-v [--version]** | display version number |
| **--songlist arg** | save a list of songs in the specified folder in xml format |

## Configuration options

| Option | Description |
| ----------- | ----------- |
| **--audio _arg_** | specify the audio devices to use, see _--audiohelp_ |
| **--audiohelp** | help and examples on _--audio_ usage, see [Audio Configuration](https://github.com/performous/performous/wiki/Audio-Configuration) for details |
| **--jstest** | Utility to get joystick button mappings |

Any arguments without a switch are interpreted as song folders.