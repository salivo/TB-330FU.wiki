# Install GAPPS with ROOT
 - Download right Android and ARM64 from [here][https://wiki.lineageos.org/gapps/](https://mindthegapps.com/)\=
 - With the [magiskgapps.com](https://magiskgapps.com/) convert to Magisk module
 - Download and push outputted file to tablet
```console
adb push MagiskGAppsMaker.zip /storage/emulated/0/Download 
```
 - Open Magisk app and go to `Modules` section
 - Click `Install from storage` button
 - Choose pushed file and install it, then reboot
 - done!

# Fix audio via jack with ROOT
 - Enter android console
```console
adb shell
```
 - Enable audio 
```adb shell
su
setprop persist.sys.overlay.devinputjack true
```
# Fix audio via jack without ROOT 
 - Go to the `Treble settings`
 - And enable `Use alternative audio jack detection`
 - Reboot
