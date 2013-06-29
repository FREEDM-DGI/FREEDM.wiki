If the DGI crashes, you'll need to get a stack trace of the crash before reporting it. The developers will need a full stack trace to properly debug your crash if they are unable to reproduce it themselves; the DGI's log output is rarely sufficient.

First, you need to make sure you've built the DGI with debug symbols:

```
cmake -D CMAKE_BUILD_TYPE=Debug
make
```

Next, enable generation of core files. Most Linux systems don't create core dumps by default. To enable generation of core dumps for the current session:

`ulimit -c unlimited`

If you want a core dump every time DGI crashes, you might want to change the limit in a wrapper script for the DGI, or in your shell's configuration.

Now run DGI, and when it crashes you'll get a file named _core_ or _core.pid_ which can be read with gdb:

`gdb ./PosixBroker core`

Now, at the gdb prompt:

```
set logging on
thread apply all bt full
```

Now press enter for a while -- the fully-expanded stack trace is likely to be quite large.  When you're done, quit gdb by typing `quit` and find the stack trace in _gdb.log_