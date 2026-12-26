# Sinmai ASIO

为 Sinmai 提供低延迟 ASIO 音频输出的 MelonLoader 插件。

## 适用范围

- Windows x64
- Sinmai DX 1.70
- MelonLoader 0.6.4
- 48 kHz 双声道输出
- 需要声卡厂商提供的 64 位 ASIO 驱动
- 已在 Yamaha UR22C 与 Yamaha Steinberg USB ASIO 上验证

项目支持其他 ASIO 驱动，但设备、格式和缓冲能力需要自行确认。汉化版 `Assembly-CSharp.dll` 只要保留兼容的音频接口即可使用。

## 安装

1. 关闭游戏。
2. 安装并配置声卡的 64 位 ASIO 驱动。
3. 从发布包复制以下两个文件到游戏目录，并合并文件夹。

```text
Mods/SinmaiAsio.dll
UserLibs/SinmaiAsio/SinmaiAsio.Native.dll
```

首次启动会自动生成 `SinmaiAsio.toml`。已有配置不会被覆盖，缺少的选项会自动补齐。配置错误时，终端会显示具体原因，原文件会保留。

升级到 0.3.0 时请同时替换两个 DLL，旧版 DLL 不要与新版混用。

## 配置

```toml
Enabled = true
Driver = "Yamaha Steinberg USB ASIO"
BufferSamples = 0
LeftChannel = 0
RightChannel = 1
Diagnostics = false
CaptureOutput = false
SoftLimiter = false
```

常用选项如下。

| 选项 | 说明 |
| --- | --- |
| `Enabled` | 是否启用 ASIO 输出 |
| `Driver` | ASIO 驱动注册名称，不是 Windows 设备名称 |
| `BufferSamples` | `0` 自动跟随驱动首选值，也可以填写驱动支持的缓冲大小 |
| `LeftChannel` / `RightChannel` | 输出通道编号，从 0 开始，必须不同 |
| `Diagnostics` | 写入统计文件并增加诊断日志，平时建议关闭 |
| `CaptureOutput` | 保留最近一段 ASIO PCM，排查爆音时使用 |
| `SoftLimiter` | 软限幅，默认关闭，开启后会改变高电平声音 |

推荐先使用驱动面板的 128 samples。确认稳定后再尝试更小的缓冲。缓冲越小，延迟越低，但越容易欠载。

采样率固定为 48 kHz。游戏运行中如果驱动请求重置、修改缓冲或发生短暂回调中断，插件会自动重新建立 ASIO 输出。恢复失败时会停止输出并提示原因。

## 日志与排查

正常运行只记录启动信息和错误，不会持续刷屏。

- 日志文件：`MelonLoader/Latest.log`
- 统计文件：`UserData/SinmaiAsio.stats.json`

需要排查问题时，将 `Diagnostics = true` 后重启游戏。统计文件每 5 秒更新一次，可以使用项目中的工具汇总。

```powershell
.\tools\summarize-stats.ps1 -Path "D:\Games\Sinmai\Package\UserData\SinmaiAsio.stats.json"
```

如果听到爆音，可以同时开启 `CaptureOutput = true`。保持游戏运行，然后执行：

```powershell
.\tools\save-capture.ps1 -GameRoot "D:\Games\Sinmai\Package"
```

录音会保存到游戏目录的 `UserData/`。录音可能包含游戏音乐，只用于本机排查，不要上传到公开渠道。

遇到配置错误时，请把终端提示和 `MelonLoader/Latest.log` 一起保留。报告问题时请提供游戏版本、插件版本、声卡驱动、Buffer Size 和相关日志，不要提交游戏 DLL 或音频资源。

## 卸载

关闭游戏后删除以下文件即可。

```text
Mods/SinmaiAsio.dll
UserLibs/SinmaiAsio/SinmaiAsio.Native.dll
```

`SinmaiAsio.toml` 和统计文件可以自行删除或保留。

## 从源码构建

源码构建说明见 [docs/build.md](docs/build.md)。原生实现和线程模型见 [docs/architecture.md](docs/architecture.md)。诊断字段说明见 [docs/diagnostics.md](docs/diagnostics.md)。验证记录见 [docs/validation.md](docs/validation.md)。

## 许可证

本项目采用 [GPL-3.0-only](LICENSE)。
