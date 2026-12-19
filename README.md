# 吞食天地2 — Nintendo Switch NES 安裝包

此專案使用 GitHub Actions 從上游 pEMU/pNES 專案原始碼建置 Nintendo Switch 版 pNES（Nestopia NES 模擬器）。

## 目的

在已啟用自製程式環境的 Nintendo Switch 上執行使用者自行提供的 NES ROM《吞食天地2》。這是原始 NES 遊戲透過模擬器執行，不是重新製作的類似 RPG。

## 建置方式

GitHub Actions 會取得本專案、取得上游 Cpasjuste/pemu 原始碼及其子模組、使用 devkitPro / libnx 編譯 pNES NRO，並將 NRO 上傳為 Actions artifact。

請至 Actions → Build pNES for Nintendo Switch，下載最新的 pNES-Switch-no-ROM artifact。

## SD 卡安裝路徑

解壓後將檔案放到 microSD：

    /switch/pnes/pnes.nro
    /switch/pnes/roms/吞食天地2.nes

ROM 請自行複製到 roms 資料夾。本公開 Repository 和 GitHub Actions artifact 不會保存或散布 ROM。

## 本次 ROM 標頭檢查

已上傳檔案的標頭資訊：
- iNES 格式
- Mapper 4
- PRG-ROM：1 MiB
- CHR-ROM：0（使用 CHR-RAM）
- Battery-backed save：有
- Mirroring：Vertical

注意：1 MiB PRG-ROM 搭配 Mapper 4 標頭屬於需要留意的組合。若遊戲不能啟動、出現錯誤畫面或存檔異常，需再確認 ROM dump 的板卡識別／Mapper 資訊；僅完成 NRO 編譯並不等於已在 Switch 實機驗證 ROM 相容性。

## 操作

- ROM 清單畫面按 +：模擬器全域設定。
- ROM 清單畫面按 -：單一遊戲設定。
- 遊戲中同時按 + 與 -：開啟模擬器選單。

## 上游來源與授權

- pEMU / pNES：https://github.com/Cpasjuste/pemu
- pNES 採 GPL-3.0 授權；請以上游專案附帶的授權與聲明為準。