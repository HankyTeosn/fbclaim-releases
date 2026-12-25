# fbclaim · Windows x64

[下载 fbclaim 1.1.6](https://github.com/HankyTeosn/fbclaim-releases/releases/download/v1.1.6/fbclaim-1.1.6-Windows-x64.zip) · [查看更新说明](https://github.com/HankyTeosn/fbclaim-releases/releases/tag/v1.1.6)

## 安装和更新

- 首次使用请把 ZIP 完整解压到可写文件夹，双击 `fbclaim.exe`，使用有效卡密激活。
- **1.1.5 及更早版本**请先手动升级一次。退出旧程序并备份原目录，完整解压新版到新文件夹。将新版程序文件、`locales` 和 `resources` 放回原目录，保留原有 `data`、`profiles`、`logs`、`cache_pool` 和自建配置，跳过压缩包中的空数据目录。
- **从 1.1.6 开始**，点击标题栏更新提示，或点击左上角产品名、底栏版本号进入「关于」，检查更新并选择「一键更新」。阅读更新摘要并确认后，软件会自动下载、校验、安装和重启。请先保存修改，完成正在运行的任务并关闭人工验证留窗与主账号登录窗口。

软件每 6 小时检查一次版本，启动时如已到期也会检查。关闭提示后，同一构建不会重复提醒，仍可随时手动检查。公告每 30 分钟刷新，已读或过期的公告自动隐藏。

## 许可和使用范围

[fbclaim 商业许可](LICENSE) 适用于本产品的自有部分，安装包内的文件名为 `LICENSE-fbclaim.txt`。既有授权保持不变。第三方组件按各自许可使用，详见[第三方声明](THIRD-PARTY-NOTICES.md)。

安装包内的 `LICENSE` 是 [Electron 许可](LICENSE-Electron.txt)。Chromium 及其内置组件的完整声明在安装包根目录的 `LICENSES.chromium.html` 中。

请仅操作你有权管理的账户和资产。反馈问题时请隐去卡密和个人信息。

## 检查下载文件

在 PowerShell 中运行 `Get-FileHash -Algorithm SHA256 .\fbclaim-1.1.6-Windows-x64.zip`，核对下方校验值。

```text
3f1d59961bd60fc88b6ee344d834ac63783baf2a4c3d68e5dabc6568ec62eed8  fbclaim-1.1.6-Windows-x64.zip
```

历史版本保留更新说明。GitHub 自动生成的 Source code 压缩包只含下载说明、版本清单和许可文件，请使用页首的 Windows 程序包。
