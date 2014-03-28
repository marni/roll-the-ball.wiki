## Prerequisites

* Download and unpack [SDL](http://www.libsdl.org/download-2.0.php)
* Download and unpack [Android NDK](https://developer.android.com/tools/sdk/ndk/index.html)
* Download and unpack [Android SDK](https://developer.android.com/sdk/index.html)
* *Note*: code tested with *NDK r9d* and *SDK 20140321*
* Install ant 
* After all of the above, setup the *PATH* environmental variables correctly, so that these commands work in your shell:

    * ndk-build
    * adb
    * ant


* Go to Android folder in sdl_example, and copy, or make a symbolic link to SDL so that it looks like that:

`sdl_example/Android/jni/SDL`

* Compile all C/C++ code, by running `ndk-build`. This should compile all native code and generate the binary version of the SDL2 and the ball code.

```
$ cd sdl_example/Android
$ ndk-build
```

* Compile all the Java code by running `ant debug`. This will build the Java stub and link the app with SDL2 and the ball example. This generates the .apk

```
$ adb debug
```

* Install the .apk onto the device by connecting your device via USB and running:

```
$ adb debug install
```
