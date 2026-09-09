Introduction:

This is the review procedure for app developers requesting inclusion in the default app catalog. 

* If an app supports supports native Android and web technology (HTML/JS) usage: then test both with and without the native app installed. Learning units (e.g. lessons) should open in the native app when the native app is installed.
* If an app supports only supports native Android (e.g. app installation is required): test as below with the app installed. Test once without the app is installed to confirm that users who don't have the app installed are directed to an app store. 

Testing must always use the latest Respect APK from [GitHub releases](https://github.com/UstadMobile/Respect/releases).

| Test    | General | With native Android app installed | Without native Android app installed
| -------- | ------- |   -------------------------------- | --------------------- |
| **Content**
| 1a: App is primarily for educational purposes/has significant educational yes  | (Yes/No) | - | -
| 1b: Contents adhere to [Google Play families policy](https://support.google.com/googleplay/android-developer/answer/9893335?hl=en&ref_topic=9877766&sjid=1485289409302658763-EU) | (Yes/No) | - | -
| 1b: App has sufficient content available without requiring payments from the user to be useful | (Yes/No) | - | -
| **Compatibility**
| 2a: App be successfully added using the launchable app manifest URL provided by the developer  | (Pass/Fail) | - | -
| 2b: Default catalog (if provided) can be browsed  | - | (Pass/Fail) | (Pass/Fail)
| 2c: Learning units in default catalog open as expected without additional login credentials required | - | (Pass/Fail) | (Pass/Fail/Not Supported)
| 2d: If native app is required but not installed, user is taken to app store | - | - | (Pass/Fail)
| **xAPI usage data**
| 3a: Completing learning units sends xAPI usage data to the launcher app  | - | (Pass/Fail) | (Pass/Fail)
| **Offline support** 
| 4a: Learning units work offline | - | (Pass/Fail) | (Pass/Fail)

Notes:
* 2b: Test by opening at least three learning units selected at random. When native app installed, learning units should open in native app (not webview).
* 3a: Test by creating an assignment with _at least three_ learning units (e.g. lessons) selected at random. Open the assignment as a student and complete each unit, then check that the completion of each unit is shown as expected.
* 4a: Test at least three learning units selected at random. Before each test (e.g. before starting test with native app installed, and before test without native app installed) ensure the Respect launcher app is _fully cleared_ (uninstalled/reinstall, using app settings, go to Respect app, then clear all storage, or command line `adb shell pm clear world.respect.app`) <br/> <br/>
When online go to each learning unit, click the download button, and wait for the download to complete. Put the device in airplane mode (offline). Then test completing the learning unit offline.


