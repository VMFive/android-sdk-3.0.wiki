## import with maven

1. modify ```build.gradle``` to include ```VMFiveADNSDK Maven config```, ```Google GMS```. Your ```build.gradle``` should look like this：
    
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
    
> If you are worry about the auto update mechanism of gradle influence your compile time, remove ```configurations.all```. However, this could affect the time cached dependency to be updated. This SDK will automatically notify you when new SDK version is available. If you fail to get new version of SDK, try ```./gradlew --refresh-dependencies``` to force update.
    
        06-21 18:18:13.568 13385-13419/com.core.vmfiveadnetwork E/CentralManager: Please update ADN SDK to the most updated version!
        06-21 18:18:13.568 13385-13419/com.core.vmfiveadnetwork E/CentralManager: Current SDK version: 3.0.0
        06-21 18:18:13.568 13385-13419/com.core.vmfiveadnetwork E/CentralManager: The most updated SDK version: 3.0.1
    
    > You can also specify a version of SDK to be used(https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveADNSDK/com/vmfive/VMFiveADNSDK), ```'com.vmfive:VMFiveADNSDK:3.0.0:debug@aar' ```

## import with AAR

1. [Download the latest AAR](https://github.com/VMFive/android-sdk-3.0/releases)
2. import SDK by following the steps of ```new module -> import .JAR/.AAR``` 
3. make sure ```settings.gradle``` include the SDK, you should see something like this in the file ```include ':adnsdk-release'```
4. modify build.gradle，to apply dependency with maven，use the local AAR module instead
```Java
          dependencies {
              compile fileTree(dir: 'libs', include: ['*.jar'])
              /*remove maven dependency*/
              //debugCompile 'com.vmfive:VMFiveADNSDK:+:debug@aar' //remove
              //releaseCompile 'com.vmfive:VMFiveADNSDK:+:release@aar' //remove
              /*change to local module dependency*/
              debugCompile project(path: ':adnsdk-release', configuration: 'debug') //add
              releaseCompile project(path: ':adnsdk-release', configuration: 'release') //add
              
              ...
          }
```

## Update AndroidManifest.xml

1. add necessary permissions to ```AndroidManifest.xml``` 

    ```java
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
   //The following permission could be omitted but it is strongly recommended to include them for potentially better ad revenue
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
    ```

2. To support the full screen ad which is enabled by default, declare ```ExpandFullScreenActivity``` in AndroidManifest.xml
    ```java
    <activity
            android:name="com.core.adnsdk.ExpandScreenVideoActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
            android:hardwareAccelerated="true">
    </activity>
    ```
## Proguard setting(optional)

If Proguard is applied, add the following lines to proguard-rules.pro to prevent warning message
1. ```-keep class com.comscore.** { *; }``` 
2. ```-dontwarn com.comscore.**```

***

Next Step -> [串接廣告](https://github.com/VMFive/android-sdk-3.0/wiki/2.-%E5%BB%A3%E5%91%8A%E6%A0%BC%E5%BC%8F) 