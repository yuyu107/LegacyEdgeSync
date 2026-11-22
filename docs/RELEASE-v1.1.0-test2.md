# LegacyEdgeSync v1.1.0-test2 — Windows 7 / 8.1 Edge 109 四通道支持

> **Pre-release / 实验性测试版。** 本次发布包含 **两个独立 ZIP 附件**：云同步修复器，以及 Windows 7 上的 Edge 预览通道安装器本地生成工具。保留 [v1.0 正式版](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.0) 和 [v1.1.0-test1](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.1.0-test1) 历史版本。

## 更新内容

- **同步修复扩展至 Windows 7 SP1 x64**：继 test1 的 Windows 8.1 x64 四通道支持后，沿用 Stage15 在 Win7 实测成功的 EXE/DLL，同时保留 Win8.1 支持。修复器不需要 VXKex。
- **精确支持四个 Edge 109 构建**：Stable `109.0.1518.140`、Beta `109.0.1518.55`、Dev `109.0.1518.12`、Canary `109.0.1518.0`，均为 **x64**。
- **按构建精确校验 + 等长版本替换**：同时处理研究中记录的 Win7 `0x49` 与 Win8.1 `0x45` 请求头偏移，不对其他构建盲目修改。
- **提供 Win7 安装器本地生成工具**：用户自行提供特定旧版微软在线安装器；工具进行哈希校验，生成 Beta / Dev / Canary 通道测试副本。**Release 不包含微软安装器 EXE，也不包含浏览器包体。**

## 下载附件（两个包）

| 附件 | 用途 | 适用范围 |
| --- | --- | --- |
| `LegacyEdgeSync-v1.1.0-test2-Win7-Win81-x64-MultiChannel.zip` | 四通道同步修复工具，内附源码、启动和诊断脚本 | Windows 7 SP1 x64 / Windows 8.1 x64，指定 Edge 109 x64 构建 |
| `Edge109-Win7-ChannelInstaller-v0.1.0-test1-LocalGenerator.zip` | **本地生成** Beta / Dev / Canary 在线安装器；Stable 直接使用未修改的原版 | 已在 Windows 7 SP1 x64 上验证安装方案；自备受支持的特定源文件 |

**请完整解压 ZIP 后使用，不要混用 test1 / test2 / Stage15 的程序文件。**

## 旧版 Edge 在线安装器来源（第三方）

- **下载页面：** [360 软件宝库 — Microsoft Edge](https://baoku.360.cn/qbfl/2000000973.html?channel=9510140)
- **网页标注版本：** `115.0.1901.188`（网页内容可能更新）。
- **生成器要求的原始文件：** `Microsoft Edge_115.0.1901.188.exe`，**1,600,888 字节**，SHA-256：`902725628d7b3b15ca445015fcb3d05f6abda631cb6cc0ac99d2e5292717a7a9`。

> 注意：360 软件宝库是**第三方下载来源，不是 Microsoft 官方下载地址**。我们核对了页面标注的版本号，但**尚未验证该网页当前实际下载的 EXE 与生成器白名单文件字节相同**。下载后请先检查文件 SHA-256；不匹配则不要尝试强制修改或跳过校验。安装器文件名中的 115 不代表在 Win7 最终一定安装 Edge 115，实际由更新服务决定。

## 同步实机反馈

| 通道 | 指定构建（x64） | Windows 7 SP1 x64 | Windows 8.1 x64 |
| --- | --- | --- | --- |
| Stable | `109.0.1518.140` | 已反馈同步成功 | 已反馈同步成功 |
| Beta | `109.0.1518.55` | 已反馈同步成功 | 已反馈同步成功 |
| Dev | `109.0.1518.12` | 已反馈同步成功 | 已反馈同步成功 |
| Canary | `109.0.1518.0` | 已反馈同步成功 | 已反馈同步成功 |

目前共有 **8 组系统×通道组合**得到同步成功反馈，尚未完成全部账号、网络、跨设备双向同步及长期稳定性测试。此矩阵不是对其他 Edge 109 构建或其他 Windows 架构的通用承诺。

## 使用概要

**同步修复：** 先关闭所有 Edge 进程，执行 `00-检查四通道.cmd`，再运行 `01-启动Stable.cmd` ～ `04-启动Canary.cmd` 中对应的通道。进入 `edge://sync-internals/` 检查 `Server Connection`、`Last Synced`，并运行 `05`～`08` 状态脚本查看 `stage`、`hits`、`patched`。`patched>0` **并不单独证明云端同步成功**。

**安装器生成：** 将名称为 `Microsoft Edge_115.0.1901.188.exe`、SHA-256 为 `902725628d7b3b15ca445015fcb3d05f6abda631cb6cc0ac99d2e5292717a7a9` 的原始微软安装器放入生成器目录，运行 `00-生成Beta_Dev_Canary安装器.cmd`，生成结果保存在 `Generated/`。这里只支持该已核对的源文件；文件名含 115 **不代表服务器最终安装 Edge 115**，实际提供版本由微软服务器决定，不能保证未来仍可下载 109。

**Canary 特别说明：** 本地生成版本除通道 GUID 外，还使用 `appname=Microsoft Edge Canary` 和 `needsadmin=false` 用户级安装配置。Win7 的四通道安装成功来自此前实机反馈，但**完整卸载流程尚未全部验证**。

## 安全、签名和分发边界

- 生成的 Beta / Dev / Canary 在线安装器**修改了原文件的签名属性，微软 Authenticode 签名失效**。不能将这些副本称为“微软官方签名安装器”；如被安全软件阻止，不建议关闭安全保护强制运行。
- 生成器工具本身**不打包微软 EXE**，不会自动执行安装器，不使用 VXKex，也不要求伪装 Windows 版本。
- 同步工具通过进程内存 Hook 运行，可能出现浏览器崩溃、同步异常或数据变化。推荐隔离虚拟机、快照和专用测试账户；勿同步真实密码、支付信息或重要云端数据。
- Edge 109 **已停止安全更新**；本工具既不提供安全补丁，也不保证未来同步服务保持兼容。
- 本次新四通道包**不支持 x86**，Windows 7 / 8.1 x86 或 Edge x86 用户请参阅 [v1.0 的既有支持范围](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.0)，不要使用本包替代原方案。

## SHA-256（整包）

```text
8b9a74c64d22cd55b7d4a0b6d3ad9b806e66875e605bdea6f7609e8bb126a2b2  LegacyEdgeSync-v1.1.0-test2-Win7-Win81-x64-MultiChannel.zip
c4878d97fbe6f530d458ef693e854599976c2209b89241e93c7a1e141f3eeb2b  Edge109-Win7-ChannelInstaller-v0.1.0-test1-LocalGenerator.zip
```

项目：[GitHub 仓库](https://github.com/yuyu107/LegacyEdgeSync) · [Issues 反馈](https://github.com/yuyu107/LegacyEdgeSync/issues)。提交问题请提供脱敏后的 Windows 版本、Edge 完整版本与架构、通道、脚本输出和错误码，**不要上传账户令牌、密码、同步原始请求或包含私人资料的配置文件**。
