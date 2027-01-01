# DeepSeek Harness 桌面版 · Windows x64 归档

本仓库归档 **DeepSeek Harness 桌面版（Windows x64）官方安装包**。官方每发布新版本，这里就会新增一个 Release，
并在 Release 正文里附上官方更新说明（官方尚未发布说明时会在正文中注明）。

> ⚠️ 本仓库**不是** DeepSeek 官方仓库，仅作官方安装包的搬运与归档。
> 安装包版权归杭州深度求索人工智能基础技术研究有限公司所有，请以官方下载页为准。
> 官方源码与更新日志：<https://github.com/deepseek-ai/deepseek-harness>

## 下载

**最新版本：`0.4.0-rc.2`**

| 项目 | 值 |
| --- | --- |
| 平台 | Windows x64 |
| 文件名 | `deepseek-harness-0.4.0-rc.2-win-x64.exe` |
| 大小 | 313,306,880 字节（298.8 MiB） |

本版本直链（永久有效）：

```
https://github.com/Britripe/deepseek-harness-desktop/releases/download/v0.4.0-rc.2/deepseek-harness-0.4.0-rc.2-win-x64.exe
```

最新版入口（始终指向最新 Release，可收藏）：

<https://github.com/Britripe/deepseek-harness-desktop/releases/latest>

> 说明：安装包文件名带版本号，所以 `/releases/latest/download/<文件名>` 这种写法需要配合
> 当时最新版的具体文件名；而上面这个 `/releases/latest` 页面链接不随版本变化。

## 官方来源

- 官方下载页：<https://www.deepseek.com/download/>
- Windows x64 官方直链：<https://download.deepseek.com/desktop/dsh-latest-windows-x64.exe>
- 官方桌面端更新源：<https://download.deepseek.com/dsh-desk/feeds/win-x64/nightly.yml>
- 官方 Release 与更新日志：<https://github.com/deepseek-ai/deepseek-harness/releases>

本仓库中的安装包与上述官方地址提供的文件**字节完全一致**，可用下方校验值自行验证。

## 校验值

### `0.4.0-rc.2`（最新）

`deepseek-harness-0.4.0-rc.2-win-x64.exe`

```
大小    313306880
MD5     8821d7b9b199a1957a2a1eea6e402b39
SHA256  59ef176c0375c5527088efef75194fc6426e96b679c2b5e5ed1639406bdd9065
SHA512  UrTaI7TfAHenK88covf2IoxVvFjFnkfbeoSuFQjeGm+0EDhT75WalmYPaPDjt78afMMyEG87qJ/MZHF+5zbRVA==
```

历史版本的完整校验值见 [`SHA512SUMS.txt`](SHA512SUMS.txt)。

其中 SHA-512 与官方更新源 `nightly.yml` 中声明的值一致；SHA-256 也与 GitHub 在资产上传后
回报的 `digest` 一致；MD5 与官方**版本化地址**的 ETag 一致，可交叉验证。

PowerShell 校验：

```powershell
Get-FileHash .\deepseek-harness-0.4.0-rc.2-win-x64.exe -Algorithm SHA256
```

## 更新流程

仓库内的 [`release.ps1`](release.ps1) 负责后续版本的同步：读取官方更新源，比较已发布的版本，
若有新版本则下载、校验 sha512、创建 Release 并上传安装包；Release 正文会自动抓取官方
`deepseek-ai/deepseek-harness` 对应标签的更新说明，取不到时降级为本地生成的信息。重复运行是安全的（幂等）。

```powershell
# 需要带 repo 范围的 GitHub Token
$env:GH_TOKEN = 'ghp_xxx'
.\release.ps1
```

可选参数：`-Repo owner/name`、`-Force`（已存在也补齐资产）、`-Token`、`-NoProxy`。

