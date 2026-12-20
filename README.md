# 电量一览 · PowerPanel

[English](#english) · 界面和通知跟随系统语言，支持简体中文与英文。

在 Mac 菜单栏查看鼠标、键盘和耳机的电量，电量低时收到通知。

**[下载 1.4 安装包](https://github.com/daiziqiao537-netizen/PowerPanel/releases/download/v1.4/PowerPanel-1.4-Mac.dmg)** · [所有版本](https://github.com/daiziqiao537-netizen/PowerPanel/releases)

支持 macOS 13 及以上版本，兼容 Apple 芯片和 Intel Mac。

## 安装

1. 打开 DMG，把「电量一览」拖到 Applications 文件夹。
2. 在「应用程序」里打开「电量一览」，点击菜单栏中的电量圆环。
3. 需要低电量提醒时，请允许系统通知。

此版本使用本地签名，未经 Apple 公证。macOS 可能拦截首次启动。请先确认下载来源和文件完整性，再查看 [Apple 的安全说明](https://support.apple.com/zh-cn/102445)。

## 使用

- 菜单栏优先显示未充电外设中的最低电量。绿色表示正在充电，红色表示达到低电量阈值。
- 每分钟自动刷新，也可以点击右上角的刷新按钮。
- 默认提醒阈值为 20%，可在面板中调整。充电时暂停低电量提醒。
- AirPods 的显示取决于系统提供的数据。系统可能分别报告左右耳，也可能只提供双耳合并电量。
- Liquid Glass 滑块可调节面板通透度。旧版系统使用兼容效果，开启“减少透明度”后会优先遵循系统设置。

只显示 macOS 提供电量数据的设备。应用依赖未公开的系统电源接口，系统更新后可能需要适配。

## 文件校验

在安装包所在目录运行以下命令，将结果与下方的 SHA-256 对照。

```sh
shasum -a 256 PowerPanel-1.4-Mac.dmg
```

750fbead1b7eee2a1ee33d7a109da4cf7d8cfe9dd6f25667a00767d4cb80c572

此仓库仅发布安装包与使用说明。

## English

**[Download PowerPanel 1.4 for Mac](https://github.com/daiziqiao537-netizen/PowerPanel/releases/download/v1.4/PowerPanel-1.4-Mac.dmg)** · macOS 13 or later · Apple silicon and Intel

Check your mouse, keyboard, and earbud batteries in the menu bar. PowerPanel refreshes every minute and highlights the lowest battery that isn’t charging. Green means charging. Red means the battery has reached your alert threshold, which defaults to 20%.

Open the DMG, drag PowerPanel (电量一览) into Applications, and launch it. Allow notifications for low-battery alerts. The interface and alerts follow your Mac’s language settings (English or Simplified Chinese).

Device support depends on what macOS reports. AirPods may show separate earbud levels or one combined reading. PowerPanel uses an undocumented power interface that may change with macOS updates.

The app is locally signed and has not been notarized by Apple. Compare the SHA-256 checksum above before opening the installer. [Apple’s security guidance](https://support.apple.com/en-us/102445)

This repository contains downloads and documentation only.
