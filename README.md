# 启动项管理 · 离线启动器

> **推荐使用 [火绒工具箱](https://github.com/LeonIdris/Huorong-Toolbox)**。如果你常用多款工具，下载一个 EXE 就能打开七款工具和修改 HOSTS 入口，还能同时运行不同工具。[直接下载工具箱（Windows x64，约 70.5 MB）](https://github.com/LeonIdris/Huorong-Toolbox/releases/latest/download/Huorong-Toolbox.exe) · [校验文件](https://github.com/LeonIdris/Huorong-Toolbox/releases/latest/download/SHA256.txt)
>
> 只需要本工具？下方仍提供独立版下载。

**[直接下载 Autoruns-Offline.exe（Windows x64，约 9.9 MB）](https://github.com/LeonIdris/Autoruns-Offline/releases/latest/download/Autoruns-Offline.exe)** · [SHA-256 校验文件](https://github.com/LeonIdris/Autoruns-Offline/releases/latest/download/SHA256.txt)

基于火绒个人版 6.0.13.6 启动项管理组件的非官方单文件封装，内置规则库。无需安装火绒或 Sandboxie。外层启动器未签名，需要管理员权限。

## 使用方法

1. 只需下载上方 EXE。GitHub 自动生成的 Source code 压缩包不含可执行程序。
2. 核对校验值并确认信任后，双击运行，允许 Windows 管理员权限请求。
3. 等待扫描完成，切换“启动项”“服务项”“计划任务”查看列表。不要随意关闭不熟悉的系统服务或任务。

已在 Windows 11 x64 上验证连续两次启动、列表加载和正常退出。尚未实测启用、禁用、恢复或一键优化。建议先记录原始状态，逐项核对后再调整。

## 运行范围

启动器通过 Windows 筛选平台限制本次启动项管理进程直接进行 IPv4 和 IPv6 通信，并限制子进程。无法建立限制时会停止启动。原版网络代码仍保留，限制不覆盖其他系统服务代发的请求。未安装火绒驱动或常驻服务，部分操作可能受限。


## 多开与升级

不同工具现在可以同时打开，同一工具仍限一个窗口。请先退出旧版，把需要同时使用的工具更新至 v1.1.0。文件粉碎 v1.0.0 可继续使用。

已在本机验证七个窗口同时响应、启动项管理关闭后重开，以及全部正常退出后的清理。请正常关闭窗口，最后退出的工具会清理共享临时目录和注册表路径。检测到不兼容的火绒配置时会停止启动，请保留原配置。

设置和记录可能保存在 %ProgramData%\LocalUtilityData\Shared-v11，旧版设置不会自动迁移。

## 核对 v1.1.0

在下载目录打开 PowerShell，运行以下命令。

    Get-FileHash -LiteralPath '.\Autoruns-Offline.exe' -Algorithm SHA256

预期 SHA-256 为

    FC2FA30D05C8A9ED2EB0CB4F3CBBD853F72889CA3D18A2A2FAB38B47ECFD085D

[发布记录](https://github.com/LeonIdris/Autoruns-Offline/releases) · [反馈问题](https://github.com/LeonIdris/Autoruns-Offline/issues)

本项目与火绒官方无隶属关系。原版组件、规则和图标的权利归相应权利人所有。第三方许可见 notices 目录。
