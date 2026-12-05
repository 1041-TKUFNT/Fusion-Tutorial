# 05｜工程圖與檔案輸出

[上一章：元件與組合](04-components-assembly.md)｜[回到首頁](../README.md)｜[下一章：綜合實作](06-capstone-project.md)

## 建立工程圖

1. 儲存模型。
2. 選 **File → New Drawing → From Design**。
3. 選擇要輸出的元件、ISO 或 ASME 標準、紙張尺寸與單位。
4. 放置 Base View，再用 Projected View 建立上視、側視與等角視圖。
5. 使用 Dimension、Center Mark、Hole and Thread Note 補上製造資訊。
6. 在 Title Block 填寫零件名稱、版本、材質與比例。

工程圖應標註製造需要的尺寸，避免重複標註。孔徑、孔距、總長寬高與關鍵公差要清楚。

## 常見輸出格式

| 格式 | 適用情境 | 操作方式 |
| --- | --- | --- |
| F3D | 保留 Fusion 歷史與參數 | File → Export |
| STEP | 跨 CAD 軟體交換 3D 實體 | File → Export |
| STL / 3MF | 3D 列印網格 | Component 右鍵 → Save as Mesh |
| DXF | 雷射切割、CNC 2D 輪廓 | Sketch 右鍵 → Save as DXF |
| PDF | 分享工程圖 | Drawing 工作區輸出 PDF |

## 3D 列印輸出設定

1. 在 Browser 選正確 Component 或 Body。
2. 按右鍵選 **Save as Mesh**。
3. Format 建議優先 3MF，需要相容性時選 STL Binary。
4. Unit 選 Millimeter。
5. Refinement 先選 Medium，圓弧品質不足再提高。
6. 匯入切片軟體後確認尺寸與方向。

STL 不保存單位資訊。若模型在切片軟體中放大或縮小 25.4 倍，通常是 mm 與 inch 設定不一致。

## DXF 輸出注意事項

建立專門的乾淨草圖，將切割輪廓 Project 進來。輸出前確認只有需要的線段、輪廓封閉且沒有重疊線。

## 分享設計

Fusion 檔案使用雲端版本管理。重要里程碑可在版本說明中記錄修改內容。對外分享前，另存 STEP 與 PDF，讓沒有 Fusion 的人也能檢視。

## 完成檢查

- [ ] 工程圖包含必要視圖與尺寸
- [ ] 輸出前選到正確 Component
- [ ] STL/3MF 單位為 mm
- [ ] DXF 輪廓封閉且無重疊線
- [ ] 切片軟體中已再次核對尺寸
