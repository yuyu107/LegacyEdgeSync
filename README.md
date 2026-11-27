# LegacyEdgeSync

**Windows 7 / Windows 8.1 上 Microsoft Edge 109 云同步兼容性研究工具**  
*Experimental Microsoft Edge 109 sync compatibility fix for legacy Windows.*

[![Release](https://img.shields.io/github/v/release/yuyu107/LegacyEdgeSync?label=release)](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.1.0-test2)
[![Windows](https://img.shields.io/badge/Windows-7%20%2F%208.1-blue)](#兼容性与验证情况)
[![Architectures](https://img.shields.io/badge/Edge-x86%20%2F%20x64-blue)](#兼容性与验证情况)
[![Experimental](https://img.shields.io/badge/status-experimental-orange)](#注意事项和已知问题)

> [!WARNING]
> **本项目是实验性兼容性研究，未完成安全审计，也不能替代受安全支持的浏览器。** 当前新测试包仅针对四个明确列出的 Edge 109 x64 构建；历史 v1.0 支持 Stable 的指定 x86/x64 构建。Edge 109 已停止安全更新；请在隔离虚拟机中使用测试账户，勿同步真实密码或支付信息。360 曾对启动器报告启发式风险，尚无厂商复核结论。


> [!IMPORTANT]
> **最新测试版：[`v1.1.0-test2`](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.1.0-test2) 已发布（Pre-release）。** Windows 7 SP1 x64 / Windows 8.1 x64 的四个指定 Edge 109 构建均收到云同步成功的实机反馈。仍保留 [v1.0 正式版](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.0) 供旧版 x86/x64 Stable 用户使用。发布不等于获得安全认证。

## 下载当前版本

| 附件 | 系统与用途 |
| --- | --- |
| **[v1.1.0-test2 四通道同步修复包](https://github.com/yuyu107/LegacyEdgeSync/releases/download/v1.1.0-test2/LegacyEdgeSync-v1.1.0-test2-Win7-Win81-x64-MultiChannel.zip)** | **Win7 SP1 x64 / Win8.1 x64**；Stable、Beta、Dev、Canary 四个精确 Edge 109 x64 构建 |
| **[Windows 7 通道安装器本地生成工具](https://github.com/yuyu107/LegacyEdgeSync/releases/download/v1.1.0-test2/Edge109-Win7-ChannelInstaller-v0.1.0-test1-LocalGenerator.zip)** | 自备并校验旧版微软在线安装器，离线生成 Beta/Dev/Canary 的通道安装器测试副本；公开 ZIP **不含微软原始 EXE** |
| [v1.1.0-test1](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.1.0-test1) | 历史 Win8.1 x64 四通道预发布版 |
| [v1.0 Stable 历史兼容包](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.0) | Edge 109.0.1518.140 x86/x64 的历史兼容方案；请核对原版本的测试矩阵 |

最新测试版的具体适配范围：

| Edge 通道 | 指定 x64 构建 | Windows 7 SP1 x64 | Windows 8.1 x64 |
| --- | --- | --- | --- |
| Stable | `109.0.1518.140` | 已反馈同步成功 | 已反馈同步成功 |
| Beta | `109.0.1518.55` | 已反馈同步成功 | 已反馈同步成功 |
| Dev | `109.0.1518.12` | 已反馈同步成功 | 已反馈同步成功 |
| Canary | `109.0.1518.0` | 已反馈同步成功 | 已反馈同步成功 |

**注意：** 以上 8 组是特定环境实机反馈，并非长期稳定性或跨设备双向同步的保证；新四通道包不支持 x86、未知构建或原有配置直接修复。它使用独立测试配置，可能与已有 Edge 用户数据分离。

### v1.1.0-test2 简要使用步骤

1. 先在可恢复快照的 Win7/Win8.1 x64 虚拟机中安装相应的 Edge 109 **x64** 指定构建，不启用系统版本伪装。
2. **完整解压**同步修复 ZIP，关闭所有 Edge 进程，运行 `00-检查四通道.cmd`。
3. 选择对应的 `01-启动Stable.cmd`、`02-启动Beta.cmd`、`03-启动Dev.cmd` 或 `04-启动Canary.cmd`。
4. 使用专用测试账户打开 `edge://sync-internals/`，观察 `Server Connection`、`Last Synced`，并运行对应的状态检查脚本确认 `patched>0`。使用测试收藏夹进行实际双端验证。

Win7 上安装 Beta/Dev/Canary 的步骤见 [本地安装器生成说明](docs/EDGE109-WIN7-CHANNEL-INSTALLER.md)，第三方旧安装器参考来源：[360 软件宝库](https://baoku.360.cn/qbfl/2000000973.html?channel=9510140)。**该页面不是 Microsoft 官网**，请严格校验下载文件 SHA-256；生成的修改版安装器不再具有有效的原始微软签名。

[完整 Release 正文](docs/RELEASE-v1.1.0-test2.md) · [更新记录](docs/CHANGELOG-v1.1.0-test2.md) · [实机回归记录](docs/TESTING-v1.1.0-test2.md) · [常见问题](docs/FAQ-v1.1.0-test2.md) · [校验值](docs/SHA256SUMS-v1.1.0-test2.txt)

**发布附件 SHA-256（本地发布基线文件）：**

```text
8b9a74c64d22cd55b7d4a0b6d3ad9b806e66875e605bdea6f7609e8bb126a2b2  LegacyEdgeSync-v1.1.0-test2-Win7-Win81-x64-MultiChannel.zip
c4878d97fbe6f530d458ef693e854599976c2209b89241e93c7a1e141f3eeb2b  Edge109-Win7-ChannelInstaller-v0.1.0-test1-LocalGenerator.zip
```

## 项目解决什么问题？

Edge 109 虽可在旧版 Windows 上启动和登录 Microsoft 账户，但在项目的指定测试环境中，同步服务发现请求返回过 `404`；直接指定同步地址后，服务器又返回 `UPGRADE_CLIENT`，要求客户端版本 133 或更高。

LegacyEdgeSync 在启动浏览器时使用 `--sync-url` 指定测试可用的服务地址，并通过**针对指定构建的进程内 Hook**，在符合严格条件时修改 `X-AFS-ClientInfo` 请求头里的 `appVer` 字段。该方式**不会升级浏览器或为它提供安全补丁**，也不会永久替换磁盘上的 `msedge.dll`。

详细背景：[同步故障与修复原理](docs/WHY-SYNC-FIX.md) · [研究记录](docs/RESEARCH.md) · [为什么暂不采用扩展内核路线](docs/WHY-NOT-EXTENDED-KERNEL.md)。

## v1.0 历史版使用方法（x86 / x64）

1. 使用 **Windows 7 SP1 / Windows 8.1** 的测试环境，安装 **Edge 109.0.1518.140** 对应 x86 或 x64 版本；建立虚拟机快照。
2. 从 Release 下载并**完整解压 ZIP**，不要只复制根目录的 `LegacyEdgeSync.exe`。旧文件夹名 `Win7-x86/`、`Win7-x64/` 是按 **Edge 架构**区分，而非限制在 Win7 运行。
3. 运行 `04-Check-Package.cmd` 检查双架构组件（**不需要已安装 Edge，也不会执行注入**）。
4. 运行 `03-Diagnose-Architecture.cmd`，确认程序识别到的 Edge 文件版本、PE 架构及匹配的子程序。
5. 完全关闭 Edge 和后台 `msedge.exe` 进程，然后运行 **`00-LegacyEdgeSync-Menu.cmd`**。先选择**独立测试配置**模式，使用测试 Microsoft 账户。
6. 打开 `edge://sync-internals/`，同时观察 `02-Show-Status.cmd` 的 `hits`、`patched`、`skipped`；再用专用测试收藏夹验证跨设备变化。
7. 如需使用原有配置，请先退出全部 Edge，通过 `06-Backup-Original-Profile.cmd` 备份，再运行 `05-Launch-Normal.cmd` 并输入大写 `YES`。云端同步操作不能靠本地备份自动撤销。

| 根目录脚本 | 作用 |
| --- | --- |
| `00-LegacyEdgeSync-Menu.cmd` | 统一菜单、自动选 x86/x64 |
| `01-Launch-Test.cmd` | 独立配置模式 |
| `02-Show-Status.cmd` | 查看修复状态及计数 |
| `03-Diagnose-Architecture.cmd` | 诊断实际 Edge 架构与版本 |
| `04-Check-Package.cmd` | 校验整包子程序和 DLL 是否齐全 |
| `05-Launch-Normal.cmd` | 使用原有 Edge 配置，需确认 |
| `06-Backup-Original-Profile.cmd` | 备份现有 Edge 配置 |
| `07-How-To-Stop.cmd` | 查看停止与恢复说明 |
| `08`–`10` 语言测试脚本 | 分别检查简体中文、繁體中文和 English |

**命令行语言切换示例：**

```cmd
LegacyEdgeSync.exe --diagnose --lang=zh-CN
LegacyEdgeSync.exe --diagnose --lang=zh-TW
LegacyEdgeSync.exe --diagnose --lang=en
```

不指定 `--lang` 时按 Windows 当前用户界面语言选择。完整说明见 [多语言功能](docs/MULTILINGUAL.md)。

## v1.0 历史兼容性与验证情况

以下只记录历史 v1.0 的状态；新四通道版本的验证情况请以 [v1.1.0-test2 回归清单](docs/TESTING-v1.1.0-test2.md) 为准。早期版本的实测成果与 v1.0 整合包的回归状态应明确区分。v1.0 源自 v0.3-test8，新增 x64 有界自适应识别，但尚未完成新 DLL 的 Windows 实机回归。

| 操作系统 / Edge 架构 | 已记录的实验结果 | v1.0 整包状态 |
| --- | --- | --- |
| Win7 SP1 x86 + Edge x86 | 三路径 Hook 修改成功，云同步连接恢复；正常配置模式曾反馈成功 | **待回归** |
| Win7 SP1 x64 + Edge x64 | 原 `0x49` 路径云同步成功，含部分跨设备收藏夹测试 | **自适应 x64 Hook 待回归** |
| Win8.1 x64 + Edge x64 | v0.3-test6 的 `0x45` 路径 `hits=14`、`patched=14`、`SYNCER_OK` | **自适应 x64 Hook 待回归** |
| Win7 x64 + Edge x86 | 不应按系统位数误选 Hook；尚无完整同步验证 | 待测试 |
| Win8.1 x86 + Edge x86 | 尚未测试 | 暂缓 |

`v1.0` **已发布不等于已完成稳定性回归**。目前尚不能保证首次请求竞争条件、重启后的长期稳定性、所有语言、所有数据类型和其他 Edge 构建。建议先在已有 Win7/Win8.1 虚拟机中回归，不必仅为此专门安装 Win8.1 x86。

判断成功不能只看 `INSTALLED`：还要有 `patched > 0`、正常服务端响应和实际跨设备数据一致性。

## 注意事项和已知问题

- **可能触发安全软件告警。** 360 曾将 x86/x64 启动器检测为 `HEUR/QVM20.1` 系列风险。检测尚未经过厂商复核，**不能保证为误报**。不建议关闭安全软件或绕过隔离强制运行。
- **存在注入与内存 Hook 风险。** 运行时修改机器码可能引起兼容性问题、时序竞争或崩溃；只对已校验的指定版本执行目标修复。
- **Edge 109 不再接受安全更新。** 恢复同步不等于使浏览器变得安全。强烈建议测试账户、虚拟机与无敏感数据配置。
- **原有配置模式涉及数据风险。** 云同步可能传播修改和删除；本地备份不能撤销云端状态。
- **账户头像可能无法显示。** 这是已记录但尚未解决的独立问题。
- **服务端行为可能变化。** 今天能够同步，不保证未来持续有效。

反馈请到 [Issues](https://github.com/yuyu107/LegacyEdgeSync/issues)，提供 Windows 版本、Edge 架构与完整版本、运行模式、脱敏后的 Hook 计数和同步状态；不要公开邮箱、账号标识、同步令牌、配置文件、NetLog 或内存转储。

## 源码和文档

| 目录或文档 | 内容 |
| --- | --- |
| [`src/unified/`](src/unified/) | 自动架构识别与诊断入口源码 |
| [`src/x86/`](src/x86/) | x86 启动器与三路径 Hook 源码 |
| [`src/x64/`](src/x64/) | 当前 main 仍主要保存 v0.3-test7 双偏移 Hook 源码；v1.0 自适应 Hook 新源码待同步（已包含在另行整理的源码包） |
| [`src/`](src/) | 历史版 x64 v0.2-test3 源码 |
| [`docs/RELEASE-v1.0.md`](docs/RELEASE-v1.0.md) | 当前 Release 正文归档 |
| [`docs/TESTING-v1.0.md`](docs/TESTING-v1.0.md) | 未完成的回归测试清单 |
| [`docs/RESEARCH.md`](docs/RESEARCH.md) | 同步请求研究记录 |
| [`docs/RELEASES.md`](docs/RELEASES.md) | 版本与历史文档索引 |

**GitHub `main` 是源码仓库，不包含运行包里的编译后 EXE/DLL。** 根目录 CMD 脚本需要与 Release 完整 ZIP 中的二进制文件配合使用。

## 许可证与声明

本项目中作者拥有授权权利的原创源代码、脚本及文档，采用 **[MIT License](LICENSE)**。版权所有 © 2026 yuyu107。使用、修改、复制、分发或再发布本项目原创内容时，请保留原始版权声明和 MIT 许可文本。

**第三方内容不属于本项目 MIT 授权范围：** Microsoft Edge 浏览器、`msedge.dll`、微软在线安装器、微软提供的翻译/同步服务、其他第三方组件及其商标等仍受各自权利人许可约束。仓库的 MIT 许可不代表微软对第三方程序或修改版安装器授予再分发权。

本项目是非官方、独立的兼容性研究，与 Microsoft 无隶属或官方支持关系；MIT 许可不代表软件获得安全审计或官方支持。

---

### English summary

**LegacyEdgeSync v1.1.0-test2** is the latest experimental pre-release for four specific Edge 109 x64 channel builds on Win7 SP1 / Win8.1 x64. **LegacyEdgeSync v1.0** remains a published **experimental release** for Microsoft Edge **109.0.1518.140** on Windows 7 / 8.1. It selects x86/x64 hooks by the browser's actual PE architecture and includes an adaptive x64 request-header locator.

Earlier components demonstrated sync recovery on Win7 x86, Win7 x64, and Win8.1 x64. **The v1.0 adaptive bundle has not completed Windows runtime regression**; Win8.1 x86 remains untested. This tool is not a browser security update and has not passed a security audit; some launchers were flagged by antivirus heuristics.

[Download v1.1.0-test2](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.1.0-test2) · [Historical v1.0](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.0) · [Sources](src/) · [Issues](https://github.com/yuyu107/LegacyEdgeSync/issues)
