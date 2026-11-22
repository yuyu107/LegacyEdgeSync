# LegacyEdgeSync v1.1.0-test2 — 更新记录

发行类型：**Pre-release**。相关发布：[v1.1.0-test2](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.1.0-test2)。

## 相比 v1.1.0-test1

- 新增 **Windows 7 SP1 x64** 运行支持；修正 Win7 上“不是有效的 Win32 应用程序”的旧构建问题（EXE/DLL 子系统最低版本和启动器 OS 检测）。
- 沿用 Stage15 的四通道同步修复核心，兼容 Windows 7 的 `0x49` 与 Windows 8.1 的 `0x45` 请求头候选偏移。
- 继续对 Stable `109.0.1518.140`、Beta `109.0.1518.55`、Dev `109.0.1518.12`、Canary `109.0.1518.0` x64 构建实施严格校验，依据实际 `appVer` 长度作等长替换；未知构建拒绝修补。
- 新增 Windows 7 Edge 安装器本地生成工具作为第二个附件；Stable 使用原版，Beta/Dev 修改通道标识，Canary 额外适用用户级安装配置。
- **不使用 VXKex**；不更改系统版本报告；不永久替换 Edge 的磁盘 DLL。
- 公开安装器工具不包含微软原版在线安装器，也不提供修改过的微软 EXE。

## 实际验证状态

已收到 Win7 SP1 x64 和 Win8.1 x64 四通道、共 8 组同步成功的实机反馈。尚未完成全部双向跨设备、重启后长期运行、卸载及不同账户网络条件的回归。新四通道包不支持 32 位架构；历史 x86 Stable 兼容研究仍保留在 [v1.0](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.0)。

## 文件与源码

`LegacyEdgeSync-v1.1.0-test2-Win7-Win81-x64-MultiChannel.zip` 中附带 Stage15 对应核心 EXE/DLL、启动脚本、完整源代码及构建说明；这不等于仓库 `src/x64/` 的历史文件已经自动同步为本版源码。下一步可单独整理 `src/multichannel/` 以减少源代码版本歧义。

[发布说明](RELEASE-v1.1.0-test2.md) · [回归清单](TESTING-v1.1.0-test2.md) · [安装工具](EDGE109-WIN7-CHANNEL-INSTALLER.md)
