<img alt="苦遲 Tool Notes — 2026 年 12 月期，本地工具观察" src="assets/cover-2026-report-light.png">

<sub>ISSUE 2026.12 · 28 DECEMBER 2026 · PROFILE EDITION</sub>

## 摘要 — Abstract

本期记录三件仍在维护的工具：静帧、密码保管与网络分流。共同方法不是增加功能，而是减少依赖、权限与噪声。

*Three maintained utilities, examined through one question: how little can software ask of its user?*

| 研究对象 | 运行平台 | Orbit 域名 | 规则表 |
| ---: | ---: | ---: | ---: |
| 03 | 03 | 1,668 | 23 |

## 目录 — Contents

| Exhibit | 研究对象 | 类别 | 版本 | 页 |
| --- | --- | --- | --- | ---: |
| 01 | [Joshie Still](https://github.com/tr3ee4/JoshieStill) | 静帧工具 | `v1.2.1` | 02 |
| 02 | [乌木堂 Ebony Vault](https://github.com/tr3ee4/EbonyVault) | 离线密码保管 | `v1.2.0` | 03 |
| 03 | [Orbit Rules](https://github.com/tr3ee4/Orbit-Rules) | 分流规则 | `v1.0.0-rc.3` | 04 |

## Exhibit 01 — Joshie Still

<a href="https://github.com/tr3ee4/JoshieStill">
<img alt="Exhibit 01 Joshie Still v1.2.1 — Windows 静帧工具关键数据" src="assets/exhibit-01-joshie-2026-report-light.png">
</a>

**核心判断** — 把截图从一次性动作变成可停留、可标注、可复看的静帧。

| Version | Platform | Runtime | Coverage |
| --- | --- | --- | --- |
| `v1.2.1` | Windows 10 / 11 | .NET Framework 4.7.2+ | 区域截图 · 滚动长截图 · 轻标注 · 桌面贴图 |

<sub>注：输出图像默认剥离 EXIF；隐私处理发生在导出环节。</sub>

## Exhibit 02 — 乌木堂 Ebony Vault

<a href="https://github.com/tr3ee4/EbonyVault">
<img alt="Exhibit 02 乌木堂 Ebony Vault v1.2.0 — 完全离线 Android 密码管理器关键数据" src="assets/exhibit-02-ebony-2026-report-light.png">
</a>

**核心判断** — 密码库只留在自己的设备上，不以云端便利交换控制权。

| Version | Platform | Encryption | Network |
| --- | --- | --- | --- |
| `v1.2.0` | Android 9+ | AES-256-GCM | 无联网权限 |

<sub>注：离线并不等于无需备份；恢复材料仍应由使用者独立保管。</sub>

## Exhibit 03 — Orbit Rules

<a href="https://github.com/tr3ee4/Orbit-Rules">
<img alt="Exhibit 03 Orbit Rules v1.0.0-rc.3 — Shadowrocket 分流规则关键数据" src="assets/exhibit-03-orbit-2026-report-light.png">
</a>

**核心判断** — 只做分流，不含节点与凭据；边界保持单一。

| Version | Platform | Coverage | Status |
| --- | --- | --- | --- |
| `v1.0.0-rc.3` | iOS · Shadowrocket | 9 套预设 · 1,668 个域名 · 23 份规则表 | 尚待 iOS 真机验证 |

<sub>注：当前为候选版本；真机验证完成前，结论保持保留。</sub>

## 方法论 — Methodology

| 本地优先 | 离线可用 | 克制 |
| --- | --- | --- |
| 数据留在自己的设备上 | 不依赖账号与网络 | 小体积、少权限、不打扰 |
| *Local-first* | *Offline-capable* | *Restrained* |

## 来源与说明 — Sources & notes

版本、平台与覆盖范围以各项目仓库的当前公开版本为准。本页借用研究报告的版式语言记录产品观察，不涉及证券、基金或收益判断。

---

<div align="center">
<sub>反馈 / Feedback — <a href="mailto:tr3ee4@gmail.com">tr3ee4@gmail.com</a></sub>
</div>
