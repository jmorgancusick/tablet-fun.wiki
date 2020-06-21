Welcome to the tablet-fun wiki!

Useful commands:

Decode an apk file to read the AndroidManifest.xml (package names and class names within)

~~~
apktool d Fully-Kiosk-Browser-v1.39.3-fire.apk
~~~


Enable accessibility on tablet through ADB

~~~
adb shell settings put secure accessibility_enabled 1
~~~

Enable Fully-Kiosk-Browser through ADB

~~~
adb shell settings put secure enabled_accessibility_services de.ozerov.fully/de.ozerov.fully.FireAccessibilityService
~~~


### For adb debugging:

* Developer Options:

  * On

  * USB debugging

* Use USB to "Transfer files"

* ```adb devices```