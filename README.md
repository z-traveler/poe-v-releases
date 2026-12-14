# POE 小帮手

[下载 Windows x64 便携版](https://github.com/z-traveler/poe-v-releases/releases/latest/download/poe-v-portable-win-x64.zip) · [历史版本](https://github.com/z-traveler/poe-v-releases/releases)

把完整 ZIP 解压到可写目录，运行 `PoeZ.App.exe`。如果系统缺少 WebView2，请安装 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。

客户端每 5 分钟自动检查更新，验证签名后下载变化的分包，空闲时应用。更新宿主时会自动重启。无需安装 GitHub CLI 或登录 GitHub。

配置和进度保存在程序旁的 `data/`。从旧版手动升级时，先退出程序，将原有的 `data/` 目录复制到新版目录再启动。
