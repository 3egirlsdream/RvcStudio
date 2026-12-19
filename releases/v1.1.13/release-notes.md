RVC Studio 1.1.13

接入魔搭（ModelScope）国内高速模型源，并修复运行环境下载超时误判取消与镜像回退问题

- 新增魔搭社区（ModelScope `xulezuo/RvcStudio`）作为「国内镜像优先」模式的第一下载源，并同步 Hugging Face（`xulezuo/RvcStudio`）及 `hf-mirror.com` 作为自动回退备用源，不开代理即可高速稳定完成 ONNX 基础模型与 4 个默认音色下载。
- 修复连接超时、响应头超时及 45 秒卡流超时被误判为「用户手动取消」的问题：超时不再静默中断，而是自动切换至下一个备用镜像并记录清晰日志。
- 为所有下载请求补充标准 `User-Agent` 请求头，支持断点续传残片校验异常时自动清理重下，并在连接下载源阶段实时展示当前项目提示。


- 国内高速 CDN 下载安装包：[RVC-Studio-Setup.exe](https://cdn.thankful.top/releases/rvcstudio/v1.1.13/RVC-Studio-Setup.exe)

SHA-256: `CADBCC8AD4BE320705C671410EBF89AD1C1F178FBE1A70DBBA66F832EE493628`

本安装包为轻量本体客户端（< 100 MB），首次启动后会在程序内按本机显卡一键下载运行环境（支持 NVIDIA CUDA 12.8 / CUDA 11.8 / DirectML & CPU）与默认免费音色。
已安装 1.1.x 老版完整包的用户覆盖安装后可无缝沿用原运行环境，也可在「运行环境」页面迁移至独立目录。