RVC Studio 1.1.18

完善运行环境诊断日志与进程级闪退崩溃记录

- 启动引擎时自动将系统环境、显卡与驱动版本、VC++ 运行库版本（含旧版 `msvcp140.dll` 风险告警）、CUDA/ONNX DLL 清单与 ONNX 模型资产写入 `rvc-studio-engine.log`，并支持 5MB 自动轮转。
- 细化启动实时变声与离线转档的分阶段日志（模型加载、声学/声码器/HuBERT/音高会话创建、预热推理耗时、WASAPI 设备打开与音频工作线程异常），便于精确定位卡点。
- 新增进程级崩溃记录（`CrashGuard`）：捕获未处理托管/UI 异常与 Windows 原生 SEH 崩溃（输出出错 DLL、偏移量、独立 `crash-*.log` 与 `.dmp` 转储），并在下次启动时自动检测异常退出阶段并回收 Windows 事件日志崩溃记录。


- 国内高速 CDN 下载安装包：[RVC-Studio-Setup.exe](https://cdn.thankful.top/releases/rvcstudio/v1.1.18/RVC-Studio-Setup.exe)

SHA-256: `8B7509D2559C20D3F677A34862C0C9B55DB5B405EE48F1D54C143C110964BA2D`

本安装包为轻量本体客户端（< 100 MB），首次启动后会在程序内按本机显卡一键下载运行环境（支持 NVIDIA CUDA 12.8 / CUDA 11.8 / DirectML & CPU）与默认免费音色。
已安装 1.1.x 老版完整包的用户覆盖安装后可无缝沿用原运行环境，也可在「运行环境」页面迁移至独立目录。