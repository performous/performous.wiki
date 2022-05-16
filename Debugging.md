If Performous crashes or otherwise misbehaves, we may need you to get us a backtrace or other information to aid solving the issue (or if you are a developer yourself, this should be most helpful).

To get started, [[Building and installing from source|retrieve the current development version from Git]].

## Compile in debug mode

Once you are in the build folder:
```bash
$ cmake ../ -DCMAKE_BUILD_TYPE=Debug   # Override the default setting "RelWithDebInfo"
$ make
$ make install
```

This disables optimizations and makes Performous run somewhat slower. Debugging is possible also with optimized builds (`RelWithDebInfo`) but it is generally much easier without optimization.

## Make sure that you are not in full screen mode

First make sure that Performous is not in full screen mode because otherwise you will not be able to Alt+Tab away from it once it gets frozen by the debugger. By default Performous runs in a window but if you have changed the setting, start Performous without debugger, hit Alt+Enter to switch into windowed mode and then hit Ctrl+S in configuration to save the setting.

## Configure performous root path

If performous is executed it needs to find various files. One can configure the path by the environment variable `PERFORMOUS_ROOT`. For example in bash:
```bash
$ PERFORMOUS_ROOT=/usr/share/games/performous/ ./performous
```

If the configuration is extended and one want to test it the path must reference the local git repository. For example: If the build directory is on the same level as the performous (git repository):
```bash
$ PERFORMOUS_ROOT=../performous/ ./performous
```

## Run with gdb
```bash
$ gdb performous
$ (gdb) run
```

This starts the program and it will run normally until it exits or crashes. If it crashes, the window remains open but you should Alt+Tab to the debugger and get a backtrace:
```bash
$ (gdb) bt
```
This will show the exact position in code where the crash occurred and the function call chain leading to it.

Once you are finished with the debugging, exit gdb and force Performous to terminate:
```bash
$ (gdb) quit
```
## Run with Valgrind

If you are looking at memory leaks or memory-related crashes (both are very rare with Performous), you should be using Valgrind which is a powerful memory debugger for Linux (and some other systems):
```
$ valgrind --leak-check=full --show-reachable=yes --db-attach=yes performous
```

The first two parameters make Valgrind do a more thorough leak checking than by default. The third option makes Valgrind ask if you want to debug the error with gdb, after each error that occurs. You may wish to leave these options out if you don't really need them as the libraries that we use cause a lot of false alarms that might make it difficult to debug the issue that you are after.

Valgrind runs the code in an emulator, making it run extremely slowly. Do not expect realtime performance of Performous when running inside Valgrind.