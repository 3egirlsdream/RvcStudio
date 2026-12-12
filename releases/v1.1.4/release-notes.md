RVC Studio 1.1.4

优化引擎冷启动速度与进度提示，增强音频设备与耳返容错

- 后台控制服务启动后立即响应并回报初始化阶段，结合按需懒加载与字节码预编译，解决高负载或杀软扫描导致的 90 秒启动超时问题。
- 客户端引擎启动改为分阶段活动续期等待，实时展示后台初始化进度，并在超时或失败时给出更清晰的中文排查建议。
- 增强实时音频流与耳返监听容错：自动对齐输入/输出 HostAPI、非独占 WASAPI 启用自动格式转换，遇到 PortAudio -9996（无效设备）时自动刷新设备列表并重试。
- 在音频路由区域新增驱动接口不一致提醒，方便快速排查跨接口（如 ASIO 与 WASAPI 混选）导致的开流失败。

已安装 1.1.0 或更新版本且运行环境兼容的用户，可直接在软件内下载小包更新。新用户可下载完整离线安装包。


[下载单文件完整离线安装包 RVC-Studio-NVIDIA-Setup.exe](https://huggingface.co/xulezuo/RvcStudio/resolve/main/releases/v1.1.4/RVC-Studio-NVIDIA-Setup.exe?download=true)

SHA-256: `B9641EDC6DBB392144D015A093B68A3AF5618D5DB223A6A93E35DDB0C915DA3A`

安装包包含程序、Python、PyTorch CUDA 运行环境和默认模型，不需要额外 BIN 分卷。
已安装 1.1.0 或更新版本且运行环境兼容的用户，可直接在软件内下载小包更新。