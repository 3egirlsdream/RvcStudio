RVC Studio 1.1.24

RVC Studio 1.1.24 更新说明

【修复】
- 固定内置 .NET 运行时版本为 10.0.15，避免 .NET 10.0.16（coreclr.dll 10.0.1626.57010）在启动实时变声流时触发 0x80131506（Invalid Program: attempted to call a UnmanagedCallersOnly method from managed code）崩溃。


- 国内高速 CDN 下载安装包：[RVC-Studio-Setup.exe](https://cdn.thankful.top/releases/rvcstudio/v1.1.24/RVC-Studio-Setup.exe)

SHA-256: `622A74EC4F1F6FBD0E4C6A0C62CCA2C30C20D2ED22DC5D96B3C4A7813EA54EC7`

本安装包为轻量本体客户端（< 100 MB），首次启动后会在程序内按本机显卡一键下载运行环境（支持 NVIDIA CUDA 12.8 / CUDA 11.8 / DirectML & CPU）与默认免费音色。
已安装 1.1.x 老版完整包的用户覆盖安装后可无缝沿用原运行环境，也可在「运行环境」页面迁移至独立目录。