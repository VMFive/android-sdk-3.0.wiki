## 透過maven自動引入

1. 修改 ```build.gradle``` 引入 ```VMFiveADNSDK Maven config```, ```Google GMS```，您的 ```build.gradle``` 最後應該看起來類似這樣：
    
```java
        android {
            repositories {
                maven {
                    url 'https://raw.githubusercontent.com/VMFive/android-sdk-3.0/master/VMFiveADNSDK/'
                }
            }
        }
        configurations.all {
            resolutionStrategy.cacheDynamicVersionsFor 0, 'seconds'
        }
        dependencies {
            compile fileTree(dir: 'libs', include: ['*.jar'])
            ...
            compile 'com.google.android.gms:play-services-ads:8.4.0'
            debugCompile 'com.vmfive:VMFiveADNSDK:+:debug@aar'
            releaseCompile 'com.vmfive:VMFiveADNSDK:+:release@aar'
        }
```
    
> 若開發者擔心 gradle 自動更新 dependencies 會影響編譯速度, 可將 ```configurations.all``` 移除, 但因Gradle有Cache機制, 一段時間後才會更新 dependencies, 若發生底下 error message, 可使用 ```./gradlew --refresh-dependencies``` 強制更新
    
        06-21 18:18:13.568 13385-13419/com.core.vmfiveadnetwork E/CentralManager: Please update ADN SDK to the most updated version!
        06-21 18:18:13.568 13385-13419/com.core.vmfiveadnetwork E/CentralManager: Current SDK version: 3.0.0
        06-21 18:18:13.568 13385-13419/com.core.vmfiveadnetwork E/CentralManager: The most updated SDK version: 3.0.1
    
    > 也可使用[指定版本](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveADNSDK/com/vmfive/VMFiveADNSDK), ```'com.vmfive:VMFiveADNSDK:3.0.0:debug@aar' ```

## 或者手動加入AAR

1. [下載最新版 AAR](https://github.com/VMFive/android-sdk-3.0/releases)
2. 將 SDK 以新增 ```new module -> import .JAR/.AAR``` 的方式引入 ```adnsdk-release.aar```
3. 確認 ```settings.gradle``` 內正確引入SDK，例如 ```include ':adnsdk-release'```
4. 修改 build.gradle，移除原本對maven的引用，改使用本地端的```adnsdk-release```module
```Java
          dependencies {
              compile fileTree(dir: 'libs', include: ['*.jar'])
              /*移除原本對 maven 遠端 adnsdk aar的引用*/
              //debugCompile 'com.vmfive:VMFiveADNSDK:+:debug@aar' //remove
              //releaseCompile 'com.vmfive:VMFiveADNSDK:+:release@aar' //remove
              /*改用本地端module*/
              debugCompile project(path: ':adnsdk-release', configuration: 'debug') //add
              releaseCompile project(path: ':adnsdk-release', configuration: 'release') //add
              
              ...
          }
```

## 更新 AndroidManifest.xml

1. 修改 ```AndroidManifest.xml``` 加入必要的權限

    ```java
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
   //若未加入下列權限，仍可正常投放廣告，但有部分功能會受到影響
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
    ```

2. 因預設會有影片全屏播放功能, 需要在 AndroidManifest.xml 宣告 ```ExpandFullScreenActivity```

    ```java
    <activity
            android:name="com.core.adnsdk.ExpandScreenVideoActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
            android:hardwareAccelerated="true">
    </activity>
    ```
## Proguard setting(optional)

如有需要使用Proguard,請在proguard-rules.pro裡面新增以下內容以避免執行Proguard時產生warning
1. ```-keep class com.comscore.** { *; }``` 
2. ```-dontwarn com.comscore.**```

***

Next Step -> [串接廣告](https://github.com/VMFive/android-sdk-3.0/wiki/2.-%E5%BB%A3%E5%91%8A%E6%A0%BC%E5%BC%8F) 