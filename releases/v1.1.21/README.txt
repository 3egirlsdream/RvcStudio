RVC Studio 轻量客户端安装说明
============================

1. 直接从 GitHub Release 或 Hugging Face 镜像下载 RVC-Studio-Setup.exe（< 100 MB）。
   README.txt 和 SHA256SUMS.txt 用于查看说明与校验文件完整性。

2. 双击 RVC-Studio-Setup.exe 安装程序本体及可选的 VB-CABLE 虚拟声卡驱动。

3. 首次启动 RVC Studio 后，软件会自动检测本机显卡与驱动，并引导你在程序内一键安装
   匹配的本地运行环境（支持 NVIDIA CUDA 12.8、CUDA 11.8 及 DirectML / CPU 三档）
   与基础模型、4 个免费默认音色。
   - 运行环境默认安装在用户可写目录（%LocalAppData%\RvcStudio\Runtime），支持自定义到 D 盘；
   - 下载与维护全程免管理员权限，支持国内镜像优先 + 官方源自动回退、断点续传与校验修复。

4. 如果勾选安装 VB-CABLE，Windows 可能显示驱动确认提示，安装后必须重启。
   重启登录后 RVC Studio 会自动启动。已安装标准 VB-CABLE 时不会重复安装。

5. 老版本（1.1.x 一体化完整包）用户升级：直接覆盖安装到原目录即可，无需先卸载。
   安装程序会保留原有的 runtime 运行库、基础模型、用户音色和个人设置；打开新版后
   可直接继续使用，也可在「设置 → 运行环境管理」中一键迁移至独立 uv 环境。

6. 后续更新软件本体时，客户端支持跨硬件档位的签名小包更新，无需重新下载运行环境。

提示：主安装程序尚未使用项目方代码签名证书签名，Windows SmartScreen 可能显示提醒。
内置的 VB-CABLE 驱动安装程序保留了 VB-Audio 官方有效数字签名。
