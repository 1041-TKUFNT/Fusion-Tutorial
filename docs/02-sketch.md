# 02｜草圖與幾何約束

[上一章：安裝與介面](01-getting-started.md)｜[回到首頁](../README.md)｜[下一章：3D 實體建模](03-solid-modeling.md)

## 核心觀念

草圖是多數 3D 特徵的起點。穩定的草圖需要「尺寸」與「幾何約束」共同定義。線條由藍色變成黑色，代表位置與大小都已完全約束。

## 建立草圖

1. 選 **Create Sketch**。
2. 選擇 XY、XZ 或 YZ 平面。
3. 用 Line、Rectangle、Circle 建立封閉輪廓。
4. 使用 Sketch Dimension 輸入尺寸。
5. 加入幾何約束後按 **Finish Sketch**。

## 常用約束

| 約束 | 用途 |
| --- | --- |
| Horizontal/Vertical | 讓線保持水平或垂直 |
| Coincident | 讓點落在線、圓或另一個點上 |
| Parallel / Perpendicular | 平行／垂直關係 |
| Tangent | 直線與圓弧平滑相切 |
| Equal | 多個幾何具有相同長度或半徑 |
| Symmetry | 以中心線保持對稱 |
| Fix/UnFix | 固定幾何，僅在必要時使用 |

## 練習：帶兩孔的底板

建立 80 × 40 mm 的矩形底板草圖，兩個孔直徑 5 mm，孔中心距左右邊各 10 mm，並位於高度中線。

1. 在 XY 平面建立 **Center Rectangle**，中心點放在原點。
2. 標註寬 80 mm、高 40 mm。
3. 畫一條水平 Construction 中心線。
4. 建立兩個直徑 5 mm 的圓。
5. 讓兩圓心 Coincident 到中心線。
6. 標註左右孔中心到最近邊各 10 mm。
7. 確認所有幾何變成黑色。

## 使用者參數

到 **Modify → Change Parameters** 新增：

| 名稱 | 運算式 | 說明 |
| --- | --- | --- |
| plateWidth | 80 mm | 底板寬度 |
| plateHeight | 40 mm | 底板高度 |
| holeDia | 5 mm | 安裝孔直徑 |
| edgeOffset | 10 mm | 孔中心離邊距離 |

回到草圖，以參數名稱取代固定數字。日後只要修改參數，整個設計會一起更新。

## 常見錯誤

- **輪廓無法拉伸**：通常有未封閉的小縫。放大檢查端點，使用 Coincident 或 Trim。
- **過度約束**：同一自由度被尺寸與約束重複控制。刪除重複條件。
- **投影線變紫色**：這是 Project 產生的關聯幾何，原始邊改變時投影會更新。

## 完成檢查

- [ ] 草圖輪廓封閉
- [ ] 原點或中心線被正確使用
- [ ] 主要尺寸使用參數
- [ ] 草圖幾何全部為黑色
