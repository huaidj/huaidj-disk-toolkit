# HuaiDJ 磁碟工具箱

[English](README.md) · [简体中文](README.zh-CN.md) · 繁體中文 · [Agent 連線細節](docs/CONNECT.md) · [v0.1.0 預覽版發行](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/tag/v0.1.0)

**給 DJ、準備 USB 儲存媒體的人，以及協助他們的 AI agent：**規劃並寫入可開機的 USB 媒體，核對有來源依據的 DJ 裝置格式需求，保存 rekordbox USB 匯出中繼資料，並透過 Windows 桌面版、CLI、本機 stdio MCP 伺服器或 Agent Skill 使用同一套核心。

**預覽版：**[HuaiDJ Disk Toolkit 0.1.0 Preview](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/tag/v0.1.0) 是預先發行版，共 7 個資產，發佈於 2026-11-15。可下載 [Windows 軟體 / MCP ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-windows-x64.zip)、[精簡 Skill ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-skill.zip) 或 [原始碼 ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-source.zip)；檔名、大小與 SHA-256 見[發行資產與 SHA-256](#v010-預覽版發行資產)。目前尚無穩定版。

**首次成功：**在原始碼檢出中，`node src/cli.mjs dj-models --query CDJ` 無需先執行 `npm ci` 即可運作，輸出包含三個相符型號（`cdj-2000nxs2`、`cdj-3000`、`cdj-3000x`）的 JSON；安裝版用法見[環境需求與安裝](#環境需求與安裝)。

```mermaid
flowchart LR
    Desktop["Windows 桌面版<br/>WinForms"] --> CLI["CLI<br/>huaidj-disk · huaidj-rufus"]
    MCP["本機 stdio MCP 伺服器"] --> Core["共用 Node.js 核心<br/>計畫 · 鎖定 · 作業"]
    CLI --> Core
    Skill["Agent Skill<br/>僅提供操作指引"] -.-> CLI
    Skill -.-> MCP
    Core --> Compat["有來源依據的相容性資料<br/>13 款 DJ 產品 · 32 個廠商來源"]
    Core --> Snap["匯出中繼資料<br/>檢查 · 快照 · 還原"]
    Core --> Disk["Windows USB 轉接層<br/>盤點 · 格式化 · 寫入 · 回讀"]
    Disk --> Rufus["衍生自 Rufus 的原生引擎"]
    Disk --> Win["Windows Storage API"]
```

> [!WARNING]
> 寫入映像、格式化分割區或重新初始化 USB 都會清空所選範圍內的資料。請確認實體裝置與操作範圍，備份你需要的內容，關閉正在使用該磁碟的程式（包括 rekordbox），等作業給出最終狀態（寫入映像後還要完成回讀驗證）再安全退出。寫入過程中不要拔除磁碟。

## 選擇安裝包

| 安裝包 | 如何開始 |
| --- | --- |
| [精簡 Skill ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-skill.zip) | 把它唯一的 `huaidj-disk-toolkit` 資料夾放到 agent 的 Skill 位置。它自帶的獨立 bootstrap 會透過 HTTPS 取得固定的 `v0.1.0` 核心與缺少的官方相依套件，並做 SHA-256 驗證。Skill 不包含第二份核心。 |
| [Windows 軟體 / MCP ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-windows-x64.zip) | 在乾淨的機器上，先保存並驗證同標籤的 `install.ps1`，再依[桌面安裝步驟](docs/CONNECT.md#windows-desktop-setup)預覽並套用其 `-RuntimeOnly` 安裝。它會按使用者安裝本套件與缺少的 Node.js/PowerShell 相依套件。如果這些相依套件已經存在，解壓完整 ZIP 並開啟 `app/HuaiDJ.DiskToolkit.exe`。.NET 桌面執行環境為自包含；CLI 與 MCP 共用同一核心。 |
| [原始碼 ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-source.zip) | 與 Windows 套件相同的扁平 CLI/MCP/桌面/安裝器原始碼，加上完整、已打補丁的 Rufus 原始碼；不含本機執行環境或原生執行檔。請依[建置說明](docs/BUILDING.md)建置。 |

本預覽版沒有為 macOS/Linux 提供個別平台應用程式套件：請使用[發行資產表](#v010-預覽版發行資產)中列出的已保存 `bootstrap.sh`，並依[連線步驟](docs/CONNECT.md)使用參考查詢與 stdio；這些主機不提供實體磁碟寫入。

Windows 桌面版提供 USB/媒體規劃、快速的裝置格式比對與匯出資料庫快照。請從預覽開始，核對選取的實體裝置與操作範圍。macOS/Linux 提供參考查詢與 stdio 支援；本發行版沒有為這些主機提供實體磁碟寫入器。

## v0.1.0 預覽版發行資產

`v0.1.0` 是**預先發行版**，發行名稱為 “HuaiDJ Disk Toolkit 0.1.0 Preview”（發佈於 2026-11-15，共 7 個資產）。下表列出 GitHub release 回報的檔名、位元組數與 SHA-256；除 `SHA256SUMS` 本身外，每一列也都出現在附件 `SHA256SUMS` 中。`release-manifest.json` 列出五個套件/安裝器資產。

| 資產 | 位元組數 | SHA-256 |
| --- | ---: | --- |
| [huaidj-disk-toolkit-v0.1.0-windows-x64.zip](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-windows-x64.zip) | 60687357 | `ec0e9807556ddd48724e36f2c7f1a023d22ca8cfd5f71ba8ca39b18b3ef9a9d0` |
| [huaidj-disk-toolkit-v0.1.0-skill.zip](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-skill.zip) | 34367 | `c2069f1c005998e41b19d725db3f52d9ed5cde8fb29c6908f6abbdf8c3e96fcb` |
| [huaidj-disk-toolkit-v0.1.0-source.zip](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-source.zip) | 8283121 | `06faac476c5affe2278652d5ea19ab45c7ec352f8f564c3b7240b0a8c48e96cb` |
| [install.ps1](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/install.ps1) | 36179 | `b264fa07d2d73715b47c5bddcb91a5c8c4e69764e7cd0fec41a3ada6f4444b46` |
| [bootstrap.sh](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/bootstrap.sh) | 19903 | `e86381514c3a25e0b617a92c0786e9cdd641a9ad49abb4f66173b435c9b24840` |
| [release-manifest.json](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/release-manifest.json) | 6262 | `45aecf454a742bf9e6b66f0c60e63bf05ee8ac8e700f1efab8ef8e7759cb6993` |
| [SHA256SUMS](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/SHA256SUMS) | 561 | `4a011a1cc2e172dd25ca22d5eb905c82cdcb1779622fc82bff6f4281a9cb67a8` |

## 把這段提示詞複製給你的 agent

```text
把 HuaiDJ Disk Toolkit 接入目前的 agent。先確認實際的宿主作業系統與 MCP 用戶端；如果已有可用的 huaidj-rufus 伺服器條目，沿用現有條目。不要只是為了更換位置就替換一份運作正常的設定。

若條目不存在，只使用儲存庫 yutianyu111602-glitch/huaidj-disk-toolkit 的固定標籤 v0.1.0。從該標籤下載 release-manifest.json、SHA256SUMS 以及對應的已保存安裝器（Windows 用 install.ps1；macOS/Linux 用 bootstrap.sh）。執行本機檔案之前，先將其 SHA-256 與 manifest 中的資產紀錄及 SHA256SUMS 比對。不要使用遠端執行管道，也不要退回到 latest 或未經驗證的資產。

Windows 上使用依使用者的 PowerShell 5.1 安裝器，參數為 Flavor Mcp 與偵測到的受支援 Client。macOS/Linux 上使用已保存的 bash bootstrap，僅用於參考查詢與 stdio；不要聲稱可以實體寫入。受支援的設定用戶端為 codex、claude-code、claude-desktop、gemini、opencode 與 vscode。對其他用戶端，請安裝 RuntimeOnly 並回傳經過驗證的 stdio 條目，不要猜測它的設定 schema。

先預覽設定變更，保留經過驗證的備份，並在套用本次要求的註冊前使用 compare-and-swap。遇到衝突條目時保持不變。不要修改自動核准、工作區信任、UAC 或系統 PATH，也不要強制重新啟動應用程式。

在目前的用戶端中驗證能實際發現工具，並做一次唯讀呼叫，例如帶 query CDJ 的 list_dj_models。設定清單或孤立的 SDK 測試都不算用戶端驗收。如果需要重新載入或新開工作階段，請如實說明，並不要操作正在執行的應用程式。只報告狀態與工具名稱，不要輸出私有的 agent 設定或機密。本次要求只授權連線設定，不授權格式化或寫入磁碟。
```

連線與校驗步驟見 [CONNECT](docs/CONNECT.md)。如果固定版本不可用，請如實回報，不要改換其他下載。

## 核心與支援範圍

Windows 轉接層使用真正的 Rufus 引擎製作開機媒體，並使用 Windows 儲存 API 進行格式化。參考查詢涵蓋 Windows、macOS 與有限的 DJ 播放器目錄。本發行版不提供 macOS/Linux 原生物理磁碟寫入器。

## 它能做什麼

- 辨識實體 USB 裝置，並把操作綁定到硬體身分與容量。
- 為映像寫入、格式化單一分割區或重新初始化整支 USB 產生會過期的計畫。
- 以 Rufus 寫入相容的 ISO/IMG 媒體，並依 SHA-256 獨立驗證實體映像位元組。
- 透過 Windows 轉接層格式化 FAT、FAT32、NTFS、exFAT 與 UDF；回報執行期限制，並拒絕 ReFS USB 格式化。
- 對照 32 個廠商來源，比較 13 款已調查 DJ 產品的檔案系統、音訊屬性、資料庫類型、軟體版本與韌體條件。
- 區分桌面主資料庫、傳統 Device Library 與 OneLibrary，並提供特定版本的匯出建議。
- 建立經過驗證的獨立匯出中繼資料快照，並支援附帶隔離與失敗回復的受控同媒體還原。
- 提供 CLI/MCP 設定輔助工具與 `huaidj-disk-toolkit` skill。

功能已實作、程序已啟動、寫入已完成、回讀雜湊一致與播放成功，是彼此獨立的結果。見[支援與測試範圍](docs/SUPPORT.md)。

## 常見情境

| 如果你想要…… | 從這裡開始 |
| --- | --- |
| 製作可開機的 Linux 或 Windows USB | [準備映像寫入計畫](#準備映像寫入計畫)。DD 模式要求映像帶有分割區或為混合映像；並非所有 ISO 都能用 DD 寫入。 |
| 格式化單一分割區，或清空並重建整支 USB | [格式化分割區或重新初始化 USB](#格式化分割區或重新初始化-usb)。 |
| 依 DJ 播放器核對檔案系統、分割區配置或音訊格式 | [比較 DJ 媒體需求](#比較-dj-媒體需求)。 |
| 備份或還原 rekordbox USB 匯出中繼資料 | [保存 rekordbox USB 匯出中繼資料](#保存-rekordbox-usb-匯出中繼資料)。 |
| 透過 MCP 接入 agent，或安裝 Skill | [把這段提示詞複製給你的 agent](#把這段提示詞複製給你的-agent) 與 [MCP 與 Skill](#mcp-與-skill)。 |
| 在 macOS 或 Linux 上做唯讀規劃 | [選擇安裝包](#選擇安裝包) 與 [核心與支援範圍](#核心與支援範圍)；這些主機沒有實體磁碟寫入器。 |
| 移除安裝，或回到先前的設定 | [解除安裝與回復](#解除安裝與回復)。 |
| 查看哪些已測、哪些還沒測 | [測試與驗收](#測試與驗收)。 |

## 風險與限制

- **破壞性操作。** 寫入映像會覆寫選取的實體 USB；格式化單一分割區或重新初始化 USB 會清空該範圍內的全部資料。計畫綁定實體裝置身分與容量，會過期且只能使用一次。使用中的系統磁碟、內部磁碟與受保護磁碟會被拒絕寫入。預覽時務必確認裝置編號、容量、分割區與操作範圍；裝置編號與磁碟代號都不是持久識別碼。
- **處理磁碟時的注意事項。** 格式化、建立快照或還原前，先關閉正在使用該磁碟的程式（包括 rekordbox）。寫入過程中不要拔除磁碟。等作業給出最終狀態；寫入映像後，先執行獨立的回讀驗證，再安全退出。提權啟動逾時或出現 `submission-unknown` 結果，並不代表安全失敗：在結果查明之前，USB 的預留狀態會持續保留，請先檢查狀態，不要盲目重試。
- **驗證通過不等於實體驗收。** 離線測試與 CI 使用合成測試樣本；Windows 儲存檢查在自有的隔離 VHD 檔案上執行；GUI 紀錄僅涵蓋部分。唯一留有紀錄的真實 USB 寫入/回讀，屬於保留的 **FFEC 基準**原生建置。擴充的 **3bc** 建置通過編譯/隱私檢查與 53 項純原生選項/策略測試，但其正式執行、Windows ISO 試執行與實體媒體驗收仍為 **NOT_RUN**。Linux 開機、內部作業系統安裝、真實 rekordbox 還原與 DJ 播放器播放均為 **NOT_RUN**。見[測試與驗收](#測試與驗收)。
- **相容性有範圍、有來源。** 內建目錄涵蓋 13 款具名 DJ 產品、32 個廠商來源（資料截至 2026-11-15）。未知的韌體、資料庫狀態或音訊屬性仍標為未知；目錄中沒有的型號是未確認，不等於一定不支援。列出某個檔案系統，並不能認證某個 USB 控制器、編碼後的音訊、資料庫內容或播放器韌體。單憑 M4A 無法分辨 AAC 與 ALAC。本工具不修復資料庫，也不做格式轉換或播放清單編排。
- **平台與前置條件。** 實體磁碟操作與桌面版僅支援 Windows x64；macOS/Linux 僅支援參考查詢與 stdio。寫入需要 Node.js 22.15+；Windows 上還需要 PowerShell 7 與 Windows 內建的 Storage 模組；實體磁碟存取需要系統管理員/UAC 核准。乾淨的機器請使用已保存且驗證過的 `install.ps1` 安裝，不要把下載的指令碼透過管道交給 shell。桌面版不會自動下載執行環境，也不會降低 UAC 要求。本發行版的桌面介面提供繁體中文與英文。
- **預覽狀態。** `v0.1.0` 是預先發行版，驗收紀錄有限。請閱讀對應版本的驗收紀錄；計畫產生、程序啟動、寫入完成、回讀雜湊一致與播放成功，不應視為同一個結果。

## 環境需求與安裝

- Node.js 22.15 或更新版本。
- 桌面版與實體磁碟操作需要 Windows x64。Windows 實體磁碟操作還需要 PowerShell 7（7.0 或更新版本）以及 Windows 內建的 Storage 模組。發行套件中的 .NET 10 桌面執行環境為自包含。
- macOS/Linux 僅支援參考查詢與 stdio；本發行版沒有為這些主機提供實體磁碟寫入器。
- 只有從原始碼檢出建置原生 Rufus 轉接層時，才需要 Windows、Visual Studio C++ Build Tools v143 與 Windows SDK。Windows 軟體套件已包含建置好的轉接層。Python 3.11+ 與 Git 只用於原始碼封裝等開發工作。

在原始碼檢出中做唯讀快速檢查時，下面兩條命令不需要先執行 `npm ci`：`node src/cli.mjs dj-models --query CDJ` 回傳包含三個相符型號（`cdj-2000nxs2`、`cdj-3000`、`cdj-3000x`）與 `asOfUTC` 的 JSON；在 Windows 上，`node src/cli.mjs capabilities` 印出轉接層支援的檔案系統與 `internalPhysicalDiskWrites: false`。這兩條命令都不會接觸 USB 裝置，也不會要求提權。

從原始碼檢出安裝並連結 CLI：

```powershell
npm ci --ignore-scripts
npm link
if (-not (Test-Path config.json)) { Copy-Item config.example.json config.json }
New-Item -ItemType Directory -Path images -Force
huaidj-disk --help
huaidj-disk capabilities
```

執行 `npm link` 後，`huaidj-disk dj-models --query CDJ` 就是同樣的唯讀首次成功檢查。發行版安裝器不會把 `huaidj-disk` 加入 `PATH`；請呼叫其 JSON 結果傳回的 `cliCommand`/`cliArgs`，或直接開啟桌面版。

公開的預設映像根目錄是 `./images`，相對於專案目錄。如需其他本機映像目錄或中性別名，請寫入私有的 `config.json`；該檔案被 Git 忽略。網路路徑會被拒絕。`huaidj-rufus` 仍是相容的 CLI 別名。

如需寫入原生開機媒體，請依[建置說明](docs/BUILDING.md)建置轉接層，然後把審核過的執行檔放到 `bin/rufus-huaidj.exe`。實體磁碟操作時可能出現正常的 Windows UAC 提示。唯讀盤點、相容性查詢與本機映像雜湊不需要提權。

## 準備映像寫入計畫

先列出裝置，檢查目標實體 USB。裝置編號與磁碟代號不是持久識別碼。

```powershell
huaidj-disk devices
huaidj-disk details --device <current-device-number>
huaidj-disk inspect --image ./images/linux.iso --sha256 <publisher-sha256>
huaidj-disk prepare --device <current-device-number> --image ./images/linux.iso --sha256 <publisher-sha256> --mode dd
```

把角括號中的值換成實際盤點結果與發行方提供的雜湊。使用傳回的計畫 ID 與精確確認值：

```powershell
huaidj-disk dry-run --plan <plan-id> --confirm <returned-confirmation>
huaidj-disk write --plan <new-plan-id> --confirm <returned-confirmation> --erase
huaidj-disk job --id <job-id> --wait
huaidj-disk verify --device <current-device-number> --image ./images/linux.iso --sha256 <publisher-sha256>
```

計畫會過期且只能使用一次；試執行會消耗對應的計畫。DD 模式要求映像本身帶有分割區或為混合映像。Windows 安裝 ISO 的處理與原生選項有各自的文件範圍；不要推斷所有 ISO 都能用 DD 模式寫入。

## 格式化分割區或重新初始化 USB

```powershell
huaidj-disk prepare-disk --operation format-volume --device <number> --partition <number> --filesystem exFAT --label DJUSB
huaidj-disk prepare-disk --operation initialize-usb --device <number> --partition-style MBR --filesystem FAT32 --label DJUSB
huaidj-disk execute-disk --plan <reviewed-plan-id> --confirm <returned-confirmation> --erase
```

格式化單一分割區與清空整支 USB 是不同操作。計畫會寫明精確範圍；使用中的系統磁碟/內部磁碟會被拒絕寫入。大容量 FAT32 磁碟區取決於所選格式化工具及其執行期限制。被拒絕的 FAT32 要求絕不會被悄悄改成 exFAT。

## 比較 DJ 媒體需求

```powershell
huaidj-disk formats --platform macos --filesystem ntfs
huaidj-disk dj-models --query CDJ
huaidj-disk dj-model --model cdj-3000
huaidj-disk dj-recommend --models 'cdj-3000,cdj-3000x' --platforms 'windows,macos'
huaidj-disk dj-audio --model cdj-3000 --format wav --sample-rate 96000 --bit-depth 24
huaidj-disk rekordbox-advice --version 7
```

當某項功能需要時，用 `--firmware 'cdj-3000=1.20'` 提供實際韌體，用 `--version 6.6.2` 提供 rekordbox 版本。參考資料保留未知值與未窮舉的取樣率。單憑 M4A 無法分辨 AAC 與 ALAC。檔案系統互通性不能認證 USB 控制器、編碼後的音訊、資料庫內容或播放器韌體。

調查資料在 `src/data/`；每條有依據的結論都帶有廠商來源與截止時間。目錄中沒有的裝置是未確認，不一定是「不支援」。

## 保存 rekordbox USB 匯出中繼資料

```powershell
huaidj-disk export-inspect --root <selected-media-root> --hash
huaidj-disk snapshot-preview --root <selected-media-root>
huaidj-disk snapshot-create --root <selected-media-root> --exporter-version 6.8.7
huaidj-disk restore-preview --snapshot <snapshot-id> --root <same-media-root>
```

建立快照或還原之前，請先正常關閉 rekordbox。快照包含完整的 `PIONEER/rekordbox` 中繼資料目錄與附屬檔案。`--analysis` 可選保留 `PIONEER/USBANLZ`；`Contents` 中的音樂不會被掃描或備份。

還原需要 `restore-preview` 傳回的預覽 ID、精確的快照摘要與確認值，並且只限於同一支已識別的 Windows USB。替換前，現有匯出中繼資料會先被移入隔離區。本版本只還原中繼資料；分析資料、音樂與桌面主資料庫不會還原。能偵測到檔案存在並且按位元組還原成功，並不等於修復了資料庫，也不等於 DJ 播放器已驗收可用。

## MCP 與 Skill

本機 stdio 入口為：

```text
node /absolute/project/path/src/cli.mjs mcp
```

伺服器不需要憑證，也不會開啟網路監聽埠。它提供範圍較窄的工具：裝置盤點、映像/格式化計畫、寫入/狀態/回讀、有來源的相容性查詢，以及匯出快照與還原。破壞性呼叫需要相符的計畫與明確確認。不會設定任何自動核准清單。

Skill 位於 `skills/huaidj-disk-toolkit`。公開的設定輔助工具預設只預覽變更，會保留現有設定，並在明確套用時建立經過驗證的備份。目前可用的設定命令見 `huaidj-disk --help`。現有 agent 工作階段可能需要重新載入；寫入設定不等於執行期驗收。

## 解除安裝與回復

v0.1.0 沒有專用的解除安裝命令。安裝按使用者進行，不會變更系統 `PATH`。

- **發行版執行環境：** 先關閉用戶端，再把用戶端設定還原為 `backupPath` 指向的原始位元組備份（位於 `<設定檔>.huaidj-backups` 下），或只刪除用戶端設定中的 `huaidj-rufus` 條目；如果之後還改過其他設定，不要把整份舊設定覆蓋回去。然後刪除傳回的 `installRoot`（預設 `%LOCALAPPDATA%\HuaiDJ\DiskToolkit`）。如果安裝過 Skill，請從選定的 Skill 位置刪除單一 `huaidj-disk-toolkit` 資料夾（預設 `~/.agents/skills/huaidj-disk-toolkit`）。
- **原始碼檢出：** 移除 `npm link` 建立的全域連結（例如在檢出目錄執行 `npm unlink`；可用 `npm ls -g` 查看連結的套件），然後視需要刪除本機的 `config.json`、`images/` 與 `state/`。快照位於工具根目錄下的 `state/snapshots`；刪除已安裝的執行環境或 `state/` 也會刪除其中的計畫、作業與快照，若還可能用到還原，請保留。
- **回復磁碟操作：** 被清空的媒體無法復原。快照還原只把 `PIONEER/rekordbox` 匯出中繼資料還原到同一支已識別的 Windows USB，不還原音樂、分析資料或桌面主資料庫（分析資料可在快照中選擇性保存，但僅用於留存）。要回復軟體本身，請依上述方式移除執行環境或連結，並用另一個檢出或安裝目錄使用其他建置。

## 測試與驗收

```powershell
npm test
node tests/mcp-smoke.mjs
```

留有紀錄的 v0.1.0 離線測試套件通過 92 項測試，0 失敗（[離線與 VHD 紀錄](tests/acceptance/offline-and-vhd.json)）。

| 檢查 | 已證實的範圍 |
| --- | --- |
| Windows 儲存轉接層 | FAT/FAT32/NTFS/exFAT/UDF 與 GPT/MBR 檢查在自有的隔離 VHD 測試樣本上通過（[紀錄](tests/acceptance/offline-and-vhd.json)）。這不能認證實體 USB 控制器或 DJ 播放器。 |
| Zorin DD 基準 | 一次真實 32 GB USB 寫入及完整映像長度的實體 SHA-256 回讀與映像一致（[紀錄](tests/acceptance/zorin-usb-windows.json)）。去識別化紀錄對應保留的 **FFEC 基準**原生建置。沒有執行 Linux 開機或內部作業系統安裝。 |
| 擴充原生建置 | 標準 Windows ISO 擷取、原生僅格式化/大容量 FAT32 與格式化選項已實作。已安裝的 **3bc** 建置通過編譯/隱私檢查與 53 項純原生策略/選項測試（[紀錄](tests/acceptance/offline-and-vhd.json)）；其正式執行、Windows ISO 試執行與實體媒體驗收仍為 **NOT_RUN**。基準的 Zorin 結果不代表擴充建置已獲驗收。 |
| 桌面版 | Windows x64 自包含檔案編譯成功。在實際 GUI 中觀察到啟動、繁體中文排版、建議條件與一次未確認執行的格式化預覽（[部分介面紀錄](tests/acceptance/desktop-windows-partial.json)）；其餘分頁、語言、多 DPI 與桌面寫入/還原驗收仍為 **NOT_RUN**。 |
| 匯出保留 | 隔離的中繼資料快照/還原測試樣本通過。真實 rekordbox GUI、真實媒體中繼資料還原與 DJ 播放器播放仍為 **NOT_RUN**。 |
| 網路 bootstrap | 離線安裝器測試樣本通過。另行記錄的一次發佈後 Windows `-RuntimeOnly` 執行安裝了固定版本，並通過已安裝 CLI 與 stdio 參考呼叫檢查（[紀錄](tests/acceptance/network-install-windows.json)）；它沒有套用真實用戶端設定。紀錄還指出：十條產品命令的結束碼皆為 0 後，外層驗證器以 1 結束，隨後只修正了驗證器，未重新安裝。宿主用戶端重新載入與實體寫入驗收仍分開評估。 |

啟動 Linux、安裝內部作業系統與真實 DJ 播放器播放仍是獨立的驗收階段。見[原生範圍](docs/NATIVE_API.md)、[支援邊界](docs/SUPPORT.md)以及 `tests/acceptance/` 下的去識別化紀錄。

不要在未明確指定的磁碟機上執行實體媒體測試。離線 CI 不會格式化 runner 磁碟，也不會要求提權。出現 `submission-unknown` 結果時，在啟動結果查明之前，USB 的預留狀態會持續保留。

## 協助與意見回饋

遇到問題或有使用疑問，請到 [GitHub Issues](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/issues) 回報。請附上工具版本（`huaidj-disk --version`）、操作與命令形式、最終作業狀態與去識別化後的錯誤訊息。請移除個人路徑、磁碟序號、使用者名稱、機器名稱、憑證、包含音樂或系統映像的附件，以及與問題無關的 agent 設定；詳見[支援與驗證邊界](docs/SUPPORT.md)。

更多細節見[連線與校驗](docs/CONNECT.md)、[架構與上游選擇](docs/ARCHITECTURE.md)、[原生自動化契約](docs/NATIVE_API.md)、[支援邊界](docs/SUPPORT.md)、[建置](docs/BUILDING.md)與[發佈](docs/DISTRIBUTION.md)。

## 參與貢獻

請透過 [GitHub Issues](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/issues) 回報問題與提出方案。涉及寫入行為、確認語意、發行資產或相容性結論的改動，請先在 issue 中說明範圍，再提交變更。

- 橋接層改動請執行 `npm test` 與 `node tests/mcp-smoke.mjs`；原生引擎改動還需依[建置說明](docs/BUILDING.md)完成編譯與選項測試步驟。測試必須在離線環境使用合成測試樣本；不要在真實磁碟機上執行破壞性測試。
- 相容性結論必須綁定 `src/data/` 中有日期與廠商來源的資料。未知或未驗證的狀態保持未知或 `NOT_RUN`。
- 使用者可見行為、命令或限制變更時，請同時更新 `README.md` 與 `README.zh-CN.md`。
- 變更依專案的 GPL-3.0-or-later 授權散佈；請保留[第三方聲明](THIRD_PARTY_NOTICES.md)以及[發佈](docs/DISTRIBUTION.md)中所述的對應原始碼義務。

## 授權與上游

© 2026 坏DJ。

主專案採用 **GPL-3.0-or-later**。在授權條款下允許商用與再散佈。Rufus 與其他第三方聲明均予保留；這是一個獨立衍生專案，不是 Rufus 官方發行版。見 [LICENSE](LICENSE)、[第三方聲明](THIRD_PARTY_NOTICES.md)、[授權說明](docs/LICENSING.md)與[架構與替代方案](docs/ARCHITECTURE.md)。

私有設定、快照、agent 備份、執行環境副本與作業系統映像不包括在公開原始碼套件中。二進位發行必須附帶完全對應的原始碼與建置資訊。見[發佈](docs/DISTRIBUTION.md)。
