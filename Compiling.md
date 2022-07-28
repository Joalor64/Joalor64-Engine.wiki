# Compiling
If you want to build the game yourself or build it with a mod, here's how to do it.

## How to Compile
### Windows / Mac / Linux
You must have [the most up-to-date version of Haxe](https://haxe.org/download). Seriously, stop using 4.1.5, it misses some stuff.

Then, follow the [Friday Night Funkin' Source Code Guide](https://gamebanana.com/tuts/13798). After you do this, you will need to install LuaJIT.

To install LuaJIT, put this command in Command Prompt or Powershell: `haxelib git linc_luajit https://github.com/nebulazorua/linc_luajit`

If you get an error about StatePointer when using Lua, run `haxelib remove linc_luajit` in Command Prompt or PowerShell, then re-install linc_luajit.

After that, install every dependency required for this thing to run.

Last but not least, if you don't want your mod to be able to run .lua scripts, delete the "LUA_ALLOWED" line on Project.xml.

Or if you don't want your mod to be able to run .hscript scripts, delete the "HSCRIPT_ALLOWED" line.

If you want video support on your mod, simply run `haxelib install hxCodec` on a Command Prompt or PowerShell. Otherwise, you can delete the "VIDEOS_ALLOWED" line.

If you don't want MP3 or WAV support, remove the "MP3_ALLOWED" and "WAV_ALLOWED" lines.

Once the game is compiled, the output will be generated in either of the following paths:

* (export/release/windows/bin)
* (export/release/macos/bin)
* (export/release/linux/bin)

If the game is compiled as a debug build, the output will be generated in either of these paths:

* (export/debug/windows/bin)
* (export/debug/macos/bin)
* (export/debug/linux/bin)

### Android (Support for Android will be added soon...)
1. Download the following:
* [JDK](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)
* [Android Studio](https://developer.android.com/studio)
* [NDK (r15c)](https://developer.android.com/ndk/downloads/older_releases?hl=fi)

2. After downloading, do the following:
* Install JDK
* Install Android Studio
* Unzip NDK (No Installation Required)

3. Setup Android Studio

To do this, go to Android Studio itself, and go to (Settings ->Appearance & Behavior->System Settings->Android SDK).
![andr](https://user-images.githubusercontent.com/59097731/104179652-44346000-541d-11eb-8ad1-1e4dfae304a8.PNG)
![andr2](https://user-images.githubusercontent.com/59097731/104179943-a9885100-541d-11eb-8f69-7fb5a4bfdd37.PNG)

4. In Command Prompt or Powershell, run the command `lime setup android`.

As seen in the screenshot below, you should use JDK. Not JRE.
![lime](https://user-images.githubusercontent.com/59097731/104179268-9e80f100-541c-11eb-948d-a00d85317b1a.PNG)

5. Install extension-androidtools, extension-videoview and replace the linc_luajit.

To install, open up Command Prompt or Powershell and type the following:
```cmd
haxelib git extension-androidtools https://github.com/jigsaw-4277821/extension-androidtools.git

haxelib git extension-videoview https://github.com/jigsaw-4277821/extension-videoview.git

haxelib remove linc_luajit

haxelib git linc_luajit https://github.com/jigsaw-4277821/linc_luajit.git

```
6. Open the project in the command line and use this command:

`lime build android -final`

The APK will be generated in this path:

(export/release/android/bin/app/build/outputs/apk/debug)

If compiled as a debug, the APK will be generated in this path:

(export/debug/android/bin/app/build/outputs/apk/debug)

## Yeah.

That's basically it.