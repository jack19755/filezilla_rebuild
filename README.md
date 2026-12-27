# FileZilla Client 3.72.1 · Windows x64 便携版

基于 [FileZilla Client 官方 SVN 主干](https://svn.filezilla-project.org/svn/FileZilla3/trunk/) r11710 的非官方构建。支持 FTP、FTPS 和 SFTP，提供简体中文和繁体中文界面。

## 下载与使用

- [下载 FileZilla Windows x64 便携版 ZIP](https://github.com/jack19755/filezilla_rebuild/raw/refs/heads/main/dist/FileZilla-3.72.1-r11710-Windows-x64-Portable.zip)
- [下载 PuTTY Windows x64 便携版（单文件 EXE，1.48 MiB）](https://github.com/jack19755/filezilla_rebuild/raw/refs/heads/main/putty.exe)
- [下载 FileZilla 对应源码 ZIP](https://github.com/jack19755/filezilla_rebuild/raw/refs/heads/main/dist/FileZilla-3.72.1-r11710-clean-source.zip)
- [查看两个 ZIP 的 SHA-256 校验值](dist/FileZilla-3.72.1-r11710-SHA256.txt)

下载 **PuTTY** 后，将 `putty.exe` 放在可写的文件夹中，双击即可运行。会话配置和主机密钥记录保存在同目录的 `PuTTY-data` 文件夹中。换电脑时请将它和 `putty.exe` 一起复制。

使用 **FileZilla** 时，请将便携版 ZIP 完整解压到可写的文件夹，再双击 `filezilla.exe`。请保留同目录的 DLL、资源和 `fzdefaults.xml`。GitHub 的 **Code → Download ZIP** 会下载整个仓库。

配置、站点和队列保存在 `settings`，资源缓存保存在 `cache`。移动时先退出应用，再复制整个目录。分享时请使用原始压缩包，以免泄露个人数据。

## 本版改动

- 删除安装器附加软件推广、专用下载插件、推广弹窗、远程推广区域和推荐注册链接。
- 移除安装渠道上报，编译时关闭自动和手动更新。请自行留意上游安全更新。
- 不包含安装器、资源管理器外壳扩展或 Storj 插件。保留用户主动使用的帮助链接、网络配置测试和可选的公网 IP 查询。

程序未进行 Windows 代码签名。已在 Wine 中验证启动、关闭、便携配置保存、FTP 目录列表和测试文件下载。尚未在原生 Windows 上测试。

## 源码与许可

仓库根目录包含修改后的源码。[构建记录](portable/BUILD.md)列出了依赖和编译参数。[便携版说明](portable/README.txt)介绍了目录布局和使用注意事项。

FileZilla Client © 2004–2026 Tim Kosse。参见 [原项目说明](README)、[作者名单](AUTHORS)和 [GPL 许可文本](COPYING)。运行库声明随便携版放在 `licenses` 目录内。

This software incorporates components from fzssh, copyright (c) 2025-2026 Tim Kosse and Business Follows Srl.
