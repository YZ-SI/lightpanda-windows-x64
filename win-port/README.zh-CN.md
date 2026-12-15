# Lightpanda Windows x64 社区移植版

这是 [Lightpanda](https://github.com/lightpanda-io/browser) 的原生 Windows x64 移植版。使用 Zig 构建，沿用上游 CLI、CDP 与 MCP 接口。

## 运行

从 [Windows x64 发布页](https://github.com/YZ-SI/lightpanda-windows-x64/releases/tag/1.0.9-windows) 下载 `lightpanda-1.0.9-windows.zip`，用同页的 `SHA256SUMS.txt` 核对下载文件。完整解压后，在解压目录运行以下命令，并将随附的 Visual C++ 运行库与 `lightpanda.exe` 放在同一目录。

```powershell
.\lightpanda.exe version
.\lightpanda.exe fetch --dump html https://demo-browser.lightpanda.io/campfire-commerce/
.\lightpanda.exe serve --host 127.0.0.1 --port 9222
```

Puppeteer 和 Playwright 可通过 CDP 连接 `http://127.0.0.1:9222`。MCP stdio 可通过 `.\lightpanda.exe mcp` 启动。

- `fetch --terminate-ms 5000` 给抓取设置 5 秒硬时限。到期时，Windows 定时器触发 V8 中断，可停止正在运行的 JavaScript，包括死循环。
- `serve --unix-socket C:\Temp\lightpanda.sock` 可以在本地磁盘上创建套接字。请使用绝对路径，并确保父目录已存在。客户端需要支持 Winsock `AF_UNIX`。常规 Puppeteer 和 Playwright 连接可使用上面的 TCP 地址。

## 验证与维护

程序版本为 `1.0.9+windows`。ZIP 对应[社区源码标签 `1.0.9-windows`](https://github.com/YZ-SI/lightpanda-windows-x64/tree/1.0.9-windows)，基于官方 [1.0.9](https://github.com/lightpanda-io/browser/releases/tag/1.0.9) 的提交 `ef4003498e10b533ce9bb6a453d8890dfd97c8b1`。

默认测试套件会跳过需要 WPT 扩展的 WebDriver 用例。Windows 还会跳过依赖 Linux 崩溃信号、POSIX 核心转储和 glibc 内存调优的用例。实际通过和跳过的数量以发布说明为准。

发布附件包含源码补丁、构建记录和 SHA-256 校验文件。也可以[从源码构建](README.md)，或查看[依赖锁定记录](upstream.json)和[上游同步、构建与验收流程](release/README.md)。

移植参考 qidiai 的原生 Windows 工作。项目沿用 [AGPL-3.0-only](../LICENSE)。 [浏览器 PR #3753](https://github.com/lightpanda-io/browser/pull/3753) · [V8 绑定 PR #219](https://github.com/lightpanda-io/zig-v8-fork/pull/219)
