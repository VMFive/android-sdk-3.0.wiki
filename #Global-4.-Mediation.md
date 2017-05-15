  Please note that: Video interstitial supports DFP,AdMob, and Mopub. Native video ad only supports Mopub.
  Please remember to declare necessary permissions and activities upon integrating these mediations.

#### AdMob
----
  * [Banner](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/AdMobBanner.java)
  * [Interstitial](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/AdMobInterstitial.java)

#### DFP
----
  DFP is used as AdMob
  * [Banner](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/AdMobBanner.java)
  * [Interstitial](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/AdMobInterstitial.java)

#### MoPub
----
Before integrating Mopub, please make sure the Mobup version your are using is compatible with our SDK. Once the version is checked, you may start modifying the source of MoPub SDK to work with our SDK in terms of better tracking capability powered by 3 party, and the custom Renderer from Vm5 should be used.
  
  1. compatibility

   It is recommended to use MoPub SDK v4.12.0 (and above) with our SDK v3.1.3 (and above)
   
  2. add a code snippet to MoPub SDK source code
     * Step1: download the source of ```mopub-android-sdk``` [source module](https://github.com/mopub/mopub-android-sdk/releases/tag/v4.14.0)
     * Step2: import ```mopub-sdk``` to your project
     * Step3: enter the sub module ```mopub-sdk-base``` and modify ```com.mopub.network.TrackingRequest``` 
     * Step4: add the following code snippet (enclosed by try-catch) to it (for full example, see [TrackingRequest](https://gist.github.com/aaronlee-xyz/a016e89511ec1140c91749d1ecfb02cd))
 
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
  3. use VM5 custom AdRenderer to replace Mopub renderer. This step is necessary to make this SDK works with Mopub to provide better 3rd party tracking. Plus that VM5 custom renderer looks better than the original one.
   
  ```java
     // Set up a renderer for a video native ad.
     videoAdRenderer = new VM5MoPubVideoNativeAdRenderer(
             new VM5MediaViewBinder.Builder(R.layout.vm5_video_ad_list_item) //use vm5 custom layout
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
  >The ```res``` that custom renderer need (layout, drawable) can be downloaded from [VMFiveMoPubAdapter](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveMoPubAdapter)

  4. Mopub data format
  
   > Data: {"test": 1, "apiKey": "5630c874cef2370b13942b8f", "placement": "placement(native_mopub)"}
  
  5. VM5 Adapter for MopPub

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