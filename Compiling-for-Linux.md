So you think you can compile Olive on Linux?

...Well you're right!

Olive has two major dependencies: **Qt 5.5+** and **FFmpeg 3.4+**. The source code can be modified slightly to compile with earlier versions than these, but it is not recommended as it will start to lose some format/codec support and features in the process.

Depending on your distribution, the provided package manager should include recent enough versions of both of these dependencies. For demonstration purposes, we shall use **Ubuntu 18.04**, but most distributions should have equivalent commands.

Open up Terminal and use the following instructions to build Olive from source.

First our build environment:

`sudo apt-get install build-essential`

Next, we'll need to install Qt 5:

`sudo apt-get install qt5-default qtmultimedia5-dev libqt5multimedia5 libqt5multimedia5-plugins`

Olive relies on Qt's multimedia module and plugins to play audio, which are not installed by default, so we have to add them manually here. If Olive plays no sound on your setup, it's very likely you don't have Qt multimedia plugins installed.

Qt also provides an official Linux installer on [their website](https://qt.io/) which, depending on your distribution, may provide you with a much more recent version.

To install the FFmpeg libraries necessary for building:

`sudo apt-get install libavformat-dev libavcodec-dev libavfilter-dev libavutil-dev libswscale-dev libswresample-dev`

Olive's format/codec support is provided more or less entirely by FFmpeg. While the FFmpeg build from your distribution's package manager should cover most of the major formats in use today, compiling it from source will give you full control over which codecs it (and hence Olive) will be able to support. Check [FFmpeg's compilation guide](https://trac.ffmpeg.org/wiki/CompilationGuide/Ubuntu) for more information.

By this point, all dependencies should be installed. Grab a copy of the source code with:

`git clone https://github.com/olive-editor/olive.git`

Enter the Olive folder:

`cd olive`

Generate a Makefile:

`qmake`

And finally run `make` to compile Olive:

`make`

Once `make` is complete, Olive should be ready to run.

`./Olive`

Enjoy!