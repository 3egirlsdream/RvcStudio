RVC Studio 1.1.23

1.1.23 更新说明

【问题彻底修复】
- 彻底修复部分 Windows 11 电脑（包括 AMD 7800X3D 等支持 AVX-512 的机器）启动
  实时变声时闪退（错误代码 0xC000001D）的问题。
- 进一步定位确认：崩溃来自 System.Numerics.Tensors（TensorPrimitives）库中的
  AVX-512 / Vector512 向量代码路径，该路径在部分机器上执行会触发非法指令异常。
- 本版本已完全移除 TensorPrimitives 依赖，改用应用内自研的安全数学内核
  （SimdMath），仅使用标量/AVX2 及以下指令；同时 ReadyToRun（AOT 预编译）继续
  限制在 x86-64-v3（AVX2）指令集上限。
- 采用应用层直接修复方案，不再需要任何自重启、环境变量或标记文件机制：
  普通用户、健康的 AVX-512 用户均无额外重启与性能影响。

【诊断增强】
- 启动日志继续记录 CPU 型号与通过动态方法探测到的真实 CPU 指令集能力。
- 崩溃捕获继续使用首次机会 VEH，记录真实出错指令地址、机器码字节与调用栈，
  便于后续快速定位任何残留异常。

建议所有用户更新到此版本。


- 国内高速 CDN 下载安装包：[RVC-Studio-Setup.exe](https://cdn.thankful.top/releases/rvcstudio/v1.1.23/RVC-Studio-Setup.exe)

SHA-256: `5807FF8C0D30A9C34E13CEA5D8F9E035B9A3116F632400A60545FA4BAE8D841D`

本安装包为轻量本体客户端（< 100 MB），首次启动后会在程序内按本机显卡一键下载运行环境（支持 NVIDIA CUDA 12.8 / CUDA 11.8 / DirectML & CPU）与默认免费音色。
已安装 1.1.x 老版完整包的用户覆盖安装后可无缝沿用原运行环境，也可在「运行环境」页面迁移至独立目录。