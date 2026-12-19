RVC Studio 1.1.14

优化自动更新检查防缓存机制，确保新版本发布后第一时间检测到更新

- 更新检查请求 `stable.json` 时自动附加防缓存时间戳参数并发送 `no-cache, no-store` 请求头，避免因 CDN 边缘缓存延迟而检测不到最新发布版本。
- 新增更新检查防缓存参数与既有查询参数保留的单元测试。


- 国内高速 CDN 下载安装包：[RVC-Studio-Setup.exe](https://cdn.thankful.top/releases/rvcstudio/v1.1.14/RVC-Studio-Setup.exe)

SHA-256: `E22039D1024F1E786AEC7B883CDBEEA17D1A9903E0E5DAC9AAE06FBFFC739753`

本安装包为轻量本体客户端（< 100 MB），首次启动后会在程序内按本机显卡一键下载运行环境（支持 NVIDIA CUDA 12.8 / CUDA 11.8 / DirectML & CPU）与默认免费音色。
已安装 1.1.x 老版完整包的用户覆盖安装后可无缝沿用原运行环境，也可在「运行环境」页面迁移至独立目录。