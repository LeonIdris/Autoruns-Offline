# 启动项管理 · 离线启动器

**[直接下载 Autoruns-Offline.exe（Windows x64，约 9.9 MB）](https://github.com/LeonIdris/Autoruns-Offline/releases/latest/download/Autoruns-Offline.exe)** · [SHA-256 校验文件](https://github.com/LeonIdris/Autoruns-Offline/releases/latest/download/SHA256.txt)

基于火绒个人版 6.0.13.6 启动项管理组件的非官方单文件封装，内置规则库。无需安装火绒或 Sandboxie。外层启动器未签名，需要管理员权限。

## 使用方法

1. 只需下载上方 EXE。GitHub 自动生成的 Source code 压缩包不含可执行程序。
2. 核对校验值并确认信任后，双击运行，允许 Windows 管理员权限请求。
3. 等待扫描完成，切换“启动项”“服务项”“计划任务”查看列表。不要随意关闭不熟悉的系统服务或任务。

已在 Windows 11 x64 上验证连续两次启动、列表加载和正常退出。尚未实测启用、禁用、恢复或一键优化。建议先记录原始状态，逐项核对后再调整。

## 运行范围

启动器通过 Windows 筛选平台限制本次启动项管理进程直接进行 IPv4 和 IPv6 通信，并限制子进程。无法建立限制时会停止启动。原版网络代码仍保留，限制不覆盖其他系统服务代发的请求。未安装火绒驱动或常驻服务，部分操作可能受限。

一次只运行一个火绒工具。检测到已有火绒配置时会停止启动，请勿删除原有配置。程序会临时展开到 Program Files 下的独立目录，正常退出时清理临时程序、注册表路径和网络限制。设置及记录可能保存在 %ProgramData%\LocalUtilityData\Autoruns 下，请勿分享这个目录。

## 核对 v1.0.0

在下载目录打开 PowerShell，运行以下命令。

    Get-FileHash -LiteralPath '.\Autoruns-Offline.exe' -Algorithm SHA256

预期 SHA-256 为

    D6F7BDF9A10F44749D81315E79D2F27344A0F940DD3DF949DD93D19C793319B6

[发布记录](https://github.com/LeonIdris/Autoruns-Offline/releases) · [反馈问题](https://github.com/LeonIdris/Autoruns-Offline/issues)

本项目与火绒官方无隶属关系。原版组件、规则和图标的权利归相应权利人所有。第三方许可见 notices 目录。
