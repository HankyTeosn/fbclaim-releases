# Third-Party Notices

fbclaim 的分发产物包含下列第三方组件。各组件的著作权归其各自作者，
并按其自身许可证授权使用。本文件按实际随包分发的组件列举，
版本号取自构建时的实际安装版本。

本清单覆盖：Electron 桌面版（`release-electron/fbclaim-win32-x64/fbclaim.exe`）
及其内置的 Python 后端（`resources/fbclaim-server`）、前端 bundle（`ui/dist`）。

产物根目录下这三份文件是分发的组成要件，不要删：

| 文件 | 归属 |
|---|---|
| `LICENSE` | Electron（MIT，Electron contributors / GitHub Inc.），由打包工具生成 |
| `LICENSES.chromium.html` | Chromium 及其内置组件的完整声明，由打包工具生成 |
| `LICENSE-fbclaim.txt` | **本项目自身**的许可声明（专有，保留所有权利） |
| `THIRD-PARTY-NOTICES.md` | 本文件 |

本项目自己的许可**故意不叫 `LICENSE`**：产物里那个 `LICENSE` 已经是 Electron 的，
覆盖它等于用「保留所有权利」盖掉别人要求保留的授权声明。

---

## 一、运行时（随 Electron 版分发）

### Electron

- 版本：45.x
- 许可证：MIT
- 著作权：Copyright (c) Electron contributors
          Copyright (c) 2013-2020 GitHub Inc.
- 主页：https://github.com/electron/electron
- 随包位置：根目录 `LICENSE`

### Chromium

Electron 内嵌 Chromium。Chromium 的完整第三方声明随 Electron 产物一起分发，
位于产物根目录的 `LICENSES.chromium.html`。
Chromium 主体以 BSD 3-Clause 授权，其内置组件（含 ffmpeg、libvpx、skia、
ICU、V8 等）各自持有独立许可证，详见上述 `LICENSES.chromium.html`。

- 主页：https://www.chromium.org/

### Node.js

- 许可证：MIT
- 著作权：Copyright Node.js contributors. Copyright Joyent, Inc. and other Node contributors.
- 主页：https://nodejs.org/

---

## 二、Python 运行时与依赖

### Python

- 许可证：PSF License Agreement (PSF-2.0)
- 著作权：Copyright (c) Python Software Foundation
- 主页：https://www.python.org/

### Playwright (Python)

- 版本：1.64.1
- 许可证：Apache License 2.0
- 著作权：Copyright (c) Microsoft Corporation
- 主页：https://github.com/microsoft/playwright-python

### psutil

- 版本：7.2.2
- 许可证：BSD 3-Clause
- 著作权：Copyright (c) 2009 Giampaolo Rodola'
- 主页：https://github.com/giampaolo/psutil

### openpyxl

- 版本：3.1.5
- 许可证：MIT
- 著作权：Copyright (c) 2010-2024 openpyxl
- 主页：https://foss.heptapod.net/openpyxl/openpyxl

### curl_cffi

- 版本：0.17.0
- 许可证：MIT
- 著作权：Copyright (c) 2022 Yifei Kong
- 内置 libcurl：curl License（Copyright (c) Daniel Stenberg 及贡献者）
- 内置 curl-impersonate：MIT（Copyright (c) lexiforest 及贡献者）
- 主页：https://github.com/lexiforest/curl_cffi

### pillow

- 版本：13.0.0
- 许可证：MIT-CMU (HPND)
- 著作权：Copyright (c) 2010-2024 by the PIL Development Team
- 主页：https://python-pillow.org/

### pyotp

- 版本：2.10.0
- 许可证：MIT
- 著作权：Copyright (c) 2011-2024 Mark Percival, PyOTP contributors
- 主页：https://github.com/pyauth/pyotp

### numpy

- 版本：2.5.4
- 许可证：BSD 3-Clause
- 著作权：Copyright (c) 2005-2024, NumPy Developers
- 主页：https://numpy.org/

### requests

- 版本：2.34.2
- 许可证：Apache License 2.0
- 著作权：Copyright Kenneth Reitz and contributors
- 主页：https://github.com/psf/requests

### lxml

- 版本：6.1.3
- 许可证：BSD 3-Clause
- 著作权：Copyright (c) 2005-2024, lxml contributors
- 主页：https://lxml.de/

---

## 三、前端 bundle (`ui/dist`)

下列组件在构建时被打包进 `ui/dist` 的 JavaScript bundle。
按各自的许可证要求，其著作权声明在此保留。

| 组件 | 版本 | 许可证 | 著作权 |
|---|---|---|---|
| react | 19.3.1 | MIT | Copyright (c) Meta Platforms, Inc. and affiliates. |
| react-dom | 19.3.1 | MIT | Copyright (c) Meta Platforms, Inc. and affiliates. |
| zustand | 5.1.0 | MIT | Copyright (c) 2019 Paul Henschel |
| framer-motion | 14.14.0 | MIT | Copyright (c) 2018 Framer B.V. |
| lucide-react | 1.76.0 | ISC | Copyright (c) 2026 Lucide Icons and Contributors |
| clsx | 2.1.1 | MIT | Copyright (c) Luke Edwards <luke.edwards05@gmail.com> |
| @tanstack/react-table | 9.3.1 | MIT | Copyright (c) 2016 Tanner Linsley |
| @tanstack/react-virtual | 3.14.26 | MIT | Copyright (c) 2021-present Tanner Linsley |

---

## 四、各许可证全文

以下为上述组件所用许可证的标准文本，各组件按对应条款授权。

### MIT License

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### ISC License

```
Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
```

### BSD 3-Clause License

```
Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```

### Apache License 2.0

```
Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

---

## 五、分发时的义务

1. MIT / ISC / BSD 组件要求**保留版权声明**。本文件随包分发即满足该条；
   从产物中删除本文件会破坏上述许可证的合规性。
2. Apache-2.0 组件（Playwright、requests）要求附带许可证副本，
   并保留 `NOTICE` 文件（如组件提供）。本文件第四节的全文即为副本。
3. Electron 与 Chromium 的声明必须随产物一起分发（产物根目录的 `LICENSE`、
   `LICENSES.chromium.html`），不要清理，也不要用本项目自己的许可文件覆盖它们。
   本项目的许可以 `LICENSE-fbclaim.txt` 另行存放。
4. `desktop/build.mjs` 会自动完成 1–3 的拷贝，并在打包后核对 Electron 的声明
   仍在位；缺了就以非 0 退出。

---

最后更新：2026-12-01
