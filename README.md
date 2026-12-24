# fbclaim · Windows x64

点击应用左上角的产品名或底栏版本号，即可进入「关于」。首次使用需要有效卡密。

| 产品 | 版本说明 | 最新下载 | 解压后运行 |
| --- | --- | --- | --- |
| fbclaim | [1.1.4](https://github.com/HankyTeosn/fbclaim-releases/releases/tag/v1.1.4) | [下载 ZIP](https://github.com/HankyTeosn/fbclaim-releases/releases/download/v1.1.4/fbclaim-1.1.4-Windows-x64.zip) | `fbclaim.exe` |

## 安装和更新

1. 点击上表下载 ZIP，完整解压到一个新文件夹。
2. 升级前先退出旧程序，备份原目录。将解压出的程序文件放回原目录，完整替换 `resources` 目录，保留 `data`、`profiles`、`logs` 和自建配置。
3. 启动时如已到期即检查，运行期间每 6 小时检查一次。发现新版时仅在标题栏提示，点击才打开官方发布页。关闭提示后不再提醒同一构建，仍可在「关于」手动检查。检查仅读取公开版本清单，下载和安装由你决定。

## 文件校验

在 PowerShell 中用 `Get-FileHash -Algorithm SHA256 文件名` 计算校验值，与下方记录核对。

```text
7b03523cb830ec7f081a5f1640e6eb6fbf4074c3eba2fe8c389a13a5955764f1  fbclaim-1.1.4-Windows-x64.zip
```

请仅操作你有权管理的账户和资产。反馈问题时请隐去卡密和个人信息。

历史版本仅保留更新说明。GitHub 自动生成的 Source code 压缩包只含公开渠道文件，请下载表中的 Windows 程序包。
