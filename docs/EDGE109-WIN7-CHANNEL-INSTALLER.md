# Windows 7 Edge 109 四通道安装器本地生成方案

配套附件：[**Edge109 Win7 Channel Installer v0.1.0-test1**](https://github.com/yuyu107/LegacyEdgeSync/releases/download/v1.1.0-test2/Edge109-Win7-ChannelInstaller-v0.1.0-test1-LocalGenerator.zip)。

## 使用场景

新版 Edge 在线安装器曾在 Windows 7 因 `PackageIdFromFullName` 等 Windows 8+ AppModel API 依赖无法直接运行。实验选择 **能在 Win7 运行的旧版在线安装器**，通过修改其内部安装目标配置生成预览通道安装器；**不使用 VXKex，不伪装 Windows 版本**。微软服务端决定最终下载的浏览器构建，不能保证以后仍提供历史 Edge 109。

## 原始安装器来源与校验

- 第三方参考页面：[360 软件宝库 — Microsoft Edge](https://baoku.360.cn/qbfl/2000000973.html?channel=9510140)，网页曾标注 `115.0.1901.188`。
- **并非 Microsoft 官方下载来源**；网页列出的版本不等于已核验其实际下载的字节内容。
- 必须自行持有 `Microsoft Edge_115.0.1901.188.exe`，文件大小 **1,600,888 B**，SHA-256：

```text
902725628d7b3b15ca445015fcb3d05f6abda631cb6cc0ac99d2e5292717a7a9
```

不匹配则不要跳过检查，也不要尝试将其他版本强行套用该补丁。

## 操作步骤

1. 仅在可恢复快照的 Windows 7 SP1 x64 测试机使用，不启用 VXKex 或“报告其他 Windows 版本”。
2. 完整解压安装器本地生成工具，把经过 SHA-256 校验的源 EXE 放到工具目录（保持文件名），也可拖动到生成脚本上。
3. 运行 `00-生成Beta_Dev_Canary安装器.cmd`。脚本使用 Win7 的 PowerShell 2.0 和 .NET，不下载浏览器，也不自动运行安装。
4. 在 `Generated/` 获取 Beta、Dev、Canary 三个实验 EXE；Stable 使用**未经修改的原始安装器**。
5. 逐个测试安装，确认 `edge://settings/help` 的通道、版本、x64 架构与“程序和功能”中的卸载入口。

| 通道 | 目标构建（之前的 Win7 实机反馈） | 修改方式 |
| --- | --- | --- |
| Stable | `109.0.1518.140` | 不修改源安装器 |
| Beta | `109.0.1518.55` | 更改 `MSEDGE_appguid` |
| Dev | `109.0.1518.12` | 更改 `MSEDGE_appguid` |
| Canary | `109.0.1518.0` | 更改 `MSEDGE_appguid`、`appname=Microsoft Edge Canary` 和 `needsadmin=false` |

生成器会校验源文件及输出字节，使之对应此前成功的 Stage14 / Canary-fix1 实验构建；**但新脚本本身尚未经过 Win7 实机完整回归**。

## 风险与限制

- 修改 Authenticode 签名属性导致原始微软数字签名失效；生成副本不得描述为微软官方可信签名安装器。若安全软件拦截，不建议关闭防护强制运行。
- 本工具**不提供**微软 EXE、浏览器包体、VXKex 或内核补丁。旧版在线安装器是否仍能从微软服务器取得目标构建不受本项目保证。
- 不能把安装成功当成同步成功；云同步功能需另外使用 [LegacyEdgeSync v1.1.0-test2](RELEASE-v1.1.0-test2.md)，其四通道修复仅支持 Windows 7/8.1 x64。
- Windows 7 上 Edge 109 已结束安全维护，建议只在隔离环境使用专用测试账户，不同步密码、支付资料或重要数据。

[返回版本索引](RELEASES.md)
