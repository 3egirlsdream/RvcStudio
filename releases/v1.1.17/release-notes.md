RVC Studio 1.1.17

彻底修复快捷音色条阴影被裁切的问题

- 修复 Avalonia ItemsControl 默认 `ClipToBounds=True` 导致音色按钮阴影在自身边界被硬裁切的问题，改为 `ClipToBounds="False"` 并使用 `Padding="12,10"`。
- 实测渲染确认激活态与普通态音色按钮在上下及首尾边缘的阴影均完整自然过渡。

- 国内高速 CDN 下载安装包：[RVC-Studio-Setup.exe](https://cdn.thankful.top/releases/rvcstudio/v1.1.17/RVC-Studio-Setup.exe)

SHA-256: `91543D33773682224B395828E3BDDA31FF9199EFFB08EC8A1D6A4724E49D5D6A`

本安装包为轻量本体客户端（< 100 MB），首次启动后会在程序内按本机显卡一键下载运行环境（支持 NVIDIA CUDA 12.8 / CUDA 11.8 / DirectML & CPU）与默认免费音色。
已安装 1.1.x 老版完整包的用户覆盖安装后可无缝沿用原运行环境，也可在「运行环境」页面迁移至独立目录。