# 02｜草圖與幾何約束

![草圖約束流程](../assets/sketch-constraint-flow.png)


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
