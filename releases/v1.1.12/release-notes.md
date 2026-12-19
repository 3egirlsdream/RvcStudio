RVC Studio 1.1.12

修复点击运行环境安装/补全按钮时界面卡死并闪退的问题

- 修复 `App.axaml` 中日志折叠栏样式主题（`StudioExpanderHeaderTheme`）包含非法后代选择器的问题，解决点击「一键安装运行环境 / 继续安装 / 补全缺失项」展开实时安装日志控件时触发 Avalonia 异常导致闪退的缺陷。
- 优化折叠栏标题悬停与展开态的高亮样式表现。
- 新增全局 AXAML `ControlTheme` 选择器回归测试，避免同类延迟资源崩溃再次发生。


- 国内高速 CDN 下载安装包：[RVC-Studio-Setup.exe](https://cdn.thankful.top/releases/rvcstudio/v1.1.12/RVC-Studio-Setup.exe)

SHA-256: `101771AA23AAF92B501CD9406EAB518FF75837C9ABB1DD81B58BBFF3A2FE7818`

本安装包为轻量本体客户端（< 100 MB），首次启动后会在程序内按本机显卡一键下载运行环境（支持 NVIDIA CUDA 12.8 / CUDA 11.8 / DirectML & CPU）与默认免费音色。
已安装 1.1.x 老版完整包的用户覆盖安装后可无缝沿用原运行环境，也可在「运行环境」页面迁移至独立目录。