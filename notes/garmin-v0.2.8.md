## 未晞 PeakMinute · Garmin FR255 v0.2.8

新增对时动画和实时同步状态

- 跟随手机进行五段律动时，准备阶段先显示呼吸光点，校准后显示倒计时。收到手机的有效确认后显示「已同步」。
- 通信波动时提示重新校准，未能确认同步时请跟随手机。独立训练仍可使用。
- 新状态提示需配合 Android v0.3.11。模拟器已验证对时、暂停和继续，实际振动与声音的同步效果仍待真机验证。

适用于 Forerunner 255 普通版（fr255），不适用于 255S 或 Music 版。同步引导推荐搭配 [Android v0.3.11](https://github.com/moonlightmh/PeakMinute-Releases/releases/tag/v0.3.11)，两端开启自动校时。

先同步待传记录并备份手机数据。在 Assets 下载 `PeakMinute-Garmin-0.2.8-fr255.prg`，用数据线把文件复制到手表的 `GARMIN/APPS` 目录，断开后在应用列表打开「未晞」。这是 GitHub 侧载包。国行 FR255 与 HyperOS 的无线连接和后台同步仍待真机验证。
