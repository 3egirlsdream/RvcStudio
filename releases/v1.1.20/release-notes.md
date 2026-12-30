RVC Studio 1.1.20

RVC Studio 1.1.20 更新说明

【问题修复】
- 彻底修复部分 Windows 11 电脑（尤其是 Insider 预览版系统）开启实时变声时程序直接闪退的问题（错误代码 0xC000001D）。
  - 定位到根本原因：.NET 10 默认开启 ReadyToRun 预编译，预编译进 exe 的机器码包含 AVX-512 指令，且不受上一版本的 AVX-512 关闭开关控制；部分系统的 CPU/虚拟化环境错误上报 AVX-512 支持，执行这些指令时触发非法指令异常。
  - 本版本关闭 ReadyToRun 预编译，改为运行时即时编译，配合 AVX-512 关闭开关，确保全部托管代码只使用 AVX2/FMA 等稳定指令集。
  - 对变声性能无实质影响；程序启动时间可能略微增加。

【诊断增强】
- 启动日志继续记录 CPU 指令集支持与运行环境信息，便于后续问题排查。

如更新后仍遇到闪退，请运行 collect-crash-info.cmd 并将生成的 rvc-crash-report.txt 反馈给我们。

- 国内高速 CDN 下载安装包：[RVC-Studio-Setup.exe](https://cdn.thankful.top/releases/rvcstudio/v1.1.20/RVC-Studio-Setup.exe)

SHA-256: `346BDB88578FFB958EDB983573B5771C88A9021FE2AE987CE5E76290D3243D34`

本安装包为轻量本体客户端（< 100 MB），首次启动后会在程序内按本机显卡一键下载运行环境（支持 NVIDIA CUDA 12.8 / CUDA 11.8 / DirectML & CPU）与默认免费音色。
已安装 1.1.x 老版完整包的用户覆盖安装后可无缝沿用原运行环境，也可在「运行环境」页面迁移至独立目录。