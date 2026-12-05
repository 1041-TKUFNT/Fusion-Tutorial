# 07｜常見問題與除錯

[上一章：綜合實作](06-capstone-project.md)｜[回到課程首頁](../README.md)

## 草圖無法拉伸

- 開啟 Show Profile，確認封閉區域有著色。
- 放大端點，檢查微小縫隙或重疊線。
- 使用 Sketch Doctor 或 Trim 清理輪廓。
- 確認 Construction 線沒有被當成外框。

## 草圖顯示 Over-Constrained

找出紅色尺寸或約束。常見原因是水平線已套 Horizontal，又用尺寸限制同一方向；或圓心已 Coincident，仍重複標註位置。刪除最晚加入且重複的條件。

## Timeline 出現黃色或紅色警告

1. 從最早的警告開始修正。
2. 右鍵該特徵，選 Review Warning。
3. Edit Feature 後重新選擇遺失的面或邊。
4. 優先參照草圖、原點與 Construction Plane，減少直接參照容易改變的邊。

## Join、Cut 沒有效果

確認切割工具和目標 Body 實際相交，並檢查 Operation 與 Objects to Cut。若 Browser 中有多個 Body，也要確認選對目標。

## 圓角失敗

圓角半徑可能大於附近幾何容許範圍。先用較小半徑測試，或將圓角移到 Timeline 後方。一次選太多邊時，可分成數個 Fillet 特徵。

## Joint 方向錯誤

在 Joint 對話框使用 Flip 與 Angle 調整方向。若旋轉軸錯誤，重新選擇圓柱中心或建立 Joint Origin。

## STL 尺寸錯誤

STL 本身不保存單位。Fusion 輸出與切片軟體匯入都選 mm。若尺寸差 25.4 倍，檢查 inch/mm 轉換。

## 模型變慢

- 暫時關閉不需要的 Component。
- 減少過密的 Mesh 與過高的陣列數量。
- 先抑制複雜 Fillet，再修改主要參數。
- 將大型組合拆分為多個可管理的元件。

## 版本救援

Fusion 會保留雲端版本。若修改導致模型無法修復，可從 Data Panel 的版本歷史開啟先前版本，再另存為新設計。重要里程碑應手動儲存並填寫版本說明。

## 尋找官方說明

- [Fusion Help 官方文件](https://help.autodesk.com/view/fusion360/ENU/)
- [Autodesk Fusion 社群](https://forums.autodesk.com/t5/fusion-360/ct-p/1234)
- 在 Fusion 中按 S，直接搜尋指令名稱

## 回報問題時請附上

Fusion 版本、作業系統、錯誤畫面、發生問題的 Timeline 步驟，以及可重現問題的最小檔案或操作流程。
