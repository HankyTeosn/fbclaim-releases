# fbclaim · Windows x64

点击应用左上角的产品名或底栏版本号，即可进入「关于」。首次使用需要有效卡密。

| 产品 | 版本说明 | 最新下载 | 解压后运行 |
| --- | --- | --- | --- |
| fbclaim | [1.1.3](https://github.com/HankyTeosn/fbclaim-releases/releases/tag/v1.1.3) | [下载 ZIP](https://github.com/HankyTeosn/fbclaim-releases/releases/download/v1.1.3/fbclaim-1.1.3-Windows-x64.zip) | `fbclaim.exe` |

## 安装和更新

1. 点击上表下载 ZIP，完整解压到一个新文件夹。
2. 升级前先退出旧程序，备份原目录。将解压出的程序文件放回原目录，完整替换 `resources` 目录，保留 `data`、`profiles`、`logs` 和自建配置。
3. 在「关于」里选择「检查更新」。软件只读取对应的版本清单，有新版时可前往发布页下载。

## 文件校验

在 PowerShell 中用 `Get-FileHash -Algorithm SHA256 文件名` 计算校验值，与下方记录核对。

```text
b28bf6bf2dd1832cb9a3da7eb6ce67e740a1713d24c4461d1ef676bb47ca2daf  fbclaim-1.1.3-Windows-x64.zip
```

请仅操作你有权管理的账户和资产。反馈问题时请隐去卡密和个人信息。

历史版本仅保留更新说明。GitHub 自动生成的 Source code 压缩包只含公开渠道文件，请下载表中的 Windows 程序包。
