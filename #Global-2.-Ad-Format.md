支援廣告格式:

- [2-1 卡片型原生影音廣告](#2-1-卡片型原生影音廣告)
 - [2-2 ListView/RecyclerView 型原生影音廣告](#2-2-listviewrecyclerview-型原生影片廣告)
 - [2-3 影音插頁廣告(Interstitial)](#2-3-影音插頁廣告interstitial)
 - [2-4 獎勵型廣告(Reward)](#2-4-獎勵型廣告reward)

#### 2-1 卡片型原生影音廣告
<p align="center">
<img src="https://github.com/applauseadn/android-sdk-3.0/blob/master/images/Video_Card.png?raw=true" alt="Video_Card" width="216" height="384">
</p>

###### Layout
------
您可以直接套用範例專案中的 [```card_ad_item.xml```](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/res/layout/card_ad_item.xml) ，但是為了使用者體驗以及廣告成效，**強烈建議您根據 app 排版自行設計適合的廣告排版**。
<TODO - Layout example>

文字和圖片等素材使用標準的 ```TextView``` 和 ```ImageView``` 呈現即可，但**用來播放影音廣告的元件請務必使用 ```com.core.adnsdk.VideoPlayer```**。

另外需要注意的是 -  CTA 文字需要設定 ```Background``` 屬性，**好提高廣告成效並取得更佳的分潤請務必使用**。
例如我們的範例 App 就在 [```native_video_cta_border.xml```](https://github.com/VMFive/android-sdk-3.0/blob/master/VMFiveAdNetwork/app/src/main/res/drawable/native_video_cta_border.xml) 為 ```CTA Text``` 加上了邊框且指定 ```android:background="@drawable/native_video_cta_border"```。

###### 完整代碼演示
---
開始撰寫代碼之前，需要先引入以下的物件，完整的程式碼請參考 [```ExampleCard.java```](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/ExampleCard.java)

###### 載入並且展示廣告
---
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

1. 創建 ```CardViewBinder``` ，透過 ```CardViewBinder``` 指定廣告素材和 UI 元件的關係 <TODO -上下交換順序，然後補充是在 onCreate 裡面加入>
    * ```public final Builder loadingId(final int loadingId)```：綁定 Loading image 與 UI 元件
    * ```public final Builder titleId(final int titleId)```：綁定標題文字與 UI 元件
    * ```public final Builder subTitleId(final int subTitleId)```：綁定副標題文字與 UI 元件
    * ```public final Builder descriptionId(final int descriptionId)```：綁定描述文字與 UI 元件
    * ```public final Builder videoPlayerId(final int videoPlayerId)```：綁定影片與 Video Player
    * ```public final Builder iconImageId(final int iconImageId)```：綁定圖示與 UI 元件
    * ```public final Builder mainImageId(final int mainImageId)```：綁定圖片與 UI 元件
    * ```public final Builder callToActionId(final int callToActionId)```：綁定 CTA 文字與 UI 元件
    * ```public final Builder countDownId(final int countDownId)```：綁定倒數計時與 UI 元件
    
    範例：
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
    
2. 創建 ```CardAdRenderer``` 物件，利用上一步的 ```CardViewBinder```

    ```java
    // set layout builder to renderer
    CardAdRenderer adRenderer = new CardAdRenderer(binder);
    ```
    
3. 創建 ```AdCardView``` 物件

    * ```activity```：Activity context
    * ```apikey``` : 後台產生的獨特字串,用來請求廣告
    * ```placement```：按照placement命名規則產生的字串
    * ```adCardType```: 廣告類型,如AdCardType.CARD_VIDEO
    
    **apikey和placement請務必填入正確的值,否則無法載入廣告**
    
    範例：
    ```java
    final AdCardType adCardType = AdCardType.CARD_VIDEO;
    mAdCardView = new AdCardView(this, "5630c874cef2370b13942b8f", "placement(card_video)", adCardType);
    ```
    
4. 設定並且實作 ```AdListener```：

    ```java
    public interface AdListener {
        void onAdLoaded(AdObject adObject); // 廣告完成載入
        void onError(ErrorMessage err); // SDK出現錯誤
        void onAdClicked(); //廣告被點擊
        void onAdFinished(); //廣告點擊完成跳轉後
        void onAdReleased(); //廣告完成卸載並且釋放所有資源
        boolean onAdWatched(); //影片播放完畢,要自動載入下一檔廣告請回傳true,否則回傳false
        void onAdImpressed(); //廣告曝光
    }
    ```
    > 建議使用 AdListenerAdapter, 可以只實作一部份的 event callbacks
    
5. 設定測試模式
    當打開測試模式的時候，SDK 會接受到測試用的廣告。測試廣告並沒有分潤，因此**測試完成後 App 上線前請一定要關閉測試模式。(設成 false )**

    ```java
    mAdCardView.setTestMode(true)
    ```
6. 設定Render與ViewGroup:
   	在載入廣告之前,必須先指定Render以及要插入廣告的ViewGroup
   	```java
   	ViewGroup adLayout = (ViewGroup) findViewById(R.id.example_adlayout);
   	mAdCardView.setViewParent(adLayout);
    mAdCardView.setAdRenderer(adRenderer); 
    ```
    **如果沒有指定Render,則會使用SDK預設的廣告Layout**
    
7. 呼叫 ```loadAd``` 載入廣告

    ```java
    mAdCardView.loadAd();
    ```

8. 在 ```LifeCycle``` 的函式中，呼叫對應的 ```AdView``` 的 ```LifeCycle``` 方法避免內存洩漏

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
    
#### 2-2 ListView/RecyclerView 型原生影片廣告
<p align="center">
<img src="https://github.com/applauseadn/android-sdk-3.0/blob/master/images/Video_Native.png?raw=true" alt="Video_Native" width="216" height="384">
</p>

###### 完整代碼演示
---
開始撰寫代碼之前，需要先引入以下的物件，完整的程式碼請參考 [```ExampleListView.java```](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/ExampleListView.java), [```ExampleRecyclerView.java```](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/ExampleRecyclerView.java), 以下舉 ListView 例子說明

###### 載入並且展示廣告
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

1. 新增一個 ```CardViewBinder``` 物件，將 ```Layout``` 裡的 UI 元件 id 透過 ```CardViewBinder``` 與綁定廣告素材的關聯與規則

    範例：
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
2. 建立一個 ```CardAdRenderer```，並且將定義好素材與排版關聯的 ```CardViewBinder``` 傳入

    ```java
    CardAdRenderer adRenderer = new CardAdRenderer(binder);
    ```
    
3. 建立一個 ```NativeAdAdapter``` 物件

    傳入 ```Activity``` ，要插入原生廣告的 ```ListView``` 和 ```Adapter``` ，以及一個任意的字串。這個字串會在後台顯示作為廣告版位的 TAG；當在很多不同的版位插入廣告的時候，就可以利用版位的 TAG 觀察與分析各個版位的廣告收益。

    ```java
    public NativeAdAdapter(final Activity activity, final ListView listView, final Adapter originalAdapter, final String placement)
    ```
    * ```activity```：Activity context
    * ```listView```：要插入原生廣告的 ListView
    * ```originalAdapter```：要插入原生廣告的 adapter
    * ```apikey``` : 一個用來請求廣告的獨特字串
    * ```placement```：依照placement命名規則產生的字串
    * ```adViewType```：廣告類型,如AdViewType.CARD_VIDEO
    
    **apikey和placement請務必填入正確的值,否則無法載入廣告**
    
    範例：
    ```java
    final AdViewType adViewType = AdViewType.CARD_VIDEO;
    mNativeAdAdapter = new NativeAdAdapter(this, listView, originalAdapter, "5630c874cef2370b13942b8f", "placement(list)", adViewType);
    ```

4. 設定與實作 ```AdPoolListener```， ```AdPoolListener``` 的事件會多帶一個 ```index``` 參數表示插入廣告的位置

    ```java
    public interface AdPoolListener {
        void onAdLoaded(int index, AdObject adObject); // 廣告完成載入
        void onError(int index, ErrorMessage err); // SDK出現錯誤
        void onAdClicked(int index); //廣告被點擊
        void onAdFinished(int index); //廣告點擊完成跳轉後
        void onAdReleased(int index); //廣告完成卸載並且釋放所有資源
        boolean onAdWatched(int index); //影片播放完畢,要自動載入下一檔廣告請回傳true
        void onAdImpressed(int index); //廣告曝光
    }
    ```
    > 建議使用 AdPoolListenerAdapter, 可以只實作一部份的 event callbacks

5. 設定測試模式
    當打開測試模式的時候，SDK 會接受到測試用的廣告。測試廣告並沒有分潤，因此**測試完成後 App 上線前請一定要關閉測試模式。(設成 false )**

    ```java
    mNativeAdAdapter.setTestMode(true)
    ```
6. 設定AdRender
    指定Render,如果沒有指定的話會使用SDK預設的廣告Layout 
    ```java
    mNativeAdAdapter.setAdRenderer(adRenderer, AdViewType.CARD_VIDEO); // for Video type
    ```

7. 在 ```LifeCycle``` 的函式中，呼叫對應的 ```AdView``` 的 ```LifeCycle``` 方法避免內存洩漏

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

#### 2-3 影音插頁廣告(Interstitial)
<p align="center">
<img src="https://github.com/VMFive/android-sdk-3.0/blob/master/images/Video_Interstitial.png?raw=true" alt="Video_Interstitial" width="216" height="384">
</p>

###### 完整代碼演示
---
完整的程式碼請參考 [```MainActivity.java Interstitial fragment```](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/MainActivity.java#L342)

###### 載入並且展示廣告
---
1. 在開始撰寫程式碼之前,請先在 ```AndroidManifest.xml``` 中宣告插頁廣告的 ```Actitivity ```
    * 直屏的 ```Activity```：
  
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
    
    * 轉橫屏全螢幕播放的 ```Activity```:
  
    ```java
    <activity
        android:name="com.core.adnsdk.FullScreenVideoActivity"
        android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
        android:screenOrientation="sensorLandscape"
        android:hardwareAccelerated="true">
    </activity>
    ```
2. 創建 ```AdInterstitial``` 物件，需要傳入四個參數: Context,placement字串,apikey字串以及指定廣告類型為

    ```AdInterstitialType.INTERSTITIAL_VIDEO ```
    
    * ```activity```：Activity context
    * ```apikey``` : 一個用來請求廣告的獨特字串
    * ```placement```：依照placement命名規則產生的字串
    * ```adInterstitialType```：廣告類型,如AdInterstitialType.INTERSTITIAL_VIDEO
      
    ```java
    mAdInterstitial  = new AdInterstitial(this,
                "5630c874cef2370b13942b8f",
                "placement(interstitial_view)",
                AdInterstitialType.INTERSTITIAL_VIDEO);
    ```

3. 設定測試模式 - 在測試時請開啟測試模式，**測試完成上線前請務必設定成 false 關閉測試模式以免無法取得分潤.**

    ```mAdInterstitial.setTestMode(true); ```

4. 實作 ```AdListener()```，各個 ```callback``` 的定義如下：

    ```java
    public interface AdListener {
        void onAdLoaded(AdObject adObject); // 廣告完成載入
        void onError(ErrorMessage err); // SDK 出現錯誤
        void onAdClicked(); //廣告被點擊
        void onAdFinished(); //廣告點擊完成跳轉後
        void onAdReleased(); //廣告完成卸載並且釋放所有資源
        boolean onAdWatched(); //影片播放完畢，要自動載入下一檔廣告請回傳 true，否則回傳 false
        void onAdImpressed(); //廣告曝光
    }
    ```
    > 建議使用 AdListenerAdapter, 可以只實作一部份的 event callbacks

5. 載入廣告，載入完成後 SDK 會呼叫 ```onAdLoaded```

    ```mAdInterstitial.loadAd(); ```
    
6. 確定廣告已經載入完成後(可用 ```onAdLoaded``` 追蹤)後，展示廣告

    ```mAdInterstitial.showAd(); ```

7. 處理插頁廣告的 Life Cycle，釋放資源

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

#### 2-4 獎勵型廣告(Reward)
<p align="center">
<img src="https://github.com/VMFive/android-sdk-3.0/blob/master/images/Video_Reward_Front.png?raw=true" alt="Video_Reward" width="216" height="384">
<img src="https://github.com/applauseadn/android-sdk-3.0/blob/master/images/Video_Reward_Back.png?raw=true" alt="Video_Reward" width="216" height="384">
</p>

###### 完整代碼演示
---
完整的程式碼請參考 [```MainActivity.java Reward fragment```](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/MainActivity.java#L522)

###### 載入並且展示廣告
---
1. 在開始撰寫程式碼之前,請先在 ```AndroidManifest.xml``` 中宣告獎勵廣告的 ```Actitivity ```
    * 橫屏的 ```Activity```：
  
    ```java
    <activity
        android:name="com.core.adnsdk.RewardActivity"
        android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
        android:screenOrientation="sensorLandscape"
        android:hardwareAccelerated="true">
    </activity>
    ```

2. 創建 ```mAdReward``` 物件，需要傳入四個參數: Context, 一個apikey字串 ,一個placement字串以及指定廣告類型為

    **AdRewardType.REWARD_VIDEO**
    
    * ```activity```：Activity context
    * ```apikey``` : 一個用來請求廣告的獨特字串
    * ```placement```：依照placement命名規則產生的字串
    * ```adRewardType```：廣告類型,如AdRewardType.REWARD_VIDEO
    
    ```java
   mAdReward = new AdReward(
                    getActivity(),
                    "5630c874cef2370b13942b8f",
                    "placement(reward_video)",
                    AdRewardType.REWARD_VIDEO);
    ```

3. 設定測試模式 - 在測試時請開啟測試模式，**測試完成上線前請務必設定成 false 關閉測試模式以免無法取得分潤.**

    ```mAdReward.setTestMode(true); ```

4. 實作 ```AdListener()```，各個 ```callback``` 的定義如下：

    獎勵型廣告可透過 onAdRewarded, onAdReplayed, onAdClosed callbacks 知道獎勵結果, 被重新播放, 或是關閉
    ```java
    public interface AdRewardListener {
        void onAdLoaded(AdObject adObject); // 廣告完成載入
        void onError(ErrorMessage err); // SDK 出現錯誤
        void onAdClicked(); //廣告被點擊
        void onAdFinished(); //廣告點擊完成跳轉後
        void onAdReleased(); //廣告完成卸載並且釋放所有資源
        boolean onAdWatched(); //影片播放完畢，要自動載入下一檔廣告請回傳 true，否則回傳 false
        void onAdImpressed(); //廣告曝光
        String onAdRewarded(AdReward.RewardInfo rewardInfo); //獎勵廣告
        void onAdReplayed(); //重新播放
        void onAdClosed(); //廣告被關閉
    }
    ```
    > 建議使用 AdRewardListenerAdapter, 可以只實作一部份的 event callbacks

5. 載入廣告，載入完成後 SDK 會呼叫 ```onAdLoaded```

    ```mAdReward.loadAd(); ```
    
6. 確定廣告已經載入完成後(可用 ```onAdLoaded``` 追蹤)後，展示廣告

    ```mAdReward.showAd(); ```
  廣告播放結束後會利用
    ```String onAdRewarded(AdReward.RewardInfo rewardInfo)```
  告知 
  > 使用者可透過 onAdRewarded callback 回傳值, 回傳給其後端相關的訊息
   
7. 處理獎勵廣告的 Life Cycle，釋放資源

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