# KAD 用户指南

KAD 根据编译场景选择适用的 GCC 优化。本指南说明如何在原生 AArch64 Linux 上安装 KAD，用 GCC4OE 或 GNU GCC 编译程序，并验证安装结果。选择与所用 KAD 包配套的一种编译器即可。

## 1. 安装 KAD 和编译器

先配置发行方提供的可信软件源和公钥。已有配套编译器时，执行 `sudo dnf install kad`。需要同时安装编译器时，按所选工具链执行下面一条命令。

使用 **GCC4OE 14.3.1** 时，从提供配套构建的 openEuler 软件源安装 KAD、编译器和运行库。所选 GCC4OE 构建须包含与当前 KAD 包匹配的扩展接口。已有 KAD RPM 时，以该包发行方标明的配套构建为准。

```bash
sudo dnf install kad gcc-toolset-14-gcc gcc-toolset-14-libgcc
```

GCC4OE 的 C++ 工程还需安装同一版本的 C++ 前端。

```bash
sudo dnf install gcc-toolset-14-gcc-c++
```

使用 **GNU GCC 14.3.0** 时，安装同一构建批次的 KAD 和 GNU 工具链。`gcc-gnu14-kad-devel` 已包含 `g++` 和 C++ 标准库。

```bash
sudo dnf install kad gcc-gnu14-kad-devel
```

如需安装下载的本地 RPM，先准备好配套编译器。运行以下命令，输入 KAD RPM 的实际路径。

```bash
read -erp 'KAD RPM 路径: ' kad_rpm
kad_rpm=$(realpath -e -- "$kad_rpm") &&
    sudo dnf --setopt=localpkg_gpgcheck=1 install "$kad_rpm"
```

安装后以普通用户查看版本和激活状态。第一条命令显示所装 RPM 的版本，第二条输出中的 `status` 应为 `PACKAGE_ACTIVE`。

```bash
rpm -q kad
kadctl package current
```

## 2. 验证所选编译器

在 Bash 中选择下面一组命令。首用脚本会用指定的编译器构建、检查并运行随包样例。升级 KAD 或更换编译器后，可重新执行这一步。

**GCC4OE** 安装配套包后自动接入。发行工具链的默认路径如下；如已安装到其他目录，将 `cc` 改为实际驱动的绝对路径。

```bash
cc=/opt/openEuler/gcc-toolset-14/root/usr/bin/gcc
bash /usr/share/kad/first-use/kad-first-use.sh oe "$cc"
```

**GNU GCC** 使用上述发行子包时，在当前终端加载随包环境，再运行首用检查。自行构建的工具链请按其安装说明设置环境和 `cc` 路径。

```bash
. /opt/kad-toolchains/gnu14/enable
cc=/opt/kad-toolchains/gnu14/bin/gcc
bash /usr/share/kad/first-use/kad-first-use.sh gnu "$cc"
```

通过时脚本退出码为 `0`，最后一行如下。

```text
KAD first use: sample build and execution verified
```

若检查失败，先看脚本的错误提示。用 `"$cc" --version` 和 `rpm -q kad` 查看版本，再按发行方说明核对配套构建。若脚本给出诊断文件路径，可在本机查看详细错误。

## 3. 编译并运行自己的程序

沿用上一步的终端和 `cc` 设置，在空目录创建 `main.c`。

```bash
cat > main.c <<'EOF'
#include <stdio.h>

int main(void)
{
    return puts("ok") == EOF;
}
EOF
```

以下 GCC4OE 示例在编译机上运行。`-mcpu=native` 按本机处理器生成代码。构建部署版本时，请按部署环境选择 GCC 目标选项。需要显式关闭 KAD 时，可在编译命令中加 `-fkad=off`。

```bash
"$cc" -O3 -mcpu=native main.c -o app && ./app
```

GNU GCC 在编译命令中指定插件。

```bash
"$cc" -O3 -fplugin=/usr/lib64/kad/kad.so main.c -o app && ./app
```

两种方式运行此示例均应输出 `ok`，退出码为 `0`。部署自己的程序时，目标机无需安装 KAD。请在实际部署环境中用预期输入运行程序并核对结果，分发时保留适用的许可证通知。随包许可证位于 `/usr/share/licenses/kad/`。

编译和链接 C++ 程序时，使用所选工具链的 `g++` 驱动。以上述安装路径为例，GCC4OE 使用 `/opt/openEuler/gcc-toolset-14/root/usr/bin/g++`，GNU GCC 使用 `/opt/kad-toolchains/gnu14/bin/g++`。

## 4. 工程集成与升级

使用 GNU GCC 和 CMake 3.20 及以上版本时，可选用 Unix Makefiles 或 Ninja。首次配置 C++ 工程时，可用 `-DCMAKE_CXX_COMPILER=/opt/kad-toolchains/gnu14/bin/g++` 选择配套驱动。将 `/usr/share/kad/cmake/KADGNU.cmake` 复制到工程的 `cmake/` 目录，在 `CMakeLists.txt` 中定义目标后加入以下两行。

```cmake
include(cmake/KADGNU.cmake)
kad_gnu_enable(TARGETS app)
```

多个本地目标共同生成程序时，在这些目标全部定义后一次列全，例如 `kad_gnu_enable(TARGETS core app)`。工程已启用 LTO 时使用 `kad_gnu_enable(LTO TARGETS core app)`，保留原有 LTO 编译和链接设置。使用 GCC 并行 LTO 时，构建机还需安装 GNU make。

配置输出 `KAD GNU: enabled` 表示工程使用了配套插件，`KAD GNU: native` 表示使用 GNU GCC 原生配置。编译器升级后，请重跑首用检查；如插件失配，请安装与 KAD 配套的编译器，或使用该编译器的开发头重新构建 KAD。若链接提示需要重编，请从源码重建相关对象、静态库和程序。

对于使用 C++ 指针 `dynamic_cast` 且会卸载、重载动态库的程序，若旧版 GCC4OE 按虚表地址缓存转换结果，请用 `-fno-unsafe-dynamic-cast-cache` 重新编译相关源文件并重新链接。升级编译器后也需重编含旧缓存的对象文件。

配套开发包的构建配方见 [GCC4OE SPEC](https://gitcode.com/openeuler/kad/blob/master/packaging/oe-extension-devel/gcc-oe14-extension-source.spec) 和 [GNU GCC SPEC](https://gitcode.com/openeuler/kad/blob/master/packaging/gnu14-devel/gcc-gnu14-kad-devel.spec)。

## 5. 卸载

待相关编译结束后，运行 `sudo dnf remove kad`。如报告 `PACKAGE_BUSY`，先等待仍在运行的编译结束，再重试卸载。若仍有项目固定引用，且已确认可以释放，用创建时的项目名替换下面的 `PROJECT_ID` 后执行。

```bash
sudo kadctl project unpin --state-root /var/lib/kad --project PROJECT_ID
sudo dnf remove kad
```

直接使用 GNU 插件选项的工程应移除对应的 `-fplugin` 参数。卸载后，`/var/lib/kad` 中的管理状态会保留，供恢复或重新安装使用。若报告状态完整性错误，请保留诊断信息和状态备份，由管理员处理。
