Supported Ad format:

 - [2-1 Native Video Card](#2-1-native-video-card)
 - [2-2 Native Ad in ListView and RecyclerView](#2-2-native-ad-in-listview-and-recyclerview)
 - [2-3 Interstitial](#2-3-interstitial)
 - [2-4 Reward Video](#2-4-reward-video)

## Ad Format
#### 2-1 Native Video Card
<p align="center">
<img src="https://github.com/applauseadn/android-sdk-3.0/blob/master/images/Video_Card.png?raw=true" alt="Video_Card" width="216" height="384">
</p>

###### Layout
------

You can apply the sample layout [```card_ad_item.xml```](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveAdNetwork/app/src/main/res/layout/card_ad_item.xml) ，but for user experience and ad performance reason，**We strongly suggest arrange the layout to fit in your user interface perfectly**。
<TODO - Layout example>

For text and image creatives,  ```TextView``` and ```ImageView``` will do，but**you must use ```com.core.adnsdk.VideoPlayer``` for video playbacks**。

Also, you need to set up - ```Background``` property for CTA text，**For better Advertising effect and get more revenue, we suggest set this property**。
In our sample App ,[```native_video_cta_border.xml```](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveAdNetwork/app/src/main/res/drawable/native_video_cta_border.xml) we add border lines for ```CTA Text``` and assign```android:background="@drawable/native_video_cta_border"```。

###### Sample code
---
Full sample code :[```ExampleCard.java```](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/ExampleCard.java)

###### Load and show ad
---

Import the following objects
```java
import com.core.adnsdk.AdCardType;
import com.core.adnsdk.AdCardView;
import com.core.adnsdk.AdListener;
import com.core.adnsdk.AdObject;
import com.core.adnsdk.AdView;
import com.core.adnsdk.AdViewType;
import com.core.adnsdk.CardAdRenderer;
import com.core.adnsdk.CardViewBinder;
import com.core.adnsdk.ErrorMessage;
```

1. Create a  ```CardViewBinder``` ，and assign the UI view for each ad creative <TODO -上下交換順序，然後補充是在 onCreate 裡面加入>
    * ```public final Builder loadingId(final int loadingId)```：Assign the view to render loading image
    * ```public final Builder titleId(final int titleId)```：Assign the view to render title 
    * ```public final Builder subTitleId(final int subTitleId)```：Assign the view to render subtitle text
    * ```public final Builder descriptionId(final int descriptionId)```：Assign the view to render description text
    * ```public final Builder videoPlayerId(final int videoPlayerId)```：Assign the view to render video player
    * ```public final Builder iconImageId(final int iconImageId)```：Assign the view to render icon
    * ```public final Builder mainImageId(final int mainImageId)```：Assign the view to render main image
    * ```public final Builder callToActionId(final int callToActionId)```：Assign the view to render CTA text
    * ```public final Builder countDownId(final int countDownId)```：Assign the view to render timer
    
    Example：
    ```java
    // native video layout builder
    CardViewBinder binder = new CardViewBinder.Builder(R.layout.card_ad_item)
        .loadingId(R.id.native_loading_image) 
        .mainImageId(R.id.native_main_image) 
        .titleId(R.id.native_title) 
        .videoPlayerId(R.id.native_video_layout) 
        .iconImageId(R.id.native_icon_image)
        .callToActionId(R.id.native_cta) 
        .countDownId(R.id.native_count_down)
        .build();
    ```
    
2. Create ```CardAdRenderer``` object using a  ```CardViewBinder```

    ```java
    // set layout builder to renderer
    CardAdRenderer adRenderer = new CardAdRenderer(binder);
    ```
    
3. Create ```AdCardView``` Object

    * ```activity```：Activity context
    * ```apikey``` : A unique string 
    * ```placement```：A unique string
    * ```adCardType```: Ad type
    
    **Please confirm apiKey and placement are correct**
    
    Example：
    ```java
    final AdCardType adCardType = AdCardType.CARD_VIDEO;
    mAdCardView = new AdCardView(this, "5630c874cef2370b13942b8f", "placement(card_video)", adCardType);
    ```
    
4. Implement ```AdListener```：

    ```java
    public interface AdListener {
        void onAdLoaded(AdObject adObject); // Complete loading Ad
        void onError(ErrorMessage err); //SDK Error
        void onAdClicked(); //Ad is clicked
        void onAdFinished(); //Ad is clicked and  redirected to landing page
        void onAdReleased(); //Ad Released memory
        boolean onAdWatched(); //Video end. return true if you want to automatically load the next Ad.
        void onAdImpressed(); //Impression counted
    }
    ```
    > We suggest implement AdListenerAdapter. You can implement just the callbacks you need. 
    
5. Test mode
   When test mode is on, SDK will always load test campaigns. **After finishing testing, please turn off test mode。(set to false )**

    ```java
    mAdCardView.setTestMode(true)
    ```
6. Set Render and ViewGroup:
   	Before loading Ad, you have to assign the ViewGroup where the Ad will be displayed and  
   	```java
   	ViewGroup adLayout = (ViewGroup) findViewById(R.id.example_adlayout);
   	mAdCardView.setViewParent(adLayout);
    mAdCardView.setAdRenderer(adRenderer); 
    ```
    **SDK will use default render if no render is assigned**
    
7. Call ```loadAd``` 

    ```java
    mAdCardView.loadAd();
    ```

8. In ```LifeCycle``` functions，call ```AdView's```  ```LifeCycle``` functions accordingly to avoid memory leak.

    ```java
    @Override
    protected void onResume() {
        if (mAdCardView != null) {
            mAdCardView.onResume();
        }
        super.onResume();
    }
      
    @Override
    protected void onPause() {
        if (mAdCardView != null) {
            mAdCardView.onPause();
        }
        super.onPause();
    }
      
    @Override
    protected void onDestroy() {
        if (mAdCardView != null) {
            mAdCardView.onDestroy();
            mAdCardView = null;
        }
        super.onDestroy();
    }
    ```
    
#### 2-2 Native Ad in ListView and RecyclerView 
<p align="center">
<img src="https://github.com/applauseadn/android-sdk-3.0/blob/master/images/Video_Native.png?raw=true" alt="Video_Native" width="216" height="384">
</p>

###### Sample code
---
Full sample code :
[```ExampleListView.java```](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/ExampleListView.java), [```ExampleRecyclerView.java```](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/ExampleRecyclerView.java), We will use ListView as an example to demonstrate

###### Load and show ad
---
```java
import com.core.adnsdk.AdObject;
import com.core.adnsdk.CardAdRenderer;
import com.core.adnsdk.CardViewBinder;
import com.core.adnsdk.ErrorMessage;
import com.core.adnsdk.AdViewType;
import com.core.adnsdk.NativeAdAdapter;
import com.core.adnsdk.AdPoolListener;
```

1. Create ```CardViewBinder``` and ```CardViewBinder```

    Example：
    ```java
    CardViewBinder binder = new CardViewBinder.Builder(R.layout.card_ad_item)
        .loadingId(R.id.native_loading_image)
        .mainImageId(R.id.native_main_image)
        .titleId(R.id.native_title)
        .videoPlayerId(R.id.native_video_layout)
        .iconImageId(R.id.native_icon_image)
        .callToActionId(R.id.native_cta)
        .countDownId(R.id.native_count_down)
        .build();
    ```
2. Create ```CardAdRenderer``` using ```CardViewBinder``` 

    ```java
    CardAdRenderer adRenderer = new CardAdRenderer(binder);
    ```
    
3. Create ```NativeAdAdapter``` object

    ```java
    public NativeAdAdapter(final Activity activity, final ListView listView, final Adapter originalAdapter, final String placement)
    ```
    * ```activity```：Activity context
    * ```listView```：The target list view
    * ```originalAdapter```：The target adapter 
    * ```apikey``` : A unique string
    * ```placement```：A unique string
    * ```adViewType```：Ad type 
    
    **Please make sure apiKey and placement are correct**
    
    Example：
    ```java
    final AdViewType adViewType = AdViewType.CARD_VIDEO;
    mNativeAdAdapter = new NativeAdAdapter(this, listView, originalAdapter, "5630c874cef2370b13942b8f", "placement(list)", adViewType);
    ```

4. Implement ```AdPoolListener```， ```AdPoolListener``` has an extra parameter ```index``` to indicate the Ad position

    ```java
    public interface AdPoolListener {
        void onAdLoaded(int index, AdObject adObject); // Complete loading Ad
        void onError(int index, ErrorMessage err); // SDK error
        void onAdClicked(int index); // Ad is clicked
        void onAdFinished(int index); //Ad is redirected to landing page
        void onAdReleased(int index); //All memory released
        boolean onAdWatched(int index); //Video ended. if you want to load next ad, return true.
        void onAdImpressed(int index); //Impression counted
    }
    ```
    > We suggest implement AdPoolListenerAdapter.

5. Test Mode

    When test mode is on, only test campaigns will be loaded. **Turn off test mode after finishing tests **

    ```java
    mNativeAdAdapter.setTestMode(true)
    ```
6. Set AdRender

    ```java
    mNativeAdAdapter.setAdRenderer(adRenderer, AdViewType.CARD_VIDEO); // for Video type
    ```

7. In ```LifeCycle``` functions，call```AdView LifeCycle``` accordingly to avoid memory leak

    ```java
    @Override
    public void onResume() {
        if (mAdAdapmNativeAdAdapterter != null) {
            mNativeAdAdapter.onResume();
        }
        super.onResume();
    }
    
    @Override
    public void onPause() {
        if (mNativeAdAdapter != null) {
            mNativeAdAdapter.onPause();
        }
        super.onPause();
    }
    
    @Override
    public void onDestroy() {
        if (mNativeAdAdapter != null) {
            mNativeAdAdapter.onDestroy();
            mNativeAdAdapter = null;
        }
        super.onDestroy();
    }
    ```

#### 2-3 Interstitial
<p align="center">
<img src="https://github.com/VMFive/android-sdk-3.0/blob/master/images/Video_Interstitial.png?raw=true" alt="Video_Interstitial" width="216" height="384">
</p>

###### Full Sample Code
---
Full sample code [```MainActivity.java Interstitial fragment```](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/MainActivity.java#L342)

###### Load and show ad
---
1. In ```AndroidManifest.xml```, declare  ```Actitivity ```
  
  
    ```java
    <activity
        android:name="com.core.adnsdk.InterstitialActivity"
        android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
        android:hardwareAccelerated="true"
        android:theme="@style/Theme.Transparent">
    </activity>
    ```
    
    * style/Theme.Transparent
    
    ```java
    <resources>

        <!--
            Base application theme, dependent on API level. This theme is replaced
            by AppBaseTheme from res/values-vXX/styles.xml on newer devices.
        -->
        <style name="AppBaseTheme" parent="android:Theme.Light">
            <!--
                Theme customizations available in newer API levels can go in
                res/values-vXX/styles.xml, while customizations related to
                backward-compatibility can go here.
            -->
        </style>
    
        <!-- Application theme. -->
        <style name="AppTheme" parent="AppBaseTheme">
            <!-- All customizations that are NOT specific to a particular API-level can go here. -->
        </style>
    
        <style name="Theme.Transparent" parent="android:Theme">
            <item name="android:windowIsTranslucent">true</item>
            <item name="android:windowBackground">@android:color/transparent</item>
            <item name="android:windowContentOverlay">@null</item>
            <item name="android:windowNoTitle">true</item>
            <item name="android:windowIsFloating">true</item>
            <item name="android:backgroundDimEnabled">false</item>
        </style>
    
    </resources>
    ```
    
    * Landscape ```Activity```:
  
    ```java
    <activity
        android:name="com.core.adnsdk.FullScreenVideoActivity"
        android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
        android:screenOrientation="sensorLandscape"
        android:hardwareAccelerated="true">
    </activity>
    ```
2. Create ```AdInterstitial```  Object

  
    
    * ```activity```：Activity context
    * ```apikey``` : Unique String
    * ```placement```：Unique String
    * ```adInterstitialType```：AdInterstitialType.INTERSTITIAL_VIDEO
      
    ```java
    mAdInterstitial  = new AdInterstitial(this,
                "5630c874cef2370b13942b8f",
                "placement(interstitial_view)",
                AdInterstitialType.INTERSTITIAL_VIDEO);
    ```

3. Test mode - Turn on test mode when testing.**After finishing tests, turn off test mode**

    ```mAdInterstitial.setTestMode(true); ```

4. Implement ```AdListener()```

    ```java
    public interface AdListener {
        void onAdLoaded(AdObject adObject); // Ad loading complete
        void onError(ErrorMessage err); // SDK error
        void onAdClicked(); //Ad is clicked
        void onAdFinished(); //Ad is finished
        void onAdReleased(); //Ad memory released
        boolean onAdWatched(); //Video ended. Return true if you want to load next Ad
        void onAdImpressed(); //Impression counted
    }
    ```
    > We suggest implement AdListenerAdapter
5. Call loadAd()

    ```mAdInterstitial.loadAd(); ```
    
6. Call showAd in onAdLoaded callback

    ```mAdInterstitial.showAd(); ```

7. Handle interstitial Life Cycle，release memory

    ```java
    @Override
    public void onResume() {
        if (mAdInterstitial != null) {
            mAdInterstitial.onResume();
        }
        super.onResume();
    }
    
    @Override
    public void onPause() {
        if (mAdInterstitial != null) {
            mAdInterstitial.onPause();
        }
        super.onPause();
    }
    
    @Override
    public void onDestroy() {
        if (mAdInterstitial != null) {
            mAdInterstitial.onDestroy();
            mAdInterstitial = null;
        }
        super.onDestroy();
    }
    ```

#### 2-4 Reward Video 
<p align="center">
<img src="https://github.com/applauseadn/android-sdk-3.0/blob/master/images/Video_Reward_Front.png?raw=true" alt="Video_Reward" width="216" height="384">
<img src="https://github.com/applauseadn/android-sdk-3.0/blob/master/images/Video_Reward_Back.png?raw=true" alt="Video_Reward" width="216" height="384">
</p>

###### Sample Code
---
Full Sample code [```MainActivity.java Reward fragment```](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/MainActivity.java#L522)

###### Load and Show Ad
---
1. In```AndroidManifest.xml``` declare ```Actitivity ```
    * Landscape ```Activity```：
  
    ```java
    <activity
        android:name="com.core.adnsdk.RewardActivity"
        android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
        android:screenOrientation="sensorLandscape"
        android:hardwareAccelerated="true">
    </activity>
    ```

2. Create ```mAdReward``` object

    **AdRewardType.REWARD_VIDEO**
    
    * ```activity```：Activity context
    * ```apikey``` : A unique string
    * ```placement```：A unique string
    * ```adRewardType```：AdRewardType.REWARD_VIDEO
    
    ```java
   mAdReward = new AdReward(
                    getActivity(),
                    "5630c874cef2370b13942b8f",
                    "placement(reward_video)",
                    AdRewardType.REWARD_VIDEO);
    ```

3. Test Mode - Turn on when testing，**After finishing testing, please turn off test mode.**

    ```mAdReward.setTestMode(true); ```

4. Implement ```AdListener()```

    ```java
    public interface AdRewardListener {
        void onAdLoaded(AdObject adObject); // Ad is loaded
        void onError(ErrorMessage err); // SDK error
        void onAdClicked(); //Ad is clicked
        void onAdFinished(); //Ad is redirected to landing page
        void onAdReleased(); //Memory rleased
        boolean onAdWatched(); //Video ended. If you want to load next ad, return true.
        void onAdImpressed(); //Impression counted
        String onAdRewarded(AdReward.RewardInfo rewardInfo); //Video end, give the reward here.
        void onAdReplayed(); //Video is replayed
        void onAdClosed(); //Video is closed
    }
    ```
    > We suggest implement AdRewardListenerAdapter

5. Call loadAd()，SDK will call ```onAdLoaded``` when the ad is loaded.

    ```mAdReward.loadAd(); ```
    
6. Call showAd() in onAdLoaded()

    ```mAdReward.showAd(); ```
 
    ```String onAdRewarded(AdReward.RewardInfo rewardInfo)```
  
  > You can use onAdRewarded to interact with your backend and give rewards.
   
7. Handle Life Cycle，and release memory

    ```java
    @Override
    public void onResume() {
        if (mAdReward != null) {
            mAdReward.onResume();
        }
        super.onResume();
    }
    
    @Override
    public void onPause() {
        if (mAdReward != null) {
            mAdReward.onPause();
        }
        super.onPause();
    }
    
    @Override
    public void onDestroy() {
        if (mAdReward != null) {
            mAdReward.onDestroy();
            mAdReward = null;
        }
        super.onDestroy();
    }
    ```