> 脚本会自动沿用 Windows 系统代理（curl 本身不读取系统代理设置）。若代理反而导致失败，
> 加 `-NoProxy` 走直连。API 调用带重试，网络抖动（TLS 握手中断等）会自动重试；
> 大文件上传经代理失败时会自动回退直连重试一次。

## 版本记录

| 版本 | 发布日期 | 安装包 | 大小 | Release |
| --- | --- | --- | --- | --- |
| 0.4.0-rc.2 | 2026-12-29 | `deepseek-harness-0.4.0-rc.2-win-x64.exe` | 298.8 MiB | [v0.4.0-rc.2](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.4.0-rc.2) |
| 0.4.0-rc.1 | 2026-12-26 | `deepseek-harness-0.4.0-rc.1-win-x64.exe` | 298.8 MiB | [v0.4.0-rc.1](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.4.0-rc.1) |
| 0.3.0-rc.5 | 2026-12-23 | `deepseek-harness-0.3.0-rc.5-win-x64.exe` | 298.3 MiB | [v0.3.0-rc.5](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.3.0-rc.5) |
| 0.3.0-rc.4 | 2026-12-17 | `deepseek-harness-0.3.0-rc.4-win-x64.exe` | 298.3 MiB | [v0.3.0-rc.4](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.3.0-rc.4) |
| 0.3.0-rc.3 | 2026-12-16 | `deepseek-harness-0.3.0-rc.3-win-x64.exe` | 298.3 MiB | [v0.3.0-rc.3](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.3.0-rc.3) |
| 0.3.0-rc.2 | 2026-12-14 | `deepseek-harness-0.3.0-rc.2-win-x64.exe` | 298.1 MiB | [v0.3.0-rc.2](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.3.0-rc.2) |
| 0.3.0-rc.1 | 2026-12-12 | `deepseek-harness-0.3.0-rc.1-win-x64.exe` | 297.0 MiB | [v0.3.0-rc.1](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.3.0-rc.1) |
| 0.2.2-rc.5 | 2026-11-18 | `deepseek-harness-0.2.2-rc.5-win-x64.exe` | 285.7 MiB | [v0.2.2-rc.5](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.2.2-rc.5) |
| 0.2.2-rc.3 | 2026-11-13 | `deepseek-harness-0.2.2-rc.3-win-x64.exe` | 285.7 MiB | [v0.2.2-rc.3](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.2.2-rc.3) |
| 0.2.2-rc.1 | 2026-11-04 | `deepseek-harness-0.2.2-rc.1-win-x64.exe` | 279.8 MiB | [v0.2.2-rc.1](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.2.2-rc.1) |
| 0.2.1-rc.5 | 2026-10-30 | `deepseek-harness-0.2.1-rc.5-win-x64.exe` | 276.0 MiB | [v0.2.1-rc.5](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.2.1-rc.5) |
| 0.2.1-rc.3 | 2026-10-23 | `deepseek-harness-0.2.1-rc.3-win-x64.exe` | 276.0 MiB | [v0.2.1-rc.3](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.2.1-rc.3) |
| 0.2.1-rc.2 | 2026-10-17 | `deepseek-harness-0.2.1-rc.2-win-x64.exe` | 276.0 MiB | [v0.2.1-rc.2](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.2.1-rc.2) |
| 0.2.0-rc.2 | 2026-09-29 | `deepseek-harness-0.2.0-rc.2-win-x64.exe` | 275.9 MiB | [v0.2.0-rc.2](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.2.0-rc.2) |

## Alpha 通道（预发布）

官方在 nightly 路径下也会发布 **alpha 预览版**，但它们**不进入任何自动更新通道**，
普通用户通过应用内更新拿不到，只能手动拼版本化地址下载。本仓库单独归档这些预览版，
以 GitHub **预发布（prerelease）** 形式发布，因此 **不会**影响 `/releases/latest` 指向的正式版本。

