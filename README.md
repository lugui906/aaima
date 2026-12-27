# Aaim · Android

会看屏幕、会点按钮的安卓 AI 助手 —— 单文件介绍页。

**在线预览：** https://lugui906.github.io/aaima/

## 这是什么

本仓库只存放 **Aaim 安卓版** 的静态介绍页，用于 GitHub Pages 托管。
页面是**单个 `index.html` 文件**，内联全部 CSS / JS 与图标，无任何外部依赖，可离线打开。

## 下载

| 项目 | 值 |
|---|---|
| 版本 | v1.0.46（arm64-v8a） |
| 大小 | 28.5 MB（29,881,022 字节，蓝奏云页面显示 28.5 M） |
| 包名 | `com.chinai3.android` |
| 系统要求 | Android 8.0+（API 26），仅 64 位 ARM |
| 下载地址 | https://wwaye.lanzoue.com/irNky4h0skbg |
| 提取密码 | `8rcb` |
| 文件名 | `ChinAI3-1.0.46-arm64.apk` |

## 本地查看

```bash
# 直接用浏览器打开
xdg-open index.html

# 或起个本地服务
python3 -m http.server 8000
```

## 页面包含

- 首屏与下载区：蓝奏云链接、提取码一键复制、文件名与大小、版本与机型要求
- 核心能力：视觉理解、读控件树、按文字点击、文档解析、联网搜索、长期记忆等
- 场景清单：微信 / QQ、找视频、看网页、购物、物联网 App、拨号、文件管理、发小红书、SSH、远程控制、操控别的 AI 助手等
- 它是怎么理解屏幕的：视觉 + 控件树双通道
- 支持的能力一览
- 四步上手：录屏（眼睛）→ 无障碍（手）→ API Key（大脑）
- 发行信息与常见问题

## 说明

介绍页内容依据工程源码与 `README-ANDROID.md` 编写。APK 本体不在此仓库，
请通过上方的蓝奏云链接下载。

## 许可证

- **页面代码**（HTML / CSS / JavaScript）：MIT，见 [`LICENSE`](LICENSE)。
- **页面内容**（文案、图片、截图、视频）：CC BY-NC-SA 4.0，见 [`CONTENT-LICENSE.md`](CONTENT-LICENSE.md)。
- 本页介绍的产品许可证按项目区分：Aaim 网页版 / Aaim Chat MIT；Aaim 桌面版（Windows / Linux）GPL-3.0；Aaim 安卓版 GPL-3.0；TSAI-AI 应用集 GPL-3.0；TSAI-OS、TS SPARK、schoolnews 的应用源码未开源。
