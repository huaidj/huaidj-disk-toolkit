# HuaiDJ Disk Toolkit

English · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Agent connection details](docs/CONNECT.md) · [v0.1.0 Preview release](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/tag/v0.1.0)

**For DJs, anyone preparing USB media, and the agents that help them:** plan and write bootable USB media, check sourced DJ-device format requirements, preserve rekordbox USB export metadata, and use the same core from a Windows desktop, CLI, local stdio MCP server or Agent Skill.

**Preview:** [HuaiDJ Disk Toolkit 0.1.0 Preview](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/tag/v0.1.0) is a pre-release with 7 assets, published 2026-11-15. Download the [Windows software / MCP ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-windows-x64.zip), [minimal Skill ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-skill.zip) or [source ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-source.zip); see [release assets and SHA-256](#release-assets-v010-preview). There is no stable release yet.

**First success:** from a source checkout, `node src/cli.mjs dj-models --query CDJ` works before `npm ci` and prints JSON with three matching models (`cdj-2000nxs2`, `cdj-3000`, `cdj-3000x`); see [requirements and installation](#requirements-and-installation) for the installed routes.

```mermaid
flowchart LR
    Desktop["Windows desktop<br/>WinForms"] --> CLI["CLI<br/>huaidj-disk · huaidj-rufus"]
    MCP["Local stdio MCP server"] --> Core["Shared Node.js core<br/>plans · locks · jobs"]
    CLI --> Core
    Skill["Agent Skill<br/>guidance only"] -.-> CLI
    Skill -.-> MCP
    Core --> Compat["Sourced compatibility<br/>13 DJ products · 32 manufacturer sources"]
    Core --> Snap["Export metadata<br/>inspect · snapshot · restore"]
    Core --> Disk["Windows USB adapter<br/>inventory · format · write · readback"]
    Disk --> Rufus["Rufus-derived native engine"]
    Disk --> Win["Windows Storage APIs"]
```

> [!WARNING]
> Writing an image, formatting a partition or reinitializing a USB erases data in the selected scope. Confirm the physical device and scope, back up what you need, close applications using the drive (including rekordbox), and wait for the final job status (plus readback after an image write) before ejecting. Do not unplug the drive during a write.

## Choose a package

| Package | How to start |
| --- | --- |
| [Minimal Skill ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-skill.zip) | Install its single `huaidj-disk-toolkit` folder in your agent's Skill location. Its standalone bootstrap obtains the fixed `v0.1.0` core and missing official dependencies over HTTPS with SHA-256 checks. The Skill does not contain a second copy of the core. |
| [Windows software / MCP ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-windows-x64.zip) | On a clean machine, first save and verify the same-tag `install.ps1`, then preview and apply its `-RuntimeOnly` setup as shown in [desktop setup](docs/CONNECT.md#windows-desktop-setup). It installs this package and missing Node.js/PowerShell dependencies per user. If those dependencies already exist, extract the complete ZIP and open `app/HuaiDJ.DiskToolkit.exe`. The .NET desktop runtime is self-contained; CLI and MCP share the same core. |
| [Source ZIP](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-source.zip) | The same flat CLI/MCP/desktop/installer source, with the complete patched Rufus source; no local runtime or native executable. Build it with [the build instructions](docs/BUILDING.md). |

There is no platform-specific application package for macOS/Linux in this preview: use the saved `bootstrap.sh` listed in the [asset table](#release-assets-v010-preview) and follow [the connection steps](docs/CONNECT.md) for reference queries and stdio only.

The Windows desktop provides USB/media planning, fast device-format matching, and export-library snapshots. Start with a preview and review the selected physical device and operation scope. macOS/Linux provide reference/query and stdio support; this release has no physical-disk writer for those hosts.

## Release assets: v0.1.0 Preview

`v0.1.0` is a **pre-release** named “HuaiDJ Disk Toolkit 0.1.0 Preview” (published 2026-11-15, 7 assets). These are the filenames, sizes and SHA-256 values reported by the GitHub release; every row except `SHA256SUMS` itself also appears in the attached `SHA256SUMS` file. `release-manifest.json` lists the five package/installer assets.

| Asset | Bytes | SHA-256 |
| --- | ---: | --- |
| [huaidj-disk-toolkit-v0.1.0-windows-x64.zip](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-windows-x64.zip) | 60687357 | `ec0e9807556ddd48724e36f2c7f1a023d22ca8cfd5f71ba8ca39b18b3ef9a9d0` |
| [huaidj-disk-toolkit-v0.1.0-skill.zip](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-skill.zip) | 34367 | `c2069f1c005998e41b19d725db3f52d9ed5cde8fb29c6908f6abbdf8c3e96fcb` |
| [huaidj-disk-toolkit-v0.1.0-source.zip](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/huaidj-disk-toolkit-v0.1.0-source.zip) | 8283121 | `06faac476c5affe2278652d5ea19ab45c7ec352f8f564c3b7240b0a8c48e96cb` |
| [install.ps1](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/install.ps1) | 36179 | `b264fa07d2d73715b47c5bddcb91a5c8c4e69764e7cd0fec41a3ada6f4444b46` |
| [bootstrap.sh](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/bootstrap.sh) | 19903 | `e86381514c3a25e0b617a92c0786e9cdd641a9ad49abb4f66173b435c9b24840` |
| [release-manifest.json](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/release-manifest.json) | 6262 | `45aecf454a742bf9e6b66f0c60e63bf05ee8ac8e700f1efab8ef8e7759cb6993` |
| [SHA256SUMS](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/releases/download/v0.1.0/SHA256SUMS) | 561 | `4a011a1cc2e172dd25ca22d5eb905c82cdcb1779622fc82bff6f4281a9cb67a8` |

## Copy this prompt to your agent

```text
Connect HuaiDJ Disk Toolkit to this agent. First identify the actual host OS and MCP client, and reuse an existing working huaidj-rufus server entry. Do not replace a working configuration just to change its location.

If it is missing, use only repository yutianyu111602-glitch/huaidj-disk-toolkit, fixed tag v0.1.0. Download release-manifest.json, SHA256SUMS and the appropriate saved installer (install.ps1 on Windows; bootstrap.sh on macOS/Linux) from that tag. Verify its SHA-256 against the manifest asset record and SHA256SUMS before running the local file. Do not use a remote execution pipe or fall back to latest/unverified assets.

On Windows use the per-user PowerShell 5.1 installer with Flavor Mcp and the detected supported Client. On macOS/Linux use the saved bash bootstrap for reference/query/stdio only; do not claim physical writes. Supported setup clients are codex, claude-code, claude-desktop, gemini, opencode and vscode. For another client, install RuntimeOnly and return the verified stdio entry instead of guessing its configuration schema.

Preview setup changes, preserve verified backups, and use compare-and-swap before applying this requested registration. Keep conflicting entries unchanged. Do not change auto-approval, workspace trust, UAC or system PATH, and do not force-restart applications.

Verify actual tool discovery in this client and one read-only call, such as list_dj_models with query CDJ. A config listing or isolated SDK test is not client acceptance. If reloading or a new chat is required, report that precisely and leave running applications alone. Report status and tool names without dumping private agent configuration or secrets. This request authorizes connection setup, not disk formatting or writing.
```

See [connection and checksum steps](docs/CONNECT.md). If the fixed release is not available, report that instead of substituting another download.

## Core and supported scope

The Windows adapter uses the real Rufus engine for boot media and Windows storage APIs for formatting. Reference queries cover Windows, macOS and a bounded catalog of DJ players. This release does not provide a native macOS/Linux physical-disk writer.

## What it does

- Identifies physical USB devices and binds operations to hardware identity and capacity.
- Prepares expiring plans for image writing, formatting one partition or reinitializing a whole USB.
- Writes compatible ISO/IMG media with Rufus and independently verifies physical image bytes by SHA-256.
- Formats FAT, FAT32, NTFS, exFAT and UDF through the Windows adapter; reports runtime limitations and refuses ReFS USB formatting.
- Compares filesystems, audio properties, library types, software versions and firmware conditions across 13 researched DJ products, with 32 manufacturer sources.
- Distinguishes desktop main libraries, traditional Device Library and OneLibrary. Provides version-specific export advisories.
- Creates verified, independent export-metadata snapshots and controlled same-media restoration with quarantine and failure rollback.
- Provides CLI/MCP setup helpers and the `huaidj-disk-toolkit` skill.

A feature being implemented, a process starting, a completed write, a matching readback hash and successful playback are separate outcomes. See [support and test scope](docs/SUPPORT.md).

## Common scenarios

| If you want to… | Start here |
| --- | --- |
| Create a bootable Linux or Windows USB | [Prepare an image-writing plan](#prepare-an-image-writing-plan). DD mode needs a partitioned/hybrid image; not every ISO can use DD. |
| Format one partition, or erase and rebuild a whole USB | [Format a partition or reinitialize a USB](#format-a-partition-or-reinitialize-a-usb). |
| Check a filesystem, partition scheme or audio format against a DJ player | [Compare DJ media requirements](#compare-dj-media-requirements). |
| Back up or restore rekordbox USB export metadata | [Preserve rekordbox USB export metadata](#preserve-rekordbox-usb-export-metadata). |
| Connect an agent over MCP or install the Skill | [Copy this prompt to your agent](#copy-this-prompt-to-your-agent) and [MCP and skill](#mcp-and-skill). |
| Use macOS or Linux for read-only planning | [Choose a package](#choose-a-package) and [Core and supported scope](#core-and-supported-scope); there is no physical-disk writer for those hosts. |
| Remove an installation or return to the previous setup | [Uninstall and rollback](#uninstall-and-rollback). |
| See what is tested and what is not | [Tests and acceptance](#tests-and-acceptance). |

## Risks and limits

- **Destructive operations.** Image writing overwrites the selected physical USB; formatting one partition or reinitializing a USB erases everything in that scope. Plans are bound to the physical device identity and capacity, expire and can be used once. Active system/internal/protected disks are refused for writes. Always confirm the device number, capacity, partitions and operation scope at preview time; device numbers and drive letters are not persistent identifiers.
- **Handling the drive.** Close applications that use the drive, including rekordbox, before formatting, snapshot or restore work. Do not unplug the drive during a write. Wait for a final job status; after an image write, run the independent readback verification before ejecting safely. A timed-out privileged launch or `submission-unknown` result is not a safe failure: the USB reservation stays in place until the outcome is resolved, so check status instead of blindly retrying.
- **Validation is not physical acceptance.** Offline tests and CI use synthetic fixtures; Windows storage checks ran on owned isolated VHD files; the GUI receipt is partial. The only recorded real USB write/readback belongs to the preserved **FFEC baseline** native build. The expanded **3bc** build passed build/privacy checks and 53 pure native option/policy tests, but its production execution, Windows ISO dry-run and physical-media acceptance are **NOT_RUN**. Linux boot, internal OS installation, live rekordbox restoration and DJ-player playback are **NOT_RUN**. See [tests and acceptance](#tests-and-acceptance).
- **Compatibility is bounded and sourced.** The bundled catalog covers 13 named DJ products from 32 manufacturer sources (data as of 2026-11-15). Unknown firmware, library state or audio properties remain unknown; an absent model is unconfirmed, not necessarily unsupported. A listed filesystem does not certify a USB controller, encoded audio, database contents or player firmware. M4A alone does not identify AAC versus ALAC. This is not database repair, format conversion or playlist curation.
- **Platform and prerequisites.** Windows x64 is required for physical-disk operations and the desktop; macOS/Linux support reference queries and stdio only. Writing needs Node.js 22.15+ and, on Windows, PowerShell 7 plus the Windows Storage module; physical disk access requires administrator/UAC approval. Clean-machine installs should use the saved, hash-verified `install.ps1`; never pipe a downloaded script to a shell. The desktop does not download runtimes or weaken UAC. The desktop UI offers Traditional Chinese and English in this release.
- **Preview status.** `v0.1.0` is a pre-release with a limited acceptance record. Read the version-specific receipts and do not treat a plan, a process start, a completed write, a matching readback hash and successful playback as the same result.

## Requirements and installation

- Node.js 22.15 or newer.
- Windows x64 for the desktop and physical-disk operations. Windows physical-disk operations also require PowerShell 7 (7.0 or newer) and the Storage module supplied by Windows. The release's .NET 10 desktop runtime is self-contained.
- macOS/Linux are supported for reference queries and stdio only; this release has no physical-disk writer for those hosts.
- Building the native Rufus adapter from a source checkout only: Windows, Visual Studio C++ Build Tools v143 and a Windows SDK. The Windows software package already contains the built adapter. Python 3.11+ and Git are needed only for source-packaging development tasks.

For a quick read-only check from a source checkout, no npm install is needed for these two commands: `node src/cli.mjs dj-models --query CDJ` returns JSON with three matching models (`cdj-2000nxs2`, `cdj-3000`, `cdj-3000x`) plus `asOfUTC`; on Windows, `node src/cli.mjs capabilities` prints the adapter's filesystems and `internalPhysicalDiskWrites: false`. Neither touches a USB device or requests elevation.

To install and link the CLI from a source checkout:

```powershell
npm ci --ignore-scripts
npm link
if (-not (Test-Path config.json)) { Copy-Item config.example.json config.json }
New-Item -ItemType Directory -Path images -Force
huaidj-disk --help
huaidj-disk capabilities
```

After `npm link`, `huaidj-disk dj-models --query CDJ` is the same read-only first success. The release installer does not add `huaidj-disk` to `PATH`; invoke the `cliCommand`/`cliArgs` returned by its JSON result, or open the desktop instead.

The public default image root is `./images`, relative to the project. Add intentional local image roots or neutral aliases to the private `config.json`; it is ignored by Git. Network paths are refused. `huaidj-rufus` remains a compatible CLI alias.

For native boot-media writing, build the adapter using [the build instructions](docs/BUILDING.md), then place the reviewed executable at `bin/rufus-huaidj.exe`. The normal Windows UAC prompt may appear for physical disk operations. Read-only inventory, compatibility queries and local image hashing require no elevation.

## Prepare an image-writing plan

First list devices and inspect the intended physical USB. Device numbers and drive letters are not persistent identifiers.

```powershell
huaidj-disk devices
huaidj-disk details --device <current-device-number>
huaidj-disk inspect --image ./images/linux.iso --sha256 <publisher-sha256>
huaidj-disk prepare --device <current-device-number> --image ./images/linux.iso --sha256 <publisher-sha256> --mode dd
```

Replace bracketed values with the actual inventory and publisher-provided hash. Use the returned plan ID and exact confirmation:

```powershell
huaidj-disk dry-run --plan <plan-id> --confirm <returned-confirmation>
huaidj-disk write --plan <new-plan-id> --confirm <returned-confirmation> --erase
huaidj-disk job --id <job-id> --wait
huaidj-disk verify --device <current-device-number> --image ./images/linux.iso --sha256 <publisher-sha256>
```

A plan expires and can be used once; a dry run consumes its plan. DD mode requires a partitioned/hybrid image. Windows installer ISO handling and native options have their own documented scope; do not infer that every ISO can be written in DD mode.

## Format a partition or reinitialize a USB

```powershell
huaidj-disk prepare-disk --operation format-volume --device <number> --partition <number> --filesystem exFAT --label DJUSB
huaidj-disk prepare-disk --operation initialize-usb --device <number> --partition-style MBR --filesystem FAT32 --label DJUSB
huaidj-disk execute-disk --plan <reviewed-plan-id> --confirm <returned-confirmation> --erase
```

Formatting one partition and erasing the entire USB are different operations. Plans include the exact scope; active system/internal disks are refused for writes. Large FAT32 volumes depend on the selected formatter and its runtime limits. A rejected FAT32 request is never silently changed to exFAT.

## Compare DJ media requirements

```powershell
huaidj-disk formats --platform macos --filesystem ntfs
huaidj-disk dj-models --query CDJ
huaidj-disk dj-model --model cdj-3000
huaidj-disk dj-recommend --models 'cdj-3000,cdj-3000x' --platforms 'windows,macos'
huaidj-disk dj-audio --model cdj-3000 --format wav --sample-rate 96000 --bit-depth 24
huaidj-disk rekordbox-advice --version 7
```

Supply actual firmware with `--firmware 'cdj-3000=1.20'` and the rekordbox version with `--version 6.6.2` when a feature requires them. The reference preserves unknowns and non-exhaustive audio rates. M4A alone does not identify AAC versus ALAC. Filesystem interoperability does not certify a USB controller, encoded audio, database contents or player firmware.

The research data is in `src/data/`; every supported statement has manufacturer references and an as-of timestamp. An absent device is unconfirmed, not necessarily unsupported.

## Preserve rekordbox USB export metadata

```powershell
huaidj-disk export-inspect --root <selected-media-root> --hash
huaidj-disk snapshot-preview --root <selected-media-root>
huaidj-disk snapshot-create --root <selected-media-root> --exporter-version 6.8.7
huaidj-disk restore-preview --snapshot <snapshot-id> --root <same-media-root>
```

Close rekordbox cleanly before taking a snapshot or restoring one. Snapshots include the complete `PIONEER/rekordbox` metadata directory and sidecars. `--analysis` optionally preserves `PIONEER/USBANLZ`; music in `Contents` is neither scanned nor backed up.

Restoration requires the preview ID, exact snapshot digest and confirmation returned by `restore-preview`. It is limited to the same identified Windows USB. Existing export metadata is moved into quarantine before replacement. This version restores metadata only; analysis/music and desktop main libraries are not restored. Presence detection and a successful byte restore are not database repair or DJ-player acceptance.

## MCP and skill

The local stdio entry is:

```text
node /absolute/project/path/src/cli.mjs mcp
```

The server needs no credentials and opens no network listener. It exposes narrow tools for inventory, image/format plans, write/status/readback, sourced compatibility and export snapshots/restoration. Destructive calls require the matching plan and explicit confirmation. No auto-approve list is installed.

The skill is under `skills/huaidj-disk-toolkit`. The public setup helper previews changes by default, preserves existing settings and creates verified backups when explicitly applied. See `huaidj-disk --help` for the current setup commands. Existing agent sessions may need reloading; configuration insertion is not runtime acceptance.

## Uninstall and rollback

v0.1.0 has no dedicated uninstall command. Installation is per-user and does not change system `PATH`.

- **Release runtime:** Restore the client configuration from the original-byte backup named by `backupPath` (under `<config-file>.huaidj-backups`), or remove only the `huaidj-rufus` entry; close the client first and do not overwrite unrelated settings made later. Then delete the installation root returned as `installRoot` (default `%LOCALAPPDATA%\HuaiDJ\DiskToolkit`). If you installed the Skill, delete the single `huaidj-disk-toolkit` folder from the Skill target you chose (default `~/.agents/skills/huaidj-disk-toolkit`).
- **Source checkout:** Remove the global links created by `npm link` (for example with `npm unlink` in the checkout; `npm ls -g` shows the linked package), then delete local `config.json`, `images/` and `state/` if you no longer need them. Snapshots live under `state/snapshots` in the toolkit root; deleting an installed runtime or `state/` also deletes its plans, jobs and snapshots, so keep them if you may still need to restore metadata.
- **Rolling back a disk operation:** There is no undo for erased media. Snapshot restoration only restores `PIONEER/rekordbox` export metadata to the same identified Windows USB; music, analysis data and desktop main libraries are not restored (analysis can be included in a snapshot for preservation only). To roll back the software itself, remove the runtime or links as above and use a separate checkout or install root for another build.

## Tests and acceptance

```powershell
npm test
node tests/mcp-smoke.mjs
```

The recorded v0.1.0 offline suite passed 92 tests with 0 failures ([offline and VHD receipt](tests/acceptance/offline-and-vhd.json)).

| Check | What is established |
| --- | --- |
| Windows storage adapter | FAT/FAT32/NTFS/exFAT/UDF and GPT/MBR checks passed on owned isolated VHD fixtures ([receipt](tests/acceptance/offline-and-vhd.json)). This does not certify a physical USB controller or DJ player. |
| Zorin DD baseline | A real 32 GB USB write and full image-length physical SHA-256 readback matched the image ([receipt](tests/acceptance/zorin-usb-windows.json)). The sanitized receipt refers to the preserved **FFEC baseline** native build. No Linux boot or internal OS installation was performed. |
| Expanded native build | Standard Windows ISO extraction, native format-only/large FAT32 and formatting options are implemented. The installed **3bc** build passed compilation/privacy checks and 53 pure native policy/options tests ([receipt](tests/acceptance/offline-and-vhd.json)); its production execution, Windows ISO dry-run and physical-media acceptance remain **NOT_RUN**. The baseline Zorin result is not acceptance of this expanded build. |
| Desktop | Windows x64 self-contained files compile successfully. Startup, Traditional Chinese layout, recommendation constraints and an unconfirmed format review were observed in the actual GUI ([partial UI receipt](tests/acceptance/desktop-windows-partial.json)); remaining tabs, languages, multi-DPI and desktop write/restore acceptance remain **NOT_RUN**. |
| Export preservation | Isolated metadata snapshot/restore fixtures passed. Live rekordbox GUI, real-media metadata restoration and DJ-player playback remain **NOT_RUN**. |
| Network bootstrap | Offline installer fixtures passed. A separately recorded post-publication Windows `-RuntimeOnly` run installed the fixed release and passed installed CLI and stdio reference checks ([receipt](tests/acceptance/network-install-windows.json)); it did not apply a real client configuration. The receipt notes that its outer validator exited 1 after all ten product commands returned 0, and that the validator (not the installation) was then corrected; host-client reload and physical-write acceptance remain separate. |

Booting Linux, installing an internal OS and physical DJ-player playback remain separate acceptance stages. See [native scope](docs/NATIVE_API.md), [support boundaries](docs/SUPPORT.md) and the sanitized receipts under `tests/acceptance/`.

Do not run physical-media tests on an unspecified drive. Offline CI does not format runner disks or request elevation. A `submission-unknown` result keeps the USB reservation while the launch outcome is unresolved.

## Help and feedback

Use [GitHub Issues](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/issues) to report a problem or ask a usage question. Include the toolkit version (`huaidj-disk --version`), the operation and command shape, the final job status and a redacted error. Remove personal paths, disk serial numbers, usernames, machine names, credentials, attachments containing music or OS images, and unrelated agent configuration; see [support and validation boundaries](docs/SUPPORT.md).

For deeper detail, read [connection and checksums](docs/CONNECT.md), [architecture and upstream choices](docs/ARCHITECTURE.md), [native automation contract](docs/NATIVE_API.md), [support boundaries](docs/SUPPORT.md), [building](docs/BUILDING.md) and [distribution](docs/DISTRIBUTION.md).

## Contributing

Use [GitHub Issues](https://github.com/yutianyu111602-glitch/huaidj-disk-toolkit/issues) for bugs and proposals. For a change that affects write behaviour, confirmation semantics, release assets or compatibility claims, describe the scope in an issue before opening a pull request.

- Run `npm test` and `node tests/mcp-smoke.mjs` for bridge changes; native changes also need the compile and option-test steps in [building](docs/BUILDING.md). Tests must stay offline and use synthetic fixtures; never run destructive tests on a real drive.
- Keep compatibility statements tied to dated manufacturer sources in `src/data/`. Unknown or unverified states stay unknown or `NOT_RUN`.
- Update both `README.md` and `README.zh-CN.md` when user-facing behaviour, commands or limits change.
- Changes are distributed under the project's GPL-3.0-or-later license; preserve [third-party notices](THIRD_PARTY_NOTICES.md) and the corresponding-source obligations described in [distribution](docs/DISTRIBUTION.md).

## License and upstream

© 2026 坏DJ.

The main project is **GPL-3.0-or-later**. Commercial use and distribution are permitted subject to its terms. Rufus and other third-party notices are preserved; this is an independent derivative, not an official Rufus release. See [LICENSE](LICENSE), [third-party notices](THIRD_PARTY_NOTICES.md), [licensing](docs/LICENSING.md) and [architecture/alternatives](docs/ARCHITECTURE.md).

Private configuration, snapshots, agent backups, runtime copies and OS images are excluded from the public source package. Binary distributions must include the exact corresponding source and build information. See [distribution](docs/DISTRIBUTION.md).