| 版本 | 发布日期 | 安装包 | 大小 | Release |
| --- | --- | --- | --- | --- |
| 0.4.1-alpha.1 | 2026-12-29 | `deepseek-harness-0.4.1-alpha.1-win-x64.exe` | 299.1 MiB | [v0.4.1-alpha.1](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.4.1-alpha.1) |
| 0.4.0-alpha.1 | 2026-12-23 | `deepseek-harness-0.4.0-alpha.1-win-x64.exe` | 298.5 MiB | [v0.4.0-alpha.1](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.4.0-alpha.1) |
| 0.2.3-alpha.3 | 2026-11-28 | `deepseek-harness-0.2.3-alpha.3-win-x64.exe` | 313.3 MiB | [v0.2.3-alpha.3](https://github.com/Britripe/deepseek-harness-desktop/releases/tag/v0.2.3-alpha.3) |

### `0.4.1-alpha.1` 校验值

```
大小    313638304
MD5     32e9712266c3817e67e08246ea6f982f
SHA256  2edc076601cde46588ee3ddee66a95a4ffee922c6024e30209a08cfb4434fc61
SHA512  yHfvSULQ7LdMuwCmP2XJSi5NIQfPGYMTr/EddCQ46YGD3YJv1xXiNAi1oeAGOAyry5Gpmy6NQpvBo1y7PtCAkA==
```

### `0.4.0-alpha.1` 校验值

```
大小    313015320
MD5     00e652baf72392c5d090cfe58744e813
SHA256  22f5e2bba7cfb66138c731dcbe562c17058a3f6a91b8bfa5953fb06479e8d06d
SHA512  KnwM6xoxU4QsRRYa76hNi4yChhi/RM8zQJm+CeNEm/AMjzHz/WgOW4bwViffO4YBI/Bz0+gB93L6/Tp+DzSVig==
```

### `0.2.3-alpha.3` 校验值

```
大小    328473880
MD5     eff2f8008ada48e11a7cd77750793c84
SHA256  2a8c7499a35be3b98f3817e25d1a558ddeeaa43e6b3f7fb28cca201acce64df5
SHA512  ASvnfqTY2VoFKnidUtWN8zLTvBj7wEJXanTY4a0SdN1tliLgePPkw94BHNAHvv2aekex0rYnvUHcHiuxr8QX1w==
```

> ⚠️ alpha 是预览版：功能与接口可能随时变更，稳定性不保证，**不建议用于生产或日常使用**。
> 官方安装包地址：<https://download.deepseek.com/dsh-desk/bin/win-x64/deepseek-harness-0.4.1-alpha.1-win-x64.exe>

> **未归档的中间版本**（归档时官方安装包已被后续版本覆盖、不再提供独立下载）：
>
> - `0.2.1-rc.4`（2026-10-28）—— 修复 ACP 模式下诊断输出混入 stdout
> - `0.2.2-rc.2`（2026-11-11）—— Git Worktree 审阅、具名多层子代理 / AgentTeam、网页搜索默认改 DeepSeek Search API 等大变更
> - `0.2.2-rc.4`（2026-11-17）—— 修复 LiveShare 在桌面端无法创建分享；优化模型收到异常响应时的处理
> - **整个 0.2.3 系列**（alpha.1 ～ alpha.4，2026-11-22 ～ 12-05）—— 未发布正式版即被 0.3.0 取代；alpha.2 / alpha.3 曾有桌面端安装包，alpha.4 只有 CLI
> - `0.3.0-alpha.1`（2026-12-11）—— 仅 CLI/npm，无桌面端安装包
> - `0.4.0-alpha.2`、`0.4.0-alpha.3`（2026-12-26）—— 未单独归档
> - `0.4.1-alpha.2`（2027-01-01）—— 无桌面端安装包（仅 CLI）

> **关于历史分阶段发布的说明**：部分版本发布初期为 10%～30% 分阶段发布（如 `0.2.2-rc.3`、`0.3.0-rc.1`、
> `0.3.0-rc.3`），`dsh-latest` 的 ETag 与归档文件 MD5 均已核对一致，已验证。
