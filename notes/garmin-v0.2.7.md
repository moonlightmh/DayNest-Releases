## 未晞 PeakMinute · Garmin FR255 v0.2.7

适用于 Forerunner 255 普通版（fr255），不适用于 255S、Music 版或其他机型。同步引导请配套使用 [Android v0.3.10](https://github.com/moonlightmh/PeakMinute-Releases/releases/tag/v0.3.10)，两端均开启自动校时。

### 本版变化

- 独立训练增加 9 秒准备时间。跟随手机训练时，手表显示与手机一致的准备倒计时。
- 暂停后保留训练进度，继续时先倒计时。完成两分钟训练后，手表显示 12 秒放松倒计时。
- 晨息 V4.1 伴奏与动作提示音由手机播放，手表通过画面和振动提示动作。两端提示不一致时，请以手机为准。

### 安装

请先同步待传记录并备份手机数据。在下方 Assets 下载 `PeakMinute-Garmin-0.2.7-fr255.prg`，用数据线连接手表，将文件复制到手表存储的 `GARMIN/APPS` 文件夹，断开后在手表应用列表打开「未晞」。Mac 用户可用 OpenMTP 复制。

这是 GitHub 侧载包。模拟器已验证准备、动作切换和暂停恢复，偶有读秒偏差。国行 FR255 与 HyperOS 4 的蓝牙断连重连、震动和音频对齐尚待真机验证。
