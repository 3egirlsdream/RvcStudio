RVC Studio 1.1.8

全新桌面窗口框架与标题栏菜单系统，升级 Avalonia 12.2 并优化实时变声界面

- 升级桌面框架至 Avalonia 12.2.1，全面重构应用主窗口与全部弹窗为统一自定义无边框桌面窗体（DesktopChromeWindow / DesktopDialogWindow），支持统一标题栏、窗口控制与全屏切换。
- 主窗口顶部新增集成标题栏与下拉菜单（文件、控制、视图、管理等），支持侧边栏快速收起/展开、顶部快捷启停实时变声以及账号菜单与关于弹窗。
- 重构账号登录/注册/注销与会员弹窗交互，统一弹窗标题栏样式、毛玻璃浮层与全局遮罩联动体验。
- 优化实时变声（VoiceBox）工作区布局与交互细节，提升桌面端整体视觉一致性。


- 国内高速 CDN 下载安装包：[RVC-Studio-Setup.exe](https://cdn.thankful.top/releases/rvcstudio/v1.1.8/RVC-Studio-Setup.exe)

SHA-256: `5CE71B8EA2581A66EF2A50B2643F858DF72A3D826DF90A99B932F334CB8839C7`

本安装包为轻量本体客户端（< 100 MB），首次启动后会在程序内按本机显卡一键下载运行环境（支持 NVIDIA CUDA 12.8 / CUDA 11.8 / DirectML & CPU）与默认免费音色。
已安装 1.1.x 老版完整包的用户覆盖安装后可无缝沿用原运行环境，也可在「运行环境」页面迁移至独立目录。