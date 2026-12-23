# HuaiDJ 磁盘工具箱

[English](README.md) · 简体中文 · [繁體中文](README.zh-TW.md) · [Agent 接入与校验](docs/CONNECT.md) · [v0.1.0 预览版](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/tag/v0.1.0)

**面向 DJ、准备 USB 存储介质的人，以及协助他们的 AI agent：**规划并写入可启动 USB 介质，核对有来源依据的 DJ 设备格式要求，保存 rekordbox USB 导出元数据，并通过 Windows 桌面版、CLI、本机 stdio MCP 服务或 Agent Skill 使用同一套核心。

**预览版：**[HuaiDJ Disk Toolkit 0.1.0 Preview](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/tag/v0.1.0) 是预发布版本，共 7 个资产，发布于 2026-11-15。可下载 [Windows 软件 / MCP ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-windows-x64.zip)、[精简 Skill ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-skill.zip) 或 [源码 ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-source.zip)；文件名、大小和 SHA-256 见[发行资产与 SHA-256](#v010-预览版发行资产)。目前尚无稳定版。

**首次成功：**在源码检出中，`node src/cli.mjs dj-models --query CDJ` 无需先执行 `npm ci` 即可运行，输出 JSON，其中包含三个匹配型号（`cdj-2000nxs2`、`cdj-3000`、`cdj-3000x`）；安装版用法见[环境要求与安装](#环境要求与安装)。

```mermaid
flowchart LR
    Desktop["Windows 桌面版<br/>WinForms"] --> CLI["CLI<br/>huaidj-disk · huaidj-rufus"]
    MCP["本机 stdio MCP 服务"] --> Core["共享 Node.js 核心<br/>计划 · 锁 · 任务"]
    CLI --> Core
    Skill["Agent Skill<br/>仅提供操作指引"] -.-> CLI
    Skill -.-> MCP
    Core --> Compat["有来源依据的兼容性数据<br/>13 款 DJ 产品 · 32 个厂商来源"]
    Core --> Snap["导出元数据<br/>检查 · 快照 · 还原"]
    Core --> Disk["Windows USB 适配层<br/>盘点 · 格式化 · 写入 · 回读"]
    Disk --> Rufus["基于 Rufus 的原生引擎"]
    Disk --> Win["Windows Storage API"]
```

> [!WARNING]
> 写入镜像、格式化分区或重新初始化 USB 都会清空所选范围内的数据。请核对物理设备和操作范围，备份需要的内容，关闭正在使用该盘的程序（包括 rekordbox）；等任务给出最终状态（写入镜像后还要完成回读校验）再安全弹出。写入过程中不要拔盘。

## 选择安装包

| 安装包 | 如何开始 |
| --- | --- |
| [精简 Skill ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-skill.zip) | 把其中唯一的 `huaidj-disk-toolkit` 文件夹放到 agent 的 Skill 位置。它自带的独立 bootstrap 会通过 HTTPS 获取固定 `v0.1.0` 核心和缺少的官方依赖，并做 SHA-256 校验。Skill 不包含第二份核心。 |
| [Windows 软件 / MCP ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-windows-x64.zip) | 在干净的机器上，先保存并校验同标签的 `install.ps1`，再按[桌面安装步骤](docs/CONNECT.md#windows-desktop-setup)预览并应用其 `-RuntimeOnly` 安装。它会按用户安装本包以及缺少的 Node.js/PowerShell 依赖。如果这些依赖已经存在，解压完整 ZIP 并打开 `app/HuaiDJ.DiskToolkit.exe`。.NET 桌面运行时为自包含，无需另装；CLI 与 MCP 共用同一核心。 |
| [源码 ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-source.zip) | 与 Windows 包相同的扁平 CLI/MCP/桌面/安装器源码，加上完整的、已打补丁的 Rufus 源码；不含本地运行时和原生可执行文件。请按[构建说明](docs/BUILDING.md)构建。 |

本预览版没有单独为 macOS/Linux 提供应用包：请使用[发行资产表](#v010-预览版发行资产)中的 `bootstrap.sh`，并按[连接步骤](docs/CONNECT.md)使用参考查询和 stdio；这些主机不提供物理磁盘写入。

Windows 桌面版提供 USB/介质规划、快速的设备格式匹配和导出库快照。请从预览开始，核对选中的物理设备和操作范围。macOS/Linux 提供参考查询和 stdio 支持；本版本没有为这些主机提供物理磁盘写入器。

## v0.1.0 预览版发行资产

`v0.1.0` 是**预发布版本**，发行名称为 “HuaiDJ Disk Toolkit 0.1.0 Preview”（发布于 2026-11-15，共 7 个资产）。下表列出 GitHub release 报告的文件名、字节数和 SHA-256；除 `SHA256SUMS` 本身外，每一行也都出现在附件 `SHA256SUMS` 中。`release-manifest.json` 列出 5 个包/安装器资产。

| 资产 | 字节数 | SHA-256 |
| --- | ---: | --- |
| [huaidj-disk-toolkit-v0.1.0-windows-x64.zip](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-windows-x64.zip) | 60687357 | `ec0e9807556ddd48724e36f2c7f1a023d22ca8cfd5f71ba8ca39b18b3ef9a9d0` |
| [huaidj-disk-toolkit-v0.1.0-skill.zip](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-skill.zip) | 34367 | `c2069f1c005998e41b19d725db3f52d9ed5cde8fb29c6908f6abbdf8c3e96fcb` |
| [huaidj-disk-toolkit-v0.1.0-source.zip](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-source.zip) | 8283121 | `06faac476c5affe2278652d5ea19ab45c7ec352f8f564c3b7240b0a8c48e96cb` |
| [install.ps1](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/install.ps1) | 36179 | `b264fa07d2d73715b47c5bddcb91a5c8c4e69764e7cd0fec41a3ada6f4444b46` |
| [bootstrap.sh](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/bootstrap.sh) | 19903 | `e86381514c3a25e0b617a92c0786e9cdd641a9ad49abb4f66173b435c9b24840` |
| [release-manifest.json](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/release-manifest.json) | 6262 | `45aecf454a742bf9e6b66f0c60e63bf05ee8ac8e700f1efab8ef8e7759cb6993` |
| [SHA256SUMS](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/SHA256SUMS) | 561 | `4a011a1cc2e172dd25ca22d5eb905c82cdcb1779622fc82bff6f4281a9cb67a8` |

## 把这段提示词复制给 agent

```text
把 HuaiDJ Disk Toolkit 接入当前 agent。先确认实际宿主操作系统和 MCP 客户端；如果已有可用的 huaidj-rufus 服务条目，沿用现有条目。不要只是为了换个位置就替换一份工作正常的配置。

若条目缺失，只使用仓库 yutianyu111602-glitch/huaidj-disk-toolkit 的固定标签 v0.1.0。从该标签下载 release-manifest.json、SHA256SUMS 以及对应的已保存安装器（Windows 用 install.ps1；macOS/Linux 用 bootstrap.sh）。运行本地文件之前，先将其 SHA-256 与 manifest 中的资产记录和 SHA256SUMS 比对。不要使用远程执行管道，也不要退回到 latest 或未经校验的资产。

Windows 上使用按用户的 PowerShell 5.1 安装器，参数为 Flavor Mcp 和检测到的受支持 Client。macOS/Linux 上使用已保存的 bash bootstrap，仅用于参考查询和 stdio；不要声称可以物理写入。支持的配置客户端为 codex、claude-code、claude-desktop、gemini、opencode 和 vscode。对其他客户端，请安装 RuntimeOnly 并返回经过校验的 stdio 条目，不要猜测它的配置 schema。

先预览设置变更，保留经过校验的备份，并在应用本次请求的注册前使用 compare-and-swap。遇到冲突条目时保持不变。不要修改自动批准、工作区信任、UAC 或系统 PATH，也不要强制重启应用。

在当前客户端中验证能实际发现工具，并做一次只读调用，例如带 query CDJ 的 list_dj_models。配置列表或孤立的 SDK 测试都不算客户端验收。如果需要重新加载或新开会话，请如实说明，并不要操作正在运行的应用。只报告状态和工具名称，不要输出私有 agent 配置或密钥。本次请求只授权连接设置，不授权格式化或写入磁盘。
```

连接与校验步骤见 [CONNECT](docs/CONNECT.md)。如果固定版本不可用，请如实报告，不要改换其他下载。

## 核心与支持范围

Windows 适配层使用真实的 Rufus 引擎制作启动介质，并使用 Windows 存储 API 进行格式化。参考查询覆盖 Windows、macOS 和有限的 DJ 播放器目录。本版本不提供 macOS/Linux 原生物理磁盘写入器。

## 它能做什么

- 识别物理 USB 设备，并把操作绑定到硬件身份和容量。
- 为镜像写入、单分区格式化或整支 USB 重新初始化生成会过期的计划。
- 用 Rufus 写入兼容的 ISO/IMG 介质，并按 SHA-256 独立校验物理镜像字节。
- 通过 Windows 适配层格式化 FAT、FAT32、NTFS、exFAT 和 UDF；报告运行时限制，并拒绝 ReFS USB 格式化。
- 对照 32 个厂商来源，比较 13 款已调研 DJ 产品的文件系统、音频属性、库类型、软件版本和固件条件。
- 区分桌面主库、传统 Device Library 和 OneLibrary，并给出特定版本的导出建议。
- 创建经过校验的独立导出元数据快照，并支持带隔离与失败回滚的受控同介质还原。
- 提供 CLI/MCP 配置辅助工具和 `huaidj-disk-toolkit` skill。

功能已实现、进程已启动、写入已完成、回读哈希一致和播放成功，是彼此独立的结果。见[支持与测试范围](docs/SUPPORT.md)。

## 常用场景

| 如果你想要…… | 从这里开始 |
| --- | --- |
| 制作可启动的 Linux 或 Windows USB | [准备镜像写入计划](#准备镜像写入计划)。DD 模式要求镜像带分区或为混合镜像；并非所有 ISO 都能用 DD 写入。 |
| 格式化单个分区，或清空并重建整支 USB | [格式化分区或重新初始化 USB](#格式化分区或重新初始化-usb)。 |
| 按 DJ 播放器核对文件系统、分区方式或音频格式 | [比较 DJ 介质要求](#比较-dj-介质要求)。 |
| 备份或恢复 rekordbox USB 导出元数据 | [保留 rekordbox USB 导出元数据](#保留-rekordbox-usb-导出元数据)。 |
| 通过 MCP 接入 agent，或安装 Skill | [把这段提示词复制给 agent](#把这段提示词复制给-agent) 与 [MCP 与 Skill](#mcp-与-skill)。 |
| 在 macOS 或 Linux 上做只读规划 | [选择安装包](#选择安装包) 与 [核心与支持范围](#核心与支持范围)；这些主机没有物理磁盘写入器。 |
| 删除安装，或回到之前的设置 | [卸载与回退](#卸载与回退)。 |
| 查看哪些已测、哪些还没测 | [测试与验收](#测试与验收)。 |

## 风险与限制

- **破坏性操作。** 写入镜像会覆盖选中的物理 USB；格式化单个分区或重新初始化 USB 会清空该范围内的全部数据。计划绑定当前物理设备身份和容量，会过期且只能使用一次。活动系统盘、内部盘和受保护磁盘会被拒绝写入。预览时务必核对设备编号、容量、分区和操作范围；设备编号和盘符都不是持久标识。
- **操作 U 盘时的注意事项。** 格式化、创建快照或还原前，先关闭正在使用该盘的程序（包括 rekordbox）。写入过程中不要拔盘。等待任务给出最终状态；写入镜像后，先执行独立的回读校验，再安全弹出。提权启动超时或出现 `submission-unknown` 结果并不等于安全失败：在结果查明之前，USB 的预留状态会保持，请先检查状态，不要盲目重试。
- **测试通过不等于物理验收。** 离线测试和 CI 使用合成夹具；Windows 存储检查运行在自有的隔离 VHD 文件上；GUI 验收记录是部分的。唯一记录在案的真实 USB 写入/回读属于保留的 **FFEC 基线**原生构建。扩展的 **3bc** 构建通过了编译/隐私检查和 53 项纯原生选项/策略测试，但其生产执行、Windows ISO 试运行和物理介质验收仍为 **NOT_RUN**。Linux 启动、内部系统安装、真实 rekordbox 还原和 DJ 播放器回放均为 **NOT_RUN**。见[测试与验收](#测试与验收)。
- **兼容性有范围、有来源。** 内置目录覆盖 13 款具名 DJ 产品、32 个厂商来源（数据截至 2026-11-15）。未知的固件、库状态或音频属性仍标为未知；目录中没有的型号是未确认，不等于一定不支持。列出某个文件系统，并不能认证某个 USB 控制器、编码后的音频、数据库内容或播放器固件。仅凭 M4A 不能区分 AAC 和 ALAC。本工具不修复数据库，也不做格式转换或歌单编排。
- **平台与前置条件。** 物理磁盘操作和桌面版仅支持 Windows x64；macOS/Linux 仅支持参考查询和 stdio。写入需要 Node.js 22.15+，Windows 上还需要 PowerShell 7 和 Windows 自带的 Storage 模块；物理磁盘访问需要管理员/UAC 批准。干净机器请用已保存且校验过的 `install.ps1` 安装，不要把下载的脚本通过管道交给 shell。桌面版不会自动下载运行时，也不会降低 UAC 要求。本版本的桌面界面提供繁体中文和英文。
- **预览状态。** `v0.1.0` 是预发布版本，验收记录有限。请阅读对应版本的验收记录；计划生成、进程启动、写入完成、回读哈希一致和播放成功，不应视为同一个结果。

## 环境要求与安装

- Node.js 22.15 或更高版本。
- 桌面版和物理磁盘操作需要 Windows x64。Windows 物理磁盘操作还需要 PowerShell 7（7.0 或更高版本）以及 Windows 自带的 Storage 模块。发行包中的 .NET 10 桌面运行时为自包含。
- macOS/Linux 仅支持参考查询和 stdio；本版本没有为这些主机提供物理磁盘写入器。
- 只有从源码检出构建原生 Rufus 适配层时，才需要 Windows、Visual Studio C++ Build Tools v143 和 Windows SDK。Windows 软件包已包含构建好的适配层。Python 3.11+ 和 Git 只用于源码打包等开发任务。

在源码检出中做只读快速检查时，下面两条命令不需要先执行 `npm ci`：`node src/cli.mjs dj-models --query CDJ` 返回 JSON，其中包含三个匹配型号（`cdj-2000nxs2`、`cdj-3000`、`cdj-3000x`）和 `asOfUTC`；在 Windows 上，`node src/cli.mjs capabilities` 输出适配层支持的文件系统和 `internalPhysicalDiskWrites: false`。这两条命令都不会接触 USB 设备，也不会请求提权。

从源码检出安装并链接 CLI：

```powershell
npm ci --ignore-scripts
npm link
if (-not (Test-Path config.json)) { Copy-Item config.example.json config.json }
New-Item -ItemType Directory -Path images -Force
huaidj-disk --help
huaidj-disk capabilities
```

执行 `npm link` 后，`huaidj-disk dj-models --query CDJ` 就是同样的只读首次成功检查。发行版安装器不会把 `huaidj-disk` 加入 `PATH`；请调用其 JSON 结果返回的 `cliCommand`/`cliArgs`，或直接打开桌面版。

公共默认镜像根目录是 `./images`，相对于项目目录。如需其他本地镜像目录或中性别名，请写入私有的 `config.json`；该文件被 Git 忽略。网络路径会被拒绝。`huaidj-rufus` 仍是兼容的 CLI 别名。

如需写入原生启动介质，请按[构建说明](docs/BUILDING.md)构建适配层，然后把审核过的可执行文件放到 `bin/rufus-huaidj.exe`。物理磁盘操作时可能出现正常的 Windows UAC 提示。只读盘点、兼容性查询和本地镜像哈希不需要提权。

## 准备镜像写入计划

先列出设备，检查目标物理 USB。设备编号和盘符不是持久标识。

```powershell
huaidj-disk devices
huaidj-disk details --device <current-device-number>
huaidj-disk inspect --image ./images/linux.iso --sha256 <publisher-sha256>
huaidj-disk prepare --device <current-device-number> --image ./images/linux.iso --sha256 <publisher-sha256> --mode dd
```

把方括号中的值换成实际盘点结果和发布方提供的哈希。使用返回的计划 ID 和精确确认值：

```powershell
huaidj-disk dry-run --plan <plan-id> --confirm <returned-confirmation>
huaidj-disk write --plan <new-plan-id> --confirm <returned-confirmation> --erase
huaidj-disk job --id <job-id> --wait
huaidj-disk verify --device <current-device-number> --image ./images/linux.iso --sha256 <publisher-sha256>
```

计划会过期且只能使用一次；试运行会消耗对应计划。DD 模式要求镜像本身带分区或为混合镜像。Windows 安装 ISO 的处理和原生选项有各自的文档范围；不要推断所有 ISO 都能用 DD 模式写入。

## 格式化分区或重新初始化 USB

```powershell
huaidj-disk prepare-disk --operation format-volume --device <number> --partition <number> --filesystem exFAT --label DJUSB
huaidj-disk prepare-disk --operation initialize-usb --device <number> --partition-style MBR --filesystem FAT32 --label DJUSB
huaidj-disk execute-disk --plan <reviewed-plan-id> --confirm <returned-confirmation> --erase
```

格式化单个分区与清空整支 USB 是不同操作。计划会写明精确范围；活动系统盘/内部盘会被拒绝写入。大容量 FAT32 取决于所选格式化器及其运行时限制。被拒绝的 FAT32 请求绝不会被悄悄改成 exFAT。

## 比较 DJ 介质要求

```powershell
huaidj-disk formats --platform macos --filesystem ntfs
huaidj-disk dj-models --query CDJ
huaidj-disk dj-model --model cdj-3000
huaidj-disk dj-recommend --models 'cdj-3000,cdj-3000x' --platforms 'windows,macos'
huaidj-disk dj-audio --model cdj-3000 --format wav --sample-rate 96000 --bit-depth 24
huaidj-disk rekordbox-advice --version 7
```

当某项功能需要时，用 `--firmware 'cdj-3000=1.20'` 提供实际固件，用 `--version 6.6.2` 提供 rekordbox 版本。参考数据保留未知值和未穷举的采样率。仅凭 M4A 不能区分 AAC 与 ALAC。文件系统互通性不能认证 USB 控制器、编码后的音频、数据库内容或播放器固件。

调研数据在 `src/data/`；每条有依据的结论都带有厂商来源和截止时间。目录中没有的设备是未确认，不一定是“不支持”。

## 保留 rekordbox USB 导出元数据

```powershell
huaidj-disk export-inspect --root <selected-media-root> --hash
huaidj-disk snapshot-preview --root <selected-media-root>
huaidj-disk snapshot-create --root <selected-media-root> --exporter-version 6.8.7
huaidj-disk restore-preview --snapshot <snapshot-id> --root <same-media-root>
```

创建快照或还原之前，请先正常关闭 rekordbox。快照包含完整的 `PIONEER/rekordbox` 元数据目录和附属文件。`--analysis` 可选保留 `PIONEER/USBANLZ`；`Contents` 中的音乐不会被扫描或备份。

还原需要 `restore-preview` 返回的预览 ID、精确的快照摘要和确认值，并且只限于同一支已识别的 Windows USB。替换前，现有导出元数据会先被移入隔离区。本版本只还原元数据；分析数据、音乐和桌面主库不会还原。能检测到文件存在并且按字节还原成功，并不等于修复了数据库，也不等于 DJ 播放器已验证可用。

## MCP 与 Skill

本机 stdio 入口为：

```text
node /absolute/project/path/src/cli.mjs mcp
```

服务器不需要凭据，也不会打开网络监听端口。它提供范围较窄的工具：设备盘点、镜像/格式化计划、写入/状态/回读、有来源的兼容性查询，以及导出快照与还原。破坏性调用需要匹配的计划和明确确认。不会配置任何自动批准列表。

Skill 位于 `skills/huaidj-disk-toolkit`。公开的配置辅助工具默认只预览变更，会保留现有设置，并在明确应用时创建经过校验的备份。当前可用的配置命令见 `huaidj-disk --help`。现有 agent 会话可能需要重新加载；写入配置不等于运行时验收。

## 卸载与回退

v0.1.0 没有专门的卸载命令。安装按用户进行，不会改动系统 `PATH`。

- **发行版运行时：** 先关闭客户端，再把客户端配置恢复为 `backupPath` 指向的原始字节备份（位于 `<配置文件>.huaidj-backups` 下），或只删除客户端配置中的 `huaidj-rufus` 条目；如果之后还改过其他设置，不要把整份旧配置覆盖回去。然后删除返回的 `installRoot`（默认 `%LOCALAPPDATA%\HuaiDJ\DiskToolkit`）。如果安装过 Skill，请从选定的 Skill 位置删除单个 `huaidj-disk-toolkit` 文件夹（默认 `~/.agents/skills/huaidj-disk-toolkit`）。
- **源码检出：** 移除 `npm link` 创建的全局链接（例如在检出目录执行 `npm unlink`；可用 `npm ls -g` 查看链接的包），然后按需删除本地的 `config.json`、`images/` 和 `state/`。快照位于工具根目录下的 `state/snapshots`；删除已安装的运行时或 `state/` 也会删除其中的计划、任务和快照，若还可能用到还原，请保留。
- **回退磁盘操作：** 被清空的介质无法撤销。快照还原只把 `PIONEER/rekordbox` 导出元数据还原到同一支已识别的 Windows USB，不还原音乐、分析数据或桌面主库（分析数据可在快照中可选保存，但仅用于留存）。要回退软件本身，请按上面的方式移除运行时或链接，并用另一个检出或安装目录使用其他构建。

## 测试与验收

```powershell
npm test
node tests/mcp-smoke.mjs
```

记录的 v0.1.0 离线测试套件通过了 92 项测试，0 失败（[离线与 VHD 验收记录](tests/acceptance/offline-and-vhd.json)）。

| 检查 | 已证实的范围 |
| --- | --- |
| Windows 存储适配层 | FAT/FAT32/NTFS/exFAT/UDF 以及 GPT/MBR 检查在自有的隔离 VHD 夹具上通过（[记录](tests/acceptance/offline-and-vhd.json)）。这不能认证物理 USB 控制器或 DJ 播放器。 |
| Zorin DD 基线 | 一次真实 32 GB USB 写入及完整镜像长度的物理 SHA-256 回读与镜像一致（[记录](tests/acceptance/zorin-usb-windows.json)）。脱敏记录对应保留的 **FFEC 基线**原生构建。没有执行 Linux 启动或内部系统安装。 |
| 扩展原生构建 | 标准 Windows ISO 提取、原生仅格式化/大容量 FAT32 和格式化选项已实现。已安装的 **3bc** 构建通过了编译/隐私检查和 53 项纯原生策略/选项测试（[记录](tests/acceptance/offline-and-vhd.json)）；其生产执行、Windows ISO 试运行和物理介质验收仍为 **NOT_RUN**。基线的 Zorin 结果不代表扩展构建已获验收。 |
| 桌面版 | Windows x64 自包含文件编译成功。在实际 GUI 中观察到启动、繁体中文排版、推荐约束和一次未确认执行的格式化预览（[部分界面验收记录](tests/acceptance/desktop-windows-partial.json)）；其余标签页、语言、多 DPI、键盘和桌面写入/还原验收仍为 **NOT_RUN**。 |
| 导出保留 | 隔离的元数据快照/还原夹具通过。真实 rekordbox GUI、真实介质元数据还原和 DJ 播放器回放仍为 **NOT_RUN**。 |
| 网络 bootstrap | 离线安装器夹具通过。另行记录的一次发布后 Windows `-RuntimeOnly` 运行安装了固定版本，并通过已安装 CLI 和 stdio 参考调用检查（[记录](tests/acceptance/network-install-windows.json)）；它没有应用真实客户端配置。记录还指出：十条产品命令的退出码均为 0 后，外层校验器退出 1，随后只修正了校验器，未重新安装。宿主客户端重新加载和物理写入验收仍单独评估。 |

启动 Linux、安装内部操作系统和真实 DJ 播放器回放仍是独立的验收阶段。见[原生范围](docs/NATIVE_API.md)、[支持边界](docs/SUPPORT.md)以及 `tests/acceptance/` 下的脱敏记录。

不要在未明确指定的驱动器上运行物理介质测试。离线 CI 不会格式化 runner 磁盘，也不会请求提权。出现 `submission-unknown` 结果时，在启动结果查明之前，USB 的预留状态会保持。

## 帮助与反馈

遇到问题或有使用疑问，请到 [GitHub Issues](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/issues) 反馈。请附上工具版本（`huaidj-disk --version`）、操作与命令形式、最终任务状态和脱敏后的错误信息。请移除个人路径、磁盘序列号、用户名、机器名、凭据、包含音乐或系统镜像的附件，以及与问题无关的 agent 配置；详见[支持与验证边界](docs/SUPPORT.md)。

更多细节见[连接与校验](docs/CONNECT.md)、[架构与上游选择](docs/ARCHITECTURE.md)、[原生自动化契约](docs/NATIVE_API.md)、[支持边界](docs/SUPPORT.md)、[构建](docs/BUILDING.md)和[分发](docs/DISTRIBUTION.md)。

## 参与贡献

请通过 [GitHub Issues](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/issues) 报告问题和提出方案。涉及写入行为、确认语义、发行资产或兼容性结论的改动，请先在 issue 中说明范围，再提交变更。

- 桥接层改动请运行 `npm test` 和 `node tests/mcp-smoke.mjs`；原生引擎改动还需按[构建说明](docs/BUILDING.md)完成编译和选项测试步骤。测试必须在离线环境使用合成夹具；不要在真实驱动器上运行破坏性测试。
- 兼容性结论必须绑定 `src/data/` 中有日期和厂商来源的资料。未知或未验证的状态保持未知或 `NOT_RUN`。
- 用户可见行为、命令或限制变化时，请同时更新 `README.md` 和 `README.zh-CN.md`。
- 变更按项目的 GPL-3.0-or-later 许可分发；请保留[第三方声明](THIRD_PARTY_NOTICES.md)以及[分发](docs/DISTRIBUTION.md)中所述的对应源码义务。

## 许可与上游

© 2026 坏DJ。

主项目采用 **GPL-3.0-or-later**。在许可条款下允许商用和再分发。Rufus 及其他第三方声明均予保留；这是一个独立衍生项目，不是 Rufus 官方发行版。见 [LICENSE](LICENSE)、[第三方声明](THIRD_PARTY_NOTICES.md)、[许可说明](docs/LICENSING.md)和[架构与替代方案](docs/ARCHITECTURE.md)。

私有配置、快照、agent 备份、运行时副本和操作系统镜像不包括在公开源码包中。二进制分发必须附带完全对应的源码和构建信息。见[分发](docs/DISTRIBUTION.md)。
