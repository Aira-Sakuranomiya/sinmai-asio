# 从源码构建

## 构建环境

- Windows x64
- PowerShell
- Visual Studio C++ x64 构建工具和 Windows SDK
- .NET Framework 4.7.2 Targeting Pack
- 当前游戏目录中的 Unity、MelonLoader 和 CRI 引用

编译不需要连接声卡，也不需要安装 ASIO 驱动。ASIO 驱动只在运行游戏或运行驱动探测工具时需要。

## 构建命令

在项目根目录执行：

```powershell
.\build.ps1 -GameRoot "D:\Games\Sinmai\Package" -FetchDependencies
```

首次构建会下载并校验固定版本的 ASIO SDK 和 MinHook。构建完成后，运行文件位于：

```text
build/Mods/SinmaiAsio.dll
build/UserLibs/SinmaiAsio/SinmaiAsio.Native.dll
```

把这两个目录复制到游戏目录即可安装。`.build/` 中的文件是编译中间产物、测试程序和探测工具，不需要复制到游戏中。

## 发布包

```powershell
.\package.ps1 -Version "0.3.0"
```

发布包包含运行文件、源码、配置示例、许可证和二进制清单。游戏文件、驱动、日志、统计文件和录音不会被打包。

## 开发工具

驱动探测工具位于 `.build/asio-probe.exe`。

```powershell
.\.build\asio-probe.exe --buffer 128
.\.build\asio-probe.exe --buffer 128 --silence 10
.\.build\asio-probe.exe --buffer 128 --tone 3
```

开发用的 capture、clock 和播放探针对普通用户安装没有作用，详见 `tools/` 目录和验证记录。
