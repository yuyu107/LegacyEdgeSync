# Releases / 版本索引

> **最新预发布：[v1.1.0-test2](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.1.0-test2)**，2026-11-23 前后已公开。**最新正式版：[v1.0](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.0)**。不要把 Pre-release 当成经过完整稳定性或安全审核的正式产品。

| Tag | 状态 | 主要内容 |
| --- | --- | --- |
| [`v1.1.0-test2`](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.1.0-test2) | **已发布 Pre-release** | Win7 SP1 / Win8.1 x64 的 Edge 109 四通道同步；配套 Win7 安装器本地生成工具 |
| [`v1.1.0-test1`](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.1.0-test1) | 已发布 Pre-release | Win8.1 x64 四通道首次同步适配 |
| [`v1.0`](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.0) | **已发布正式 Release** | Edge 109 Stable 109.0.1518.140 历史 x86/x64 构建，具体环境见原测试记录 |
| [`v0.3-test7`](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v0.3-test7) | 已发布 Pre-release | 历史双架构启动与 Win7/8.1 Hook |
| [`v0.1-test3`](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v0.1-test3) | 已发布 Pre-release | 最初 Win7 x64 同步兼容实验 |

## v1.1.0-test2 两个公开附件

- [LegacyEdgeSync-v1.1.0-test2-Win7-Win81-x64-MultiChannel.zip](https://github.com/yuyu107/LegacyEdgeSync/releases/download/v1.1.0-test2/LegacyEdgeSync-v1.1.0-test2-Win7-Win81-x64-MultiChannel.zip) — Win7 SP1 / Win8.1 x64 四通道同步修复，附源码与状态脚本。
- [Edge109-Win7-ChannelInstaller-v0.1.0-test1-LocalGenerator.zip](https://github.com/yuyu107/LegacyEdgeSync/releases/download/v1.1.0-test2/Edge109-Win7-ChannelInstaller-v0.1.0-test1-LocalGenerator.zip) — Win7 在线安装器的通道配置本地生成工具，**不包含微软 EXE**。

## 文档

- [本次 Release 原文](RELEASE-v1.1.0-test2.md) · [更新记录](CHANGELOG-v1.1.0-test2.md) · [兼容性与回归](TESTING-v1.1.0-test2.md)
- [Win7 通道安装器说明与第三方参考来源](EDGE109-WIN7-CHANNEL-INSTALLER.md) · [常见问题](FAQ-v1.1.0-test2.md)
- [SHA-256](SHA256SUMS-v1.1.0-test2.txt)
- [v1.0 历史发行说明](RELEASE-v1.0.md) · [历史回归清单](TESTING-v1.0.md)

**边界：** v1.1.0-test2 四通道仅支持指定 x64 构建。实机同步反馈不等于完整跨设备双向验证或长期稳定性承诺；Edge 109 不会因此获得新安全更新。
