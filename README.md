# fbclaim · Windows x64

[下载 fbclaim 1.1.11](https://github.com/HankyTeosn/fbclaim-releases/releases/download/v1.1.11/fbclaim-1.1.11-Windows-x64.zip) · [查看更新说明](https://github.com/HankyTeosn/fbclaim-releases/releases/tag/v1.1.11)

浏览器缓存默认上限为 10 GB，可在「更多 → 清理目录」调整为 1–100 GB。超限后在空闲时优先清理久未使用的缓存，目标降到上限的 80%。保留登录状态和本机数据。

## 安装和更新

- 首次使用请把 ZIP 完整解压到可写文件夹，双击 `fbclaim.exe`，使用有效卡密激活。
- **1.1.5 及更早版本**请先手动升级一次。退出旧程序并备份原目录，完整解压新版到新文件夹。将新版程序文件、`locales` 和 `resources` 放回原目录，保留原有 `data`、`profiles`、`logs`、`cache_pool` 和自建配置，跳过压缩包中的空数据目录。
- **1.1.6** 可以在「关于」中检查更新，选择「一键更新」并确认，即可安装 1.1.11。
- **从 1.1.7 开始**，标题栏下方直接展示更新摘要，也可以点击左上角产品名或底栏版本号进入「关于」。点击「更新并重启」，软件会自动下载、校验、安装和重启。请先保存修改，完成正在运行的任务并关闭人工验证留窗与主账号登录窗口。

软件每 6 小时检查一次版本，启动时如已到期也会检查。关闭提示后，同一构建不会重复提醒，仍可随时手动检查。公告每 30 分钟刷新，已读或过期的公告自动隐藏。

## 许可和使用范围

[fbclaim 商业许可](LICENSE) 适用于本产品的自有部分，安装包内的文件名为 `LICENSE-fbclaim.txt`。既有授权保持不变。第三方组件按各自许可使用，详见[第三方声明](THIRD-PARTY-NOTICES.md)。

安装包内的 `LICENSE` 是 [Electron 许可](LICENSE-Electron.txt)。Chromium 及其内置组件的完整声明在安装包根目录的 `LICENSES.chromium.html` 中。

请仅操作你有权管理的账户和资产。反馈问题时请隐去卡密和个人信息。

## 检查下载文件

在 PowerShell 中运行 `Get-FileHash -Algorithm SHA256 .\fbclaim-1.1.11-Windows-x64.zip`，核对下方校验值。

```text
bc3023f51b3844164a7b755e4eb4405eca90aea55491a8ffe3b64cc879491430  fbclaim-1.1.11-Windows-x64.zip
```

历史版本保留更新说明。GitHub 自动生成的 Source code 压缩包只含下载说明、版本清单和许可文件，请使用页首的 Windows 程序包。
