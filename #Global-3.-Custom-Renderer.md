您可以直接使用預設的的Renderer，或者選用Custom Renderer來得到更多的操控。以客製化 Card 廣告格式為例，使用者可以修改 [CustomCardAdRenderer.java](https://github.com/VMFive/android-sdk-3.0/tree/master/VMFiveAdNetwork/app/src/main/java/com/core/vmfiveadnetwork/renderer/CustomCardAdRenderer.java) 並將此 renderer 傳入
  
  使用者可以客製化 renderer，例如動態創建廣告格式，或是顯示動畫等
  
  1. 關閉全屏播放選項
  ```java
  videoLayout.setExpandEnabled(false);
  ```

  2. 關閉倒數計時選項
  ```java
  videoLayout.setCountDownEnabled(false);
  ```