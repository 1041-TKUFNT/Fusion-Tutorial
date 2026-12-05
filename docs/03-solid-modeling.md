# 03｜3D 實體建模

[上一章：草圖與約束](02-sketch.md)｜[回到首頁](../README.md)｜[下一章：元件與組合](04-components-assembly.md)

## 從草圖建立實體

### Extrude 拉伸

選封閉輪廓後按 E。Operation 可選 New Body、Join、Cut 或 Intersect。拉伸距離建議輸入參數名稱。

### Revolve 旋轉

適合軸對稱零件，例如輪子、滑輪或旋鈕。草圖需要一條封閉剖面與一條旋轉軸，剖面不可跨越旋轉軸。

### Hole 孔

Hole 比直接拉伸切除更能表達加工意圖。可設定簡單孔、沉頭孔、埋頭孔與螺紋孔。

## 修改特徵

| 功能 | 用途 | 建議 |
| --- | --- | --- |
| Fillet | 圓角 | 先完成主要形狀，再加入圓角 |
| Chamfer | 倒角 | 適合去除銳邊或導入螺絲 |
| Shell | 挖殼 | 選擇要開口的面並設定壁厚 |
| Draft | 拔模斜度 | 射出成型或脫模設計 |
| Pattern | 陣列 | 重複孔、齒或散熱片 |
| Mirror | 鏡射 | 對稱零件只建一半 |

## 練習：參數化盒體

1. 建立 60 × 40 mm 的中心矩形。
2. 拉伸 25 mm，Operation 選 New Body。
3. 使用 Shell，移除頂面，壁厚 2 mm。
4. 外側垂直邊加入 3 mm Fillet。
5. 在底面建立四個直徑 3.2 mm 的孔，使用 Rectangular Pattern 排列。
6. 修改長、寬、高參數，確認殼厚與孔位仍合理。

## 良好建模順序

1. 建立控制整體形狀的主草圖。
2. 建立主要實體體積。
3. 加入孔洞、凹槽與重複特徵。
4. 最後加入圓角與倒角。
5. 將每個特徵重新命名，例如「底板拉伸」「M3 安裝孔」。

## Body 與 Component

Body 是幾何實體。Component 具備自己的原點、Body、草圖與組合關係。單一零件可先用 Body，需要移動、組合或輸出 BOM 時應使用 Component。

## 完成檢查

- [ ] 正確選擇 Join、Cut 或 New Body
- [ ] 主要尺寸來自參數
- [ ] 圓角位於 Timeline 後段
- [ ] Timeline 無黃色或紅色警告
