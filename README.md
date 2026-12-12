# PC Note V1 手机安装包

电脑 NW.js 运行 PC Note，手机连接电脑显示的完整地址，即可管理同一笔记库。Android 与 iPhone 安装包提供 Tauri 本机工作区、电脑连接与系统文件导出。

Android ARM64 1.0.1 与 iPhone ARM64 1.0.1 已由免费标准 GitHub Actions 构建、本地签名并发布：[PC Note 1.0.1 Release](https://github.com/gmono/html-world-pc-note-v1/releases/tag/v1.0.1)。两个包的 SHA-256、签名核验数据和源码提交见本仓库的 `SHA256SUMS`、各平台 JSON 与 `release.json`。CI 未运行模拟器，真机安装运行仍待验。

公开仓库只保存工作流、说明、成品清单和最终 Release 资产。CI 通过专用只读部署密钥从独立私有源码仓库拉取固定 SHA；源码、源码归档、证书和口令不进入公开 Git 或 Release。签名在本地完成。

iPhone 使用既有描述文件的 Bundle ID：`app.radish180.sapodilla7205`，仅支持描述文件登记的设备；安装会替换同 ID 应用。
