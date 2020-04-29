# How to downgrade GCC 8.3 on Windows

This guide describes how to downgrade GCC under Windows from version 8.3 to 8.2 in case of compile errors.

**This is for Windows Users only for compiling Olive one Windows machines, be warned: This was done using MSYS - MinGW64 [64-Bit] Terminal for compiling, and the process for 32 bit may be different**

---

If you were attempting to compile olive you may have noticed that it ran into a compiler error:

![image](https://user-images.githubusercontent.com/5027750/53308707-448ed680-3858-11e9-879c-b4387c190756.png)

This was due to a serious compiler error on GCC Version 8.3: https://github.com/msys2/MINGW-packages/issues/5006

Fortunately one user mentioned that to resolve this the GCC needs to be downgraded to 8.2; however, this is not a simple task for it involves downloading necessary files and placing them into the right folders:

First you need to download the necessary packages 8.2 from the msys2 package repository:
(http://repo.msys2.org/mingw/x86_64/) These files are required:

```
mingw-w64-x86_64-gcc-objc-8.2.0-3-any.pkg.tar.xz
mingw-w64-x86_64-gcc-libs-8.2.0-3-any.pkg.tar.xz
mingw-w64-x86_64-gcc-libgfortran-8.2.0-3-any.pkg.tar.xz
mingw-w64-x86_64-gcc-fortran-8.2.0-3-any.pkg.tar.xz
mingw-w64-x86_64-gcc-ada-8.2.0-3-any.pkg.tar.xz
mingw-w64-x86_64-gcc-8.2.0-3-any.pkg.tar.xz
```

---

Next, copy those files into where msys would hold the packages (This is Msys64 [64-Bit]):
`C:\msys64\var\cache\pacman\pkg`

From there, using the MSYS terminal, we can now downgrade GCC:

```
cd /var/cache/pacman/pkg
pacman -U mingw-w64-x86_64-gcc-objc-8.2.0-3-any.pkg.tar.xz mingw-w64-x86_64-gcc-libs-8.2.0-3-any.pkg.tar.xz mingw-w64-x86_64-gcc-libgfortran-8.2.0-3-any.pkg.tar.xz mingw-w64-x86_64-gcc-fortran-8.2.0-3-any.pkg.tar.xz mingw-w64-x86_64-gcc-ada-8.2.0-3-any.pkg.tar.xz mingw-w64-x86_64-gcc-8.2.0-3-any.pkg.tar.xz
```

---

At this point you need to use Git command to download Olive from the master branch, but instead of the default location where you would use git I had to move my folder location to where it would not be under a folder name with spaces between words due to Linux/Unix's kernal syntax (A.K.A "The Corruptinator"):

![image](https://user-images.githubusercontent.com/5027750/53783672-75f64a80-3ec7-11e9-8870-c831551a27f7.png)

```
cd /c/
mkdir git
cd git/
mkdir Olive
cd Olive/
```
![image](https://user-images.githubusercontent.com/5027750/53783747-ba81e600-3ec7-11e9-9b94-288aa9686846.png)

Just make a folder on the `C:/` Drive on Windows.
From there, following the compiling instructions: https://olivevideoeditor.org/compile.php
The compile actually works!

```
git clone https://github.com/olive-editor/olive.git
qmake
make
```

![image](https://user-images.githubusercontent.com/5027750/53781397-915c5800-3ebd-11e9-987c-c2083136e8fd.png)

You'll find the compiled files under the `debug` folder, that is where I found the olive-editor.exe, but when I started it that is where the issue comes in. I got these SYSTEM ERRORS due to Missing Files:

![image](https://user-images.githubusercontent.com/5027750/53781223-c9af6680-3ebc-11e9-8fd9-faa7b5d6831e.png)
![image](https://user-images.githubusercontent.com/5027750/53781229-d16f0b00-3ebc-11e9-95e3-91abefff1784.png)
![image](https://user-images.githubusercontent.com/5027750/53781232-d633bf00-3ebc-11e9-873c-fa57190fde94.png)
![image](https://user-images.githubusercontent.com/5027750/53781236-daf87300-3ebc-11e9-8ba2-05447c63f432.png)

As it turns out, the compiling does not include the necessary .dlls to make Olive work.

---

As an alternative, you need to run live from the MSYS terminal instead:

![image](https://user-images.githubusercontent.com/5027750/53783821-12205180-3ec8-11e9-8037-3eeec70c2b49.png)

Then the Olive software will run:
![image](https://user-images.githubusercontent.com/5027750/53783891-54e22980-3ec8-11e9-841e-7f7af4904585.png)

However, if you don't want to go through the trouble of running Olive from the terminal, you could copy the necessary .dlls from the bin folder within the msys64 folder location (C:/msys64/mingw64/bin), to the debug or release folder where olive-editor.exe is located.

**Alternatively you could also add `C:/msys64/mingw64/bin` to the _PATH_ Environment Varaiables as a more simpler way**.

---

[That's about it, if you have any problems please ask questions on the Github Issue Tracker or the Discord server.]