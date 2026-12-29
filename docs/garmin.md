# Garmin 手表安装准备

[返回下载首页](../README.md) · [兼容表](compatibility.md) · [配对步骤](pairing.md)

**[独立侧载预览版](https://github.com/moonlightmh/PeakMinute-Releases/releases/tag/garmin-v0.1.0-preview)** 使用开发者签名。Android v0.2.1-preview 无法配对。记录仅保存在表端，每月复用相同日号的存储空间。 首款适配目标为 Forerunner 255 普通版（`fr255`）。目前已在模拟器验证部分操作，国行真机仍待验证。255S、Music 版及其他型号暂未列入兼容范围。

## 如何安装

安装前以对应版本说明为准。

1. 核对手表完整型号、固件要求和[兼容的 Android 版本](compatibility.md)。只有标签以 `garmin-v` 开头且附件注明 `fr255` 的版本才适用。
2. 下载同一版本的 `.prg` 和 `.prg.sha256`。在 Mac 上进入下载目录，执行 `shasum -a 256 -c 文件名.prg.sha256`，将文件名换成实际名称。失败时请勿安装。
3. 用支持数据传输的 USB 线将手表连接电脑。只有在电脑可以访问该手表的文件目录时，才将 PRG 复制到 `GARMIN/APPS`。不要覆盖其他应用或删除已有文件。若目录不可见，请先检查数据线与设备的文件传输支持。
4. 等待复制完成，安全断开设备，从手表应用列表打开未晞。本版仅供独立使用。

侧载步骤参考 [Garmin Connect IQ 官方说明](https://developer.garmin.com/connect-iq/connect-iq-basics/your-first-app/)。尚未上架 Connect IQ 商店。

## 开发预览中的操作

- 选中饮水习惯，按 START 记一杯。短提示期间按 BACK 可撤销，长按 UP 可调整下一杯容量。
- 阅读或运动习惯按 START 开始计时，再按可暂停或继续。按 BACK 结束，确认后保存。
- 手表概览显示上次同步的进度。重新打开手表应用后才能获取手机上的新变化。

当前饮水打卡需要手动操作，未晞不会自动识别喝水动作。
