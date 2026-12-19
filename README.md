# Claude 启动器

为 macOS 上的官方 Claude 桌面版提供独立代理连接、网络环境检测与断网保护。

**[下载最新版本](https://github.com/cylemonVip/claude-launcher-releases/releases/latest)** · Apple Silicon Mac／macOS 14+

3.2.13 新增 Claude 升级后联网异常的重启提示，覆盖主程序和桌面 Code 的系统网络登记检查。[3.2.13 发行说明](https://github.com/cylemonVip/claude-launcher-releases/releases/tag/v3.2.13)

干净 Mac 首次安装、完整系统故障矩阵和公网邮件登录的完整流程尚未完成实机验收。初版功能及验证范围见 [3.0.0 发行说明](https://github.com/cylemonVip/claude-launcher-releases/releases/tag/v3.0.0)。

## 下载与安装

- 当前支持 Apple Silicon Mac、macOS 14 及以上；Windows 版暂未提供。
- 请先安装官方 Claude 桌面版，并准备自己的 HTTP／HTTPS 代理订阅。
- 下载发行附件中的 `ClaudeLauncher-<版本>-arm64.zip`，解压后将“Claude 启动器.app”放入“应用程序”。
- 首次打开按引导登录邮箱账号、启用网络保护，并完成 macOS 的必要授权。服务有效期与试用以账号页面显示为准。
- 点击“新增订阅”保存链接，选择一条订阅并连接代理，选好节点后点击“检测并打开 Claude”。

正式安装包使用 Developer ID 签名及 Apple 公证，不需要 Xcode 或开发者账号。具体安装与保护范围见 [安装说明](INSTALL.md)。

## 更新

启动器中的“检查更新”会查询此仓库的最新正式版本，并提供 GitHub 下载入口。当前采用手动下载安装；替换应用前先保存工作并安全退出 Claude，再退出启动器。账号、订阅等本机数据沿用已有存储。

替换为 3.2.13 后，在「设置 → 安装与修复」确认 Guard 2.2.17、Claude 专用描述文件和桌面 Code 的只读授权。确认「安装已就绪」后连接代理并检测。如果 Claude 自动升级后无法联网，并出现「建议重启 Mac」提示，请保存工作并重启 Mac，再打开启动器重新检测。[查看完整升级步骤](https://github.com/cylemonVip/claude-launcher-releases/releases/tag/v3.2.13)

也可以直接访问 [Releases](https://github.com/cylemonVip/claude-launcher-releases/releases) 查看版本说明。下载发行附件中的安装包；GitHub 自动生成的 `Source code` 文件只包含本仓库文档，不能安装。详细步骤见 [升级说明](UPGRADING.md)。

## 保护范围

网络保护针对当前用户的官方 Claude 桌面版，覆盖 Chat、受支持的 Helper 及完成只读授权的本地 Code 会话。终端版 Claude Code、其他应用和外部工具沿用各自的网络配置。断开代理或关闭启动器后，Guard 会阻断受保护的 Claude 连接。

## 完全卸载与恢复 Claude 联网

> [!IMPORTANT]
> 如果把启动器直接拖进废纸篓，macOS 可能仍保留 Claude 专用的网络配置和保护组件。即使启动器已经删除，直接打开 Claude 仍可能无法联网。要恢复 Claude 直接启动时的正常联网，请先使用启动器内的「完全卸载启动器」完成清理。

1. 保存工作并完全退出 Claude，然后打开启动器。
2. 进入「设置 → 安装与修复 → 完全卸载启动器」，按向导移除 Claude 专用网络配置、网络过滤器和系统扩展。
3. 若提示重启 Mac，重启后重新打开启动器并继续卸载。向导确认清理完成后，点击「移到废纸篓并退出」。
4. 卸载完成后，直接打开 Claude，它会使用 macOS 当前的网络连接。

如果已经手动删除启动器，请先从废纸篓恢复到「应用程序」，或从发行页重新下载安装，再运行完全卸载向导。

## 反馈与许可

- 问题反馈请使用 [Issues](https://github.com/cylemonVip/claude-launcher-releases/issues)，附 macOS 版本、启动器版本及复现步骤。请勿公开订阅地址、验证码、个人账号或聊天内容。
- 本仓库用于产品发行与用户文档，自研客户端和服务端源码不在本仓库公开。
- 第三方组件按各自许可证提供，详见 [第三方组件说明](THIRD_PARTY.md)。本项目与 Anthropic 无隶属关系，不是官方 Claude 产品。
