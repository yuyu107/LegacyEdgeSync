# LegacyEdgeSync v1.1.0-test2 常见问题

### Win7 打开 v1.1.0-test1 提示“不是有效的 Win32 应用程序”？

旧版 test1 针对 Win8.1 x64，PE 子系统及操作系统检查不兼容 Win7。请改用 [v1.1.0-test2](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.1.0-test2) 的 x64 包，不要只修改 EXE 文件头或混用 DLL。

### 32 位 Windows 7 / Windows 8.1 能运行新四通道包吗？

不能。test2 新四通道修复器只适配 **Windows x64 + Edge x64**。历史 x86 Stable 研究仍可参考 [v1.0](https://github.com/yuyu107/LegacyEdgeSync/releases/tag/v1.0) 的实际验证矩阵。

### 为什么安装工具要求名为 115 的原版在线安装器？

`115.0.1901.188` 是本地生成工具校验的**安装器文件构建**，不代表最终浏览器一定是 115。实际安装版本由服务器依据通道及 Windows 环境决定。请核对 [原始安装器 SHA-256](EDGE109-WIN7-CHANNEL-INSTALLER.md)，不要跳过校验。

### 为什么 Canary 曾报错 33？

之前仅改了 Canary 通道 GUID，仍保留 Stable 的安装名称与管理权限偏好。后续实验同时调整 `appname` 和 `needsadmin=false` 后收到成功安装反馈；具体根因仍以更多日志验证为准。

### 为什么生成的安装器不再有有效 Microsoft 数字签名？

该实验修改了原 EXE 的签名属性区域，破坏原有 Authenticode 信任链。工具不会绕过安全软件拦截，公开包也不包含被修改的微软 EXE。

### 运行修复器后头像显示异常、或者“已安装”但还没同步？

账户头像问题与云同步修复不同；`stage=INSTALLED` 或 `patched>0` 不等于数据同步完成。请在 `edge://sync-internals/` 检查服务端连接和最后同步时间，再用专用测试收藏夹进行实际数据验证。

### 可以直接修复已有 Edge 配置吗？

本版四通道包**使用独立的测试配置目录**，不直接覆盖已有配置。不要把测试成功理解为原有所有收藏夹、密码和设备历史都已恢复。

### 会恢复 Edge 109 的安全更新吗？

不会。本项目是实验性兼容工具，不能替代仍获安全支持的浏览器。建议使用隔离虚拟机、专用测试账户，不同步敏感资料。

[返回项目首页](../README.md)
