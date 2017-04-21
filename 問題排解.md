1. 影音廣告的影片, 有顯示CoverImage, 但播放影片時為黑屏

    ``` java
    /**
     * 請確認在 AndroidManifest.xml, 該版位所對應的 Activity/Application context 是否有啟用 hardwareAccelerated
    */
    android:hardwareAccelerated="true"
    ```
    
2. 廣告無法顯示素材的圖檔, 或影音廣告的影片, 無顯示CoverImage, 播放影片時也是黑屏

    ``` java
    /**
     * 請確認在 AndroidManifest.xml, 是否有增加 read/write storage permissions
    */
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    ```
    > 若開發者的 Application 為 Android M(23) 版本以上, 需要增加 request permission dialog, 可參考
    [VMFiveAdNetwork Demo App 的實現](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/MainActivity.java)
    ``` java
    // check permissions for M, if some permission denied, it would shut down activity
    checkRequiredPermissions();
    ```
    
    > 若問題仍然存在, 可能是使用者已關閉權限, 可到 Settings / Application Info / your package name / read or write permission 手動啟用

3. 如何在 release mode 印出 ADNSDK log

    ``` java
    adb logcat -c
    adb shell setprop log.tag.adnsdk VERBOSE
    adb logcat > adnsdk.log
    ```

    > 在 debug mode, 請使用 ADNSDK debug build, 預設就會印出 log
    
4. 啟用收集用戶手機安裝App資訊

    若開發者同意開啟收集用戶手機安裝App資訊，可以提昇廣告效益，SDK可能會優先投放廣告給開發者，進而提高開發者廣告營收，開發者需要配合SDK，顯示相關訊息讓用戶知道！如[參考代碼: MainActivity.java](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/MainActivity.java#L135)
    
    ```java
    // need to enable app scan in backend, and prompt this dialog to notice user
    ADN.showAppScanDialog(this, "是否同意讓我們收集App安裝資訊");
    ```

    如果開發者已有現存機制可顯示相關收集App安裝資訊, 則可以使用底下方式開啟收集App安裝資訊功能, 但不跳出提醒視窗
    ```java
    ADN.setAppScanEnable(this, true);
    ADN.setAppScanConfigured(this, true);
    ```