RVC Studio 1.1.19

修复部分电脑上启动实时变声立即闪退的问题（0xC000001D 非法指令）

- 根因：部分 CPU / Windows 预览版系统对外报告支持 AVX-512 指令集，但实际执行会触发非法指令异常。FCPE 音高提取的梅尔谱计算走到 AVX-512 加速路径时进程直接崩溃（崩溃点在预热推理阶段，主程序内偏移固定）。
- 修复：通过运行时配置在 CLR 启动时禁用 AVX-512（`System.Runtime.Intrinsics.EnableAVX512F=false`），自动回退到 AVX2/FMA 加速路径，性能几乎无损；可通过环境变量 `DOTNET_EnableAVX512F=1` 手动恢复。
- 诊断增强：启动日志新增 CPU SIMD 指令集支持情况（SSE2/AVX/AVX2/FMA/AVX512）与规避开关状态，便于后续排查同类崩溃。

- 国内高速 CDN 下载安装包：[RVC-Studio-Setup.exe](https://cdn.thankful.top/releases/rvcstudio/v1.1.19/RVC-Studio-Setup.exe)

SHA-256: `35BA3830984037D29BFF6094E4B22A0CB208FA4D1570B4B7248008CDECC693CE`

本安装包为轻量本体客户端（< 100 MB），首次启动后会在程序内按本机显卡一键下载运行环境（支持 NVIDIA CUDA 12.8 / CUDA 11.8 / DirectML & CPU）与默认免费音色。
已安装 1.1.x 老版完整包的用户覆盖安装后可无缝沿用原运行环境，也可在「运行环境」页面迁移至独立目录。