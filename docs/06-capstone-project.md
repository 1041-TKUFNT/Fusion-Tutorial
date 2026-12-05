# 06｜綜合實作：參數化 L 型馬達支架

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
4. 加入內側圓角 insideRadius。
5. 將剖面沿 Y 方向對稱拉伸 plateWidth。
6. Operation 選 New Body。

## 第三步：底板安裝孔

1. 在底板上表面建立草圖。
2. Project 底板外框。
3. 建立一個孔中心點，距兩側邊各 8 mm。
4. 使用 Rectangular Pattern 建立四個點。
5. 結束草圖，使用 Hole 建立直徑 baseHoleDia 的 Through All 通孔。

## 第四步：馬達安裝孔

1. 在立板外側面建立草圖。
2. 畫水平與垂直 Construction 中心線。
3. 在中心建立直徑 shaftHoleDia 的圓。
4. 建立左右兩個直徑 motorHoleDia 的圓。
5. 兩小孔使用 Symmetry，中心距設為 motorHoleSpacing。
6. Finish Sketch 後以 Extrude Cut、Through All 切除。

## 第五步：加強與收尾

1. 在底板與立板兩側加入三角形肋板，可使用 Rib 指令。
2. 外側銳邊加入 1 mm Fillet。
3. 將 Timeline 特徵重新命名。
4. 修改 plateWidth 與 motorHoleSpacing，確認模型可正常更新。
5. 使用 Inspect → Section Analysis 檢查內角與孔洞。

## 第六步：輸出

1. 建立正面、俯視、右視與等角工程圖。
2. 標註總尺寸、孔徑、孔距與板厚。
3. 輸出 STEP 供加工交換。
4. 輸出 3MF 或 STL 供 3D 列印。

## 驗收挑戰

將 plateWidth 從 80 mm 改成 100 mm、motorHoleSpacing 從 31 mm 改成 35 mm。若模型、孔位與工程圖都能正確更新，代表參數化關係建立成功。
