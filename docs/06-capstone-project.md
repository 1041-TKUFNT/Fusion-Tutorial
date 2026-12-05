# 06｜綜合實作：參數化 L 型馬達支架

![L 型馬達支架尺寸與分解示意](../assets/motor-bracket-dimensions.png)


[上一章：工程圖與輸出](05-drawing-export.md)｜[回到首頁](../README.md)｜[下一章：常見問題](07-troubleshooting.md)


本專題會完成一個可調整尺寸的 L 型支架。開始前可下載 [示範參數表](../examples/motor-bracket-parameters.csv) 與 [專題檢查清單](../examples/project-checklist.md)。


## 設計需求


- 底板 80 × 40 mm
- 立板高度 50 mm
- 板厚 4 mm
- 內側轉角 4 mm
- 底板四個 M4 通孔，孔徑 4.5 mm
- 立板中央一個馬達軸孔，孔徑 22 mm
- 軸孔左右各一個 M3 安裝孔，孔徑 3.4 mm、中心距 31 mm


## 第一步：建立參數


到 **Modify → Change Parameters**，依示範 CSV 建立 plateWidth、plateDepth、wallHeight、thickness、insideRadius、baseHoleDia、shaftHoleDia、motorHoleDia、motorHoleSpacing。


## 第二步：建立 L 型主體


1. 建立 Component，命名為 Motor Bracket。
2. 在 XZ 平面建立草圖。
3. 用線段畫出 L 型剖面，水平長度 plateDepth、垂直高度 wallHeight、厚度 thickness。
