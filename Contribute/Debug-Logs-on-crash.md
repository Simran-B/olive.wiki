# How to obtain debug logs on crash

## How to find the basic debug log [ All platforms ]

Olive gives you access to a basic debug log through Help > Debug Log.

![How to find it](https://user-images.githubusercontent.com/7990860/53799724-d1e9bf00-3f19-11e9-9bd1-ba4861c93f9e.png)

It logs:

* The loading and unloading of imported media, plus any warnings the libraries used might issue (libPNG, ffmpeg, etc.)
* How your graphics card driver handles Olive's effects.
* How FFMpeg handles the export process - if it was able to find the encoder, if settings were valid...
* Whenever Olive autosaves your project.

## Advanced debug log [ Mac / Linux ]

In some cases, more detailed information is needed or the program crashes and so does the debug log.
That's why, besides the Debug Log window, Olive outputs the log to the terminal, plus extra information, such as file sample rate, the decoder used, etc.

![The advanced debug log on a Linux terminal](https://user-images.githubusercontent.com/7990860/53800317-36594e00-3f1b-11e9-9732-5f81177bcf0c.png)

Olive will copy every debug message from debug log to the terminal window, plus additional details, so even if the program crashes, one can still copy the log, using `Ctrl+Shft+C` (Linux) or `Cmd+C` (Mac).

## Backtracing a crash with GDB [ Windows / Linux / pre-Mojave macOS ]

***TODO*** Have someone test this on an actual Mac, even though Xcode ships with LLDB so that might be easier to do.

***TODO*** Have someone confirm for me if MSYS2 utils are available on the default command prompt and if MSYS shell can run .EXEs from the filesystem.

Using this method, it is possible for the developers to pinpoint the specific function that caused the crash. 

**WARNING** Most releases of Olive that can be easily downloaded, such as the AUR and the AppImage never had/have removed debug symbols. Put simply, doing this is pointless unless you [compile Olive yourself](https://olivevideoeditor.org/compile.php).

First of all, you need GDB:

* Ubuntu/LinuxMint: `sudo apt install gdb`
* Arch Linux: `sudo pacman -S gdb`
* macOS: [install Homebrew](https://brew.sh/) and run `brew install gdb` on a terminal.
* Windows: [install MSYS2](https://www.msys2.org/) and run, on the MSYS shell, `pacman -S mingw-w64-x86_64-gdb`.

Launch Olive through gdb using a terminal.

```
[carlos@ArchCarlos ~]$ gdb Build/olive/olive-editor 
GNU gdb (GDB) 8.2.1
Copyright (C) 2018 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
Type "show copying" and "show warranty" for details.
This GDB was configured as "x86_64-pc-linux-gnu".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
Find the GDB manual and other documentation resources online at:
    <http://www.gnu.org/software/gdb/documentation/>.

For help, type "help".
Type "apropos word" to search for commands related to "word"...
Reading symbols from Build/olive/olive-editor...done.
(gdb)
```

**NOTICE** that gdb will spend a few seconds looking for debug symbols:

`Reading symbols from <somewhere>/olive-editor...done.`

If instead you get this:

`Reading symbols from <somewhere>/olive-editor...(no debugging symbols found)...done.`

This means backtracing will be pointless, as no function names will be given.

If you do have debugging symbols, type `run` + Enter to start logging.

```
(gdb) run
Starting program: /home/carlos/Build/olive/olive-editor 
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/usr/lib/libthread_db.so.1".
[New Thread 0x7fffea1fa700 (LWP 3672)]
2019-03-05T08:16:04 [DEBUG] using qt5ct plugin
<too many words>
```

Reproduce the crash and once it occurs, type `bt` + Enter to get function names.

```
Thread 9 "RenderThread" received signal SIGSEGV, Segmentation fault.
[Switching to Thread 0x7fffc258f700 (LWP 13880)]
(gdb) bt
#0 Function name at /usr/lib/library.so
...
#42 Function name at renderthread.cpp
...
```

This generates a massive, but very detailed log.
