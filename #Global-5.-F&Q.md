1. CoverImage is displayed, but black screen when video is playing.

    ``` java
    /**
     * Make sure in AndroidManifest.xml, hardwareAccelerated is enabled in application/activity context
    */
    android:hardwareAccelerated="true"
    ```
    
2. Ad creatives cannot display

    ``` java
    /**
     * Make sure AndroidManifest.xml, read/write storage permissions is declared
    */
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    ```
    > If your Application is above Android M(23), you need request permission dialog, 
    [VMFiveAdNetwork Demo App's implementation](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/MainActivity.java)
    ``` java
    // check permissions for M, if some permission denied, it would shut down activity
    checkRequiredPermissions();
    ```
    
    > If the issue is still there,probably is because the user disables the permission. Go to Settings / Application Info / your package name / read or write permission to activate

3. How to  print log in release mode SDK?
    ``` java
    adb logcat -c
    adb shell setprop log.tag.adnsdk VERBOSE
    adb logcat > adnsdk.log
    ```

    > Logs are default shown in debug mode SDK
    
4. Collect data about Apps installed on client device

    If you're willing to collect data for us, we will share more revenue with you. You need to use a SDK built in dialog to inform users.[reference: MainActivity.java](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/MainActivity.java#L135)
    
    ```java
    // need to enable app scan in backend, and prompt this dialog to notice user
    ADN.showAppScanDialog(this, "Are you willing to let us to detect the apps you have in your phone?");
    ```

    If you have already asked for permissions, simply enable the app scan function.
    
    ```java
    ADN.setAppScanEnable(this, true);
    ADN.setAppScanConfigured(this, true);
    ```