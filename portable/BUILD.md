# Windows x64 便携版构建记录

基于 FileZilla Client 3.72.1，SVN 主干 r11710。此版本自行构建，未设置官方发行标识。

## 源码调整

- 从 NSIS 脚本删除附加软件推广和渠道写入，移除推广脚本及其专用网络插件。
- 客户端不再接收推广界面资源，删除欢迎页和更新页的远程推广区、主窗口推广浮层及缓存选项，移除安装渠道上报和第三方推荐注册链接。
- 保留普通帮助、版本信息及签名校验代码。此便携版在编译时关闭内置更新，避免启动外部安装器。
- 将 portable/fzdefaults.xml 放在可执行文件旁，将配置和缓存分别放在便携目录的 settings 和 cache 子目录中。

## 构建环境

Linux x86_64 上运行 MinGW-w64 GCC 13 POSIX 交叉编译器，使用 Windows x64 UCRT 目标头文件与库、Boost 1.83 的头文件、GNU Autotools、gettext 和 pkg-config。wxWidgets 3.2.11、libfilezilla 0.60.1、fzssh 1.5.2、SQLite 3.55.0 等依赖取自 MSYS2 UCRT64。便携包 licenses/runtime-packages.txt 列出实际使用的依赖包和 SHA-256。

以下命令概述构建步骤。先在独立源码副本中运行 autoreconf -fi，使 pkg-config 和 wx-config 指向目标 Windows 环境。Linux 交叉编译时，确保已禁用的外壳扩展子配置也收到 --host 和 --build 参数。使用已指向 MSW 的 wx-config 时，无需再用 --host 筛选配置。

```sh
./configure --host=x86_64-w64-mingw32 --build=x86_64-linux-gnu \
  --prefix="$PWD/staging" --disable-shellext --disable-manualupdatecheck \
  --without-dbus --enable-precomp --disable-storj --with-pugixml=builtin \
  --with-wx-config="$WX_CONFIG"
make -C src/engine -j3
make -C src/pugixml
make -C src/commonui -j3
make -C src/interface -j3
make -C src/interface/resources install
make -C locales allmo
```

交叉编译使用 -O2、-DNDEBUG、-D_UCRT、-Wa,-mbig-obj、-g0 和 -mwindows。将 UCRT 的启动文件、库及与运行时匹配的 libstdc++ 导入库置于系统工具链默认库之前。本次通过 x86_64-w64-mingw32-dlltool 从目标 libstdc++-6.dll 的导出表生成导入库。

## 便携包内容

使用 src/interface/.libs 下的真实程序和本次生成的两个客户端 DLL。按 PE 导入表递归收集非系统运行库，将它们与程序放在同一目录。复制 staging/share/filezilla/resources、语言目录、portable 下的默认配置和说明、版权文件与第三方声明。不要将构建配置、本机用户数据或安装器插件放进便携包。
