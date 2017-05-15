  蓋版影音廣告(Video Interstitial)可支援AdMob,DFP,和Mopub輪播.原生影音廣告(Native Video Ad)目前只支援Mopub輪播. 串接前請記得在 AndroidManifest.xml 宣告權限, 及所需的 activity

#### AdMob
----
  * [Banner](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/AdMobBanner.java)
  * [Interstitial](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/AdMobInterstitial.java)

#### DFP
----
  DFP 代碼撰寫方式與 AdMob 相同
  * [Banner](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/AdMobBanner.java)
  * [Interstitial](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/AdMobInterstitial.java)

#### MoPub
----
  串接 MoPub 時請先確認 MoPub 版本 以及本SDK之相容性, 同時為了讓 MoPub 與 本SDK 相容, 請串接者務必下載 MoPub SDK source 增加一個介面供第三方 Tracking service 使用, 同時請務必使用 VM5 之 客製化Rendere, 詳述如下：
  
  1. 相容性

   建議使用 MoPub 4.1.2 以上版本 搭配 本SDK 3.1.3 以上之版本
   
  2. 修改 MoPub SDK 部分 source code
     * Step1: 下載 ```mopub-android-sdk``` 的 [source module](https://github.com/mopub/mopub-android-sdk/releases/tag/v4.12.0)
     * Step2: 引入其中的```mopub-sdk```至您的專案
     * Step3: 進入其中的sub module ```mopub-sdk-base``` 編輯 ```com.mopub.network.TrackingRequest``` 
     * Step4: 增加以下程式片段 try-catch範圍中的程式碼 (完整檔案見 [TrackingRequest](https://gist.github.com/aaronlee-xyz/a016e89511ec1140c91749d1ecfb02cd))
 
  ```java
  public static void makeTrackingHttpRequest(@Nullable final Iterable<String> urls,
            @Nullable final Context context,
            @Nullable final Listener listener,
            final BaseEvent.Name name) {
  
      ...
      
      final TrackingRequest trackingRequest = new TrackingRequest(url, internalListener);
      requestQueue.add(trackingRequest);
      /*VM5 add start*/
      try {
          Object object = Class.forName("com.core.adnsdk.ComscoreTrackingMediator").getMethod("getInstancee").invoke(null);
          java.lang.reflect.Method method = Class.forName("com.core.adnsdk.ComscoreTrackingMediator").getMethod("sendTrackUrl", String.class);
          method.invoke(object, url);
      } catch (Exception e) {
          e.printStackTrace();
      }
       /*VM5 add end*/
    }
  }
  ```
  3. 使用 VM5 客製化 Render 取代 MoPub 原生 Renderer
  
  為了使 本SDK 與 MoPub 相容，請改用 VM5MoPubVideoNativeAdRenderer, 同時本 Renderer 提供的外觀較美觀
   
  ```java
     // Set up a renderer for a video native ad.
     videoAdRenderer = new VM5MoPubVideoNativeAdRenderer(
             new VM5MediaViewBinder.Builder(R.layout.vm5_video_ad_list_item) //使用vm5客製layout
                     .titleId(R.id.native_title)
                     .textId(R.id.native_text)
                     .mediaLayoutId(R.id.native_media_layout)
                     .iconImageId(R.id.native_icon_image)
                     .callToActionId(R.id.native_cta)
                     .privacyInformationIconImageId(R.id.native_privacy_information_icon_image)
                     .build());
 
     // Register the renderers with the MoPubAdAdapter and then set the adapter on the ListView.
     mAdAdapter.registerAdRenderer(videoAdRenderer);
   ```
   客製化Renderer所需之素材(layout, drawable)，請至 [VMFiveMoPubAdapter](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveMoPubAdapter)下載

  4. Mopub 資料格式
  
   > Data: {"test": 1, "apiKey": "5630c874cef2370b13942b8f", "placement": "placement(native_mopub)"}
  
  5. MopPub 串接方式

  * [Banner](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveMoPubAdapter/src/VM5Banner.java)
  * [Interstitial](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveMoPubAdapter/src/VM5Interstitial.java)
  * [Native Static](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveMoPubAdapter/src/VM5NativeStatic.java)
  * [Native Video(支持設定comscore tracking)](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveMoPubAdapter/src/VM5NativeVideo.java)
  * [Reward Video](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveMoPubAdapter/src/VM5Reward.java)
  
## Unity

#### 串接 Reward
----
  * [Reward](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveUnity#串接-reward)
  
#### 串接 Card
----
  * [Card](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveUnity#串接-card)