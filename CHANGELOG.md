# 更新记录 / Changelog

本文件记录 `dsh-chatgpt-link` 的版本变更。

## 1.0.0 (2026-12-31)

**首个双渠道发布版本**

- 新增左侧栏「ChatGPT 网页版」入口，通过 DSH 桌面壳 `window.dshDesktop.browser` 创建 Electron `<webview>` 内嵌原生网页版 `https://chatgpt.com/`，不消耗 Harness 会话 token。
- 固定独立 guest 分区 `chatgpt-link`，切换面板或重载后通常保持登录；加载失败或页面退出时提供面板内错误与「重试」。
- 中文五件套与模块身份同步；DSH 兼容声明 `>=0.2.0-rc.1 <0.5.0-0`；可被 `dsh-web-link-external-opener` 自动识别并追加外链图标。

**分发方式**

- GitHub：`https://github.com/jyz48prsbr-netizen/dsh-chatgpt-link`
- npm：`dsh-chatgpt-link@1.0.0`
