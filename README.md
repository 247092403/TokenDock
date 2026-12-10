# TokenDock

TokenDock 是 Windows x64 任务栏用量小组件。它在两列数字中显示 ChatGPT（Codex）账号的 5 小时和每周剩余额度，以及 DeepSeek API 账户的余额。

[下载 v2.1.0 Windows x64 便携版](https://github.com/247092403/TokenDock/releases/tag/v2.1.0)

## 使用方法

1. 下载 `TokenDock-2.1.0-windows-x64.zip`，完整解压后运行 `TokenDock.exe`。
2. Codex 额度使用当前 Windows 用户已有的 Codex 登录。如需显示 DeepSeek 余额，右键小组件，选择 **设置 → DeepSeek API Key...**，输入自己的 DeepSeek API 密钥。
3. 双击某列可立即刷新该服务。右键可开关各服务，调整刷新间隔、任务栏位置和置顶状态。

查询失败时，最近一次成功数据显示为带 `*` 的数字。把鼠标移到数字上可以查看详情。首次运行且还没有查询结果时会显示 `—`。

## 数据和诊断

便携包由程序、说明和许可证组成。登录状态和密钥由各自的 Windows 用户在本机设置。DeepSeek 密钥保存在 Windows 凭据管理器和当前用户的加密存储中。换电脑后请重新配置。

程序自检命令为 `TokenDock.exe --self-check`。诊断模式可用 `TokenDock.exe --diagnose` 启动。

## 上游与许可证

TokenDock 基于 [CodeZeno/Claude-Code-Usage-Monitor](https://github.com/CodeZeno/Claude-Code-Usage-Monitor) 修改。上游 MIT 许可证和版权声明见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。本仓库提供说明和 Windows 便携发行包。
