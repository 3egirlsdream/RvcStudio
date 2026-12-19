RVC Studio 1.1.11

全面升级为纯 C# + ONNX Runtime 原生变声引擎（免 Python / PyTorch），并优化运行环境管理与桌面端视觉体验

- 全新纯 C# + ONNX Runtime 原生推理引擎（RvcStudio.Engine）：内置 HuBERT v1/v2、FCPE / RMVPE 音高提取、FAISS 索引检索、WASAPI 低延迟音频流与离线音频转换，告别 Python / PyTorch 运行时依赖。
- 运行环境一键部署全面升级为原生 ONNX + CUDA 12.8 / CUDA 11.8（直连公共镜像与 Hugging Face 加速源），无需安装 uv 或配置 Python 环境，支持断点续传与 SHA-256 完整性校验。
- 升级 Avalonia 至 12.2.2，优化窗口亚克力毛玻璃效果、音色商城卡片排版与运行环境设置界面交互体验。
- 完整安装包自动升级时支持平滑清理旧版 Python 相关残留文件，并保留用户已有模型与个人配置。


- 国内高速 CDN 下载安装包：[RVC-Studio-Setup.exe](https://cdn.thankful.top/releases/rvcstudio/v1.1.11/RVC-Studio-Setup.exe)

SHA-256: `2EDB78183165D7D1538C1DA1F45E44A3A4E037B452CC4F4A50766EF38C3C81EC`

本安装包为轻量本体客户端（< 100 MB），首次启动后会在程序内按本机显卡一键下载运行环境（支持 NVIDIA CUDA 12.8 / CUDA 11.8 / DirectML & CPU）与默认免费音色。
已安装 1.1.x 老版完整包的用户覆盖安装后可无缝沿用原运行环境，也可在「运行环境」页面迁移至独立目录。