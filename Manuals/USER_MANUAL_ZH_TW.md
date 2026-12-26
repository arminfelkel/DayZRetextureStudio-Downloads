# DayZ Suite — 使用者指南與手冊
**0.9.9.9.85 Alpha · 2026 年 12 月 26 日。** 獨立非官方社群工具。Windows .85 需要獨立編譯與驗證。

## 快速開始
- 在 Home 點選 Rescan，掃描已安裝的 DayZ 和 Workshop 模組。只使用獲得授權的素材。在 Linux/Bazzite 解壓縮原始碼、進入 dayz-dev distrobox，執行下方編譯指令。
- 在上方切換 Retexture Studio、Item Studio 或 Vehicle Studio。資源庫共用；工作室工具在右側面板，可浮動或停駐。
- Collection Wizard → Mod setup（模組設定）：新增或開啟 .dzcollection，設定模組識別碼、名稱、作者、版本、類別名稱前綴、匯出位置與效能設定。儲存專案。
- Collections（套裝）：選擇 Retexture、Item configuration 或 Vehicles，匯入已儲存的套裝或選取組合，使用右側對應工具。
- Export settings（匯出設定）集中所有匯出、經濟、載具、發佈與簽章選項。Review & export（檢查與匯出）修正警告、確認匯出已儲存版本，再匯出模組。務必在遊戲內測試。

## Retexture Studio
選擇模型、原始類別與材質插槽，匯入圖樣或顏色，調整比例、旋轉、不透明度及細節。使用遮罩保護拉鍊、背帶等元件。Collections → Retexture → Tools 複製組合，於 Set settings 更換圖樣並以 Add / save variant 儲存。Gameplay 調整支援的遊戲屬性。Configure in Item Studio 將外觀連結至已驗證的生成類別。

## Item Studio
選擇容器與相容物品。在 Edit slots → New slot / icon 選擇單一物品、相容群組或原生插槽。群組包含藥錠、藥瓶、注射筆、血袋與生理食鹽水袋、繃帶。模組物品必須先掃描並驗證類別；原生插槽可接受宣告相同插槽 ID 的物品。設定數量、標籤及圖示並儲存。
如需套用至所有 Mountain 背包或 Cargo 長褲，選擇 Entire item family 並確認類別清單。Family settings → Apply all inventory settings to family 將插槽及尺寸套用至已驗證的原版和重製外觀。確認受影響類別數。Fill missing icons 提供已安裝的圖示建議，不覆寫已選圖示。

## Vehicle Studio
選擇載具與車身面板，解析來源類別，套用顏色、材質、遮罩及貼花。在 Review / export preview 比較草稿與驗證結果及共用 UV。已驗證 PBO 仍可能略過不相容的表面或貼花；請閱讀報告。

## 匯出
Export settings 可選擇描述、類別清單、相依項目、types.xml、詳細資訊、拼貼、備份、PBO 原始檔、PNG、經濟設定、載具配件、Workshop ZIP、版本與簽章。Collection names and PBO filenames 可分別修改套裝與 PBO 檔名。預設 inventory.pbo 不會改變內部附加元件識別碼及類別名稱。


```bash
distrobox enter dayz-dev
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 4
./build/DayZRetextureStudio
```

## 參考與疑難排解
匯出前儲存模組與主專案。Home 的 Close project 可選擇儲存、放棄修改或取消，不會刪除專案檔。繼續支援 .dzcollection、.dzitems 和 .dzvehiclecollection。主前綴留空會保留原有模組前綴；外觀由組合名稱區別。PBO 改名不會變更類別與插槽。
若系列設定不同，從 Review & export 開啟警告，選擇代表性物品，重新套用所有設定並儲存。若缺少圖示，開啟指定插槽、選擇已安裝圖示。連結的物品配置需要有效生成類別；先解除連結再刪除外觀。自訂 3D 位置僅為預覽，不產生新網格。
檢查類別、相依項目、Extras/Validation_Summary.json 與 Release_Manifest.json。模組失敗時不發佈，現有模組不覆寫。若使用已驗證的子集，須檢查略過內容。合併 cfgspawnabletypes.xml 草稿前先檢查。在遊戲內驗證物品欄、材質與損壞狀態。簽章在本機進行，請勿分享私密金鑰。
