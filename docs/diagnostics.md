# 诊断说明

诊断默认关闭。启用 `Diagnostics = true` 后，插件每 5 秒更新 `UserData/SinmaiAsio.stats.json`，日志只输出聚合信息，不逐回调刷屏。

## 常用字段

| 字段 | 含义 |
| --- | --- |
| `state` / `stateName` | 原生状态，包含 created、prepared、running、stopped 和 failed |
| `fault` | 原生故障编号 |
| `bufferSamples` | 实际使用的 ASIO 缓冲大小 |
| `reportedOutputMs` | 驱动报告的输出延迟，不能视为声学延迟 |
| `missingSamplesIncludingWarmup` | 回调时没有及时取得的样本数，缺失部分会补零 |
| `peakQueue` | PCM 队列达到过的最大深度 |
| `inputPeak` | 输出转换前的最大有限峰值 |
| `overRangeFrames` | 超过数字满幅的立体声帧数 |
| `limitedFrames` | 触发软限幅的帧数 |
| `invalidSamples` | 被替换为零的 NaN 或 Infinity 样本数 |
| `recoveryCount` | 自动恢复成功次数 |
| `recoveryFailures` | 自动恢复失败次数 |
| `recoveryDurationUs` | 最近一次恢复耗时 |
| `recoveryReasonName` | 最近一次恢复原因 |
| `recoveryState` | 0 正常，1 恢复中，2 恢复失败 |

## 时序字段

`callbackMaxGapUs`、`callbackGapCount`、`positionDiscontinuities` 和驱动事件计数用于区分回调时序、采样位置和设备通知。它们是软件诊断线索，不能单独证明发生了声卡欠载，也不能替代物理回录测量。

## 输出录音

`CaptureOutput = true` 后，插件会在内存中保留最近最多 30 秒实际写入 ASIO 缓冲的 PCM。创建 `UserData/SinmaiAsio.capture` 标记文件，或运行 `tools/save-capture.ps1`，插件会在后台保存 WAV 和对应的统计快照。

录音发生在驱动提交前，不能证明声卡模拟输出端没有爆音。录音文件可能包含受版权保护的游戏音乐，只应保留在本机排查。
