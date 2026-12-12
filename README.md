# 好野人行銷網 · 多頁網站練習

[瀏覽示範](https://tboydar.github.io/web15/) · [比較單頁版本 web14](https://github.com/tboydar/web14)

這個 Bootstrap 4.1 範例將行銷首頁延伸為多頁網站。除了導覽列與價格表，還可比較影片、社群分享、嵌入地圖與一般地圖連結的呈現方式。

| 頁面 | 練習重點 |
| --- | --- |
| [首頁](index.html) | 輪播、頁內導覽、方案比較、LINE 與 Facebook 分享 |
| [產品新聞](product.html) | 麵包屑導覽、YouTube 影片與留言區 |
| [嵌入地圖](embed-map.html) | 以 `iframe` 在頁面內載入 Google 地圖 |
| [地圖連結](static-map.html) | 保留原有網址，點擊後才在 Google 地圖開啟地點 |

## 本機預覽

保留 [images/](images/) 與四個 HTML 檔的相對位置，直接用瀏覽器開啟 `index.html`。切換至產品頁後，再從導覽列返回首頁價格區塊，即可檢查跨頁連結。登入、註冊與購買按鈕僅示範版面。

外部 CDN、分析工具、社群外掛、影片與地圖會連線到第三方服務。沿用版型前，請確認是否需要這些功能，並檢查分享網址、追蹤設定與地點是否適合公開。地圖連結不需要在 HTML 填入 API 金鑰。
