## 未晞 PeakMinute · Garmin FR255 v0.2.6

适用于 Forerunner 255 普通版（fr255），不适用于 255S、Music 版或其他机型。同步引导请配套使用 [Android v0.3.9](https://github.com/moonlightmh/PeakMinute-Releases/releases/tag/v0.3.9)，两端均开启自动校时。

### 本版变化

- 五段律动根据手机约定的时间起步，运行中定期校准并回传实际进度。
- 暂停后保留进度，通信恢复后可重新跟随。按 BACK 主动退出后，本次训练不会自动重开。
- 调整阶段配色、动作进度环和倒计时显示。两端提示不一致时，请以手机为准。

### 安装

请先同步待传记录并备份手机数据。在下方 Assets 下载 `PeakMinute-Garmin-0.2.6-fr255.prg`，用数据线连接手表，将文件复制到手表存储的 `GARMIN/APPS` 文件夹，断开后在手表应用列表打开「未晞」。Mac 用户可用 OpenMTP 复制。

这是 GitHub 侧载包。模拟器已验证暂停继续和短时通信阻塞后的恢复，偶有读秒偏差。国行 FR255 与 HyperOS 4 的蓝牙断连重连、震动和音频对齐尚待真机验证。
