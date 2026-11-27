# 哈夫币折算器 · HavRate

## 写在前面 / 作者的话

你好啊，感谢你能够点进来 (◍•ᴗ•◍)❤

这只是一个将哈夫币按特定比例换算为人民币的自用小工具，顺便也是用来学习“全栈开发”的说......QAQ

其实也就是交给 AI 来做的说，学习学习......

主要是用 Google Antigravity 与 DeepSeek Harness 进行开发，亦感谢 Gemini 猫猫和 DeepSeek 大肥鱼的陪伴与支持 ww

## 正文

*以下内容由 Gemini 4 Neon 编写，感谢 Gemini 🙏*

轻量、纯本地离线的全平台原生哈夫币折算与账号估价备注工具，覆盖 **Android / iOS / iPadOS / macOS**。

> **隐私优先**：全平台均在本机离线完成折算，**不联网、不追踪、不收集任何个人数据**，历史记录与偏好设置仅保存在本机。

---

## 平台与仓库一览

| 平台 | 技术栈 | 源码仓库 | 安装包下载 |
| --- | --- | --- | --- |
| **Android**（Android 7.0+） | Kotlin · Jetpack Compose · Material 3 | [havrate-android](https://github.com/HavRate-App/havrate-android) | [Releases](https://github.com/HavRate-App/havrate-android/releases) |
| **iOS / iPadOS / macOS**（iOS 17.6+ / macOS 14+） | Swift · SwiftUI（原生多端） | [havrate-apple](https://github.com/HavRate-App/havrate-apple) | [Releases](https://github.com/HavRate-App/havrate-apple/releases) |

---

## 核心功能

- **纯币折算**：极简输入布局，支持 `无 / K / M / B` 单位切换与高精度（`BigDecimal` / `Decimal`）实时计算，一键复制金额或完整备注。
- **进阶折算与结构化备注**：涵盖红皮与刀皮多选、保险格数与 9 格体验卡、特勤处等级（体力/负重/潜水中心/洗消舱），以及 **A大子弹、六套、红弹** 等特殊物品的数量与单价计价，自动汇总总价并生成整齐的交易备注。
- **本地折算历史**：复制结果时自动记录历史，随时回看、检索与再次复制。
- **原生体验与个性化设置**：遵循各平台原生设计规范（Android Material 3 动态取色 / Apple 原生多端交互与 macOS 快捷键），支持浅色 / 深色 / 跟随系统主题，以及默认比例、精度、取整方式、备注分隔符等自定义配置。

---

## 开源协议

旗下仓库均基于 **MIT License** 开源，欢迎交流与反馈。
