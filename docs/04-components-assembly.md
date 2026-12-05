# 04｜元件與組合

[上一章：3D 實體建模](03-solid-modeling.md)｜[回到首頁](../README.md)｜[下一章：工程圖與輸出](05-drawing-export.md)

## 先建立 Component

多零件設計應先建立 Component，再在元件內建立草圖與 Body。這樣每個零件都有自己的原點、名稱與運動關係。

1. 在 Browser 最上層按右鍵，選 **New Component**。
2. 命名為「Base」「Arm」等有意義的名稱。
3. 確認要編輯的元件右側圓點已啟用。
4. 在該元件內建立草圖與實體。

已有 Body 時，可按右鍵選 **Create Components from Bodies**。

## Ground 固定基準

組合前先選不應移動的底座元件，按右鍵選 **Ground**。底座旁會出現圖釘圖示。

## Joint 類型

| Joint | 自由度 | 用途 |
| --- | --- | --- |
| Rigid | 無 | 固定連接的零件 |
| Revolute | 旋轉 1 軸 | 鉸鏈、輪軸 |
| Slider | 平移 1 軸 | 滑軌、活塞 |
| Cylindrical | 旋轉 + 平移 | 圓柱套筒 |
| Pin-Slot | 旋轉 + 槽內平移 | 曲柄機構 |
| Planar | 平面內移動 | 平面滑動 |
| Ball | 多軸旋轉 | 球接頭 |

## Joint 與 As-Built Joint

- **Joint**：將尚未就位的元件抓到正確位置並建立關係。
- **As-Built Joint**：元件已在正確位置時，只建立運動關係。

## 練習：簡單鉸鏈

1. 建立 Base 與 Lid 兩個 Component。
2. Ground Base。
3. 使用 Joint 選兩零件的圓柱中心。
4. Joint Type 選 Revolute。
5. 設定角度 Limits，例如 0° 到 110°。
6. 拖曳 Lid 測試運動。
7. 使用 Drive Joint 播放完整行程，檢查干涉。

## 組合檢查

使用 **Inspect → Interference** 檢查零件重疊。對有行程的機構，應在極限位置各檢查一次。

## 完成檢查

- [ ] 每個可移動零件都是 Component
- [ ] 底座已 Ground
- [ ] Joint 原點與方向正確
- [ ] 已設定合理的運動 Limits
- [ ] 運動過程沒有干涉
