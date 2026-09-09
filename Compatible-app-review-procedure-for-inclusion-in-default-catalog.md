Introduction:

This is the review procedure for app developers requesting inclusion in the default app catalog. 

* If an app supports supports native Android and web technology (HTML/JS) usage: then test both with and without the native app installed. Learning units (e.g. lessons) should open in the native app when the native app is installed.
* If an app supports only supports native Android (e.g. app installation is required): test as below with the app installed. Test once without the app is installed to confirm that users who don't have the app installed are directed to an app store. 

Testing must always use the latest Respect APK from [GitHub releases](https://github.com/UstadMobile/Respect/releases).

# 1. Contents:

i) Is app primarily for educational purposes or have significant educational use?

ii) Does app and contents adhere to the [Google Play families policy](https://support.google.com/googleplay/android-developer/answer/9893335?hl=en&ref_topic=9877766&sjid=1485289409302658763-EU) (all relevant sections). In particular is the content suitable for children of the intended age range as per Google Play families policy? This applies to all apps to be included in the default catalog, including those that are not distributed through Google Play and those that only use HTML/JS versions.

iii) Does the app have sufficient content available without requiring payments from the user to be useful? Apps may still have premium content that requires payment provided that there is sufficient content available that the app is still useful even when users do not pay. 

# 2: Compatibility

i) Can the app be successfully added using the launchable app manifest URL provided by the developer?

ii) Can the default lesson catalogs be browsed (if provided/applicable)?

# 3: xAPI usage data

i) Does the app provide xAPI usage data indicating lesson completion? Test by creating an assignment with _at least three_ learning units (e.g. lessons) selected at random. Open the assignment as a student and complete each unit, then check that the completion of each unit is shown as expected.

# 4: Offline support

i) Does the app support learning units (eg lessons) being used offline. Select _at least three_ learning units at random. 

ii) Clear the Respect app storage (either by going to apps, selecting the Respect app, and clearing all storage, not just the cache or running the `adb shell pm clear world.respect.app` command).

iii) When online go to each learning unit, click the download button, and wait for the download to complete. Put the device in airplane mode (offline). Then complete the learning unit.



