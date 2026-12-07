# KAD User Guide

KAD selects GCC optimizations for a given compilation scenario. This guide explains how to install KAD on native AArch64 Linux, verify the installation, and compile a program with GCC for openEuler (GCC4OE) or GNU GCC. You need one compiler that matches your KAD package.

## 1. Install KAD and a compiler

Configure your distribution's trusted software repositories and signing keys. If you already have a matching compiler, run `sudo dnf install kad`. To install the compiler and KAD together, choose the command for your toolchain.

For **GCC4OE 14.3.1**, install KAD, the compiler, and its runtime library from an openEuler repository that provides matching builds. The GCC4OE build must provide the extension interface required by your KAD package. If you already have a KAD RPM, check which GCC4OE build its distributor specifies.

```bash
sudo dnf install kad gcc-toolset-14-gcc gcc-toolset-14-libgcc
```

For GCC4OE C++ projects, also install the matching C++ frontend.

```bash
sudo dnf install gcc-toolset-14-gcc-c++
```

For **GNU GCC 14.3.0**, install KAD and the GNU toolchain from the same package build. The `gcc-gnu14-kad-devel` package includes `g++` and the C++ standard library.

```bash
sudo dnf install kad gcc-gnu14-kad-devel
```

To install a downloaded KAD RPM, first install the matching compiler. Run the following commands and enter the path to your RPM when prompted.

```bash
read -erp 'Path to the KAD RPM: ' kad_rpm
kad_rpm=$(realpath -e -- "$kad_rpm") &&
    sudo dnf --setopt=localpkg_gpgcheck=1 install "$kad_rpm"
```

After installation, run the following commands as a regular user. The first command shows the installed RPM version. The `status` field in the second command's output should be `PACKAGE_ACTIVE`.

```bash
rpm -q kad
kadctl package current
```

## 2. Verify the selected compiler

In Bash, run the commands for your compiler. The first-use script uses that compiler to build, inspect, and run a sample included with KAD. Repeat the check after upgrading KAD or changing compilers.

**GCC4OE** picks up KAD automatically once the matching packages are installed. The following example uses the distribution toolchain's default path. If your installation uses a different path, set `cc` to the absolute path of the compiler driver.

```bash
cc=/opt/openEuler/gcc-toolset-14/root/usr/bin/gcc
bash /usr/share/kad/first-use/kad-first-use.sh oe "$cc"
```

For **GNU GCC**, load the environment provided by the distribution package into your current shell before running the first-use check. If you built the toolchain yourself, follow its installation instructions to set up the environment and the `cc` path.

```bash
. /opt/kad-toolchains/gnu14/enable
cc=/opt/kad-toolchains/gnu14/bin/gcc
bash /usr/share/kad/first-use/kad-first-use.sh gnu "$cc"
```

On success, the script exits with status `0` and prints this final line.

```text
KAD first use: sample build and execution verified
```

If the check fails, read the script's error message. Use `"$cc" --version` and `rpm -q kad` to see the installed versions, then check the distributor's instructions for the matching builds. If the script prints a diagnostic file path, open that file locally for details.

## 3. Compile and run your own program

In the same shell, keep the `cc` setting from the previous step. Create `main.c` in an empty directory.

```bash
cat > main.c <<'EOF'
#include <stdio.h>

int main(void)
{
    return puts("ok") == EOF;
}
EOF
```

The following GCC4OE example runs on the build machine. The `-mcpu=native` option targets that machine's processor. For a deployment build, choose GCC target options that match the deployment environment. To turn off KAD for a compilation, add `-fkad=off` to the compiler command.

```bash
"$cc" -O3 -mcpu=native main.c -o app && ./app
```

With GNU GCC, specify the plugin on the compiler command line.

```bash
"$cc" -O3 -fplugin=/usr/lib64/kad/kad.so main.c -o app && ./app
```

With either compiler, the example should print `ok` and exit with status `0`. The machines where you deploy your programs do not need KAD installed. Test the program with expected inputs in its actual deployment environment and check the results. When distributing the program, retain the applicable license notices. KAD installs its license files in `/usr/share/licenses/kad/`.

Compile and link C++ programs with the `g++` driver from your chosen toolchain. With the installation paths above, use `/opt/openEuler/gcc-toolset-14/root/usr/bin/g++` for GCC4OE or `/opt/kad-toolchains/gnu14/bin/g++` for GNU GCC.

## 4. Integrate with a project and handle upgrades

With GNU GCC and CMake 3.20 or later, choose the Unix Makefiles or Ninja generator. When configuring a C++ project for the first time, select the matching driver with `-DCMAKE_CXX_COMPILER=/opt/kad-toolchains/gnu14/bin/g++`. Copy `/usr/share/kad/cmake/KADGNU.cmake` into your project's `cmake/` directory. Add these lines to `CMakeLists.txt` after defining your target.

```cmake
include(cmake/KADGNU.cmake)
kad_gnu_enable(TARGETS app)
```

If several local targets contribute to the program, list them in one call after defining them all, for example `kad_gnu_enable(TARGETS core app)`. If the project already uses link-time optimization (LTO), use `kad_gnu_enable(LTO TARGETS core app)` and keep the project's existing LTO compile and link settings. Install GNU make on the build machine when using GCC's parallel LTO.

During configuration, `KAD GNU: enabled` means the project uses the matching plugin. `KAD GNU: native` means it uses the native GNU GCC configuration. After upgrading the compiler, repeat the first-use check. If the plugin no longer matches, install a compiler that matches KAD or rebuild KAD with the development headers for your compiler. If a link diagnostic requests a rebuild, rebuild the affected objects, static libraries, and programs from source.

For C++ programs that use pointer `dynamic_cast` and unload and reload shared libraries, check whether your GCC4OE version caches cast results by virtual table address. If an older version does so, recompile the affected source files with `-fno-unsafe-dynamic-cast-cache` and relink. After upgrading the compiler, also rebuild any objects that contain the old cache.

For the development package build recipes, see the [GCC4OE spec file](https://gitcode.com/openeuler/kad/blob/master/packaging/oe-extension-devel/gcc-oe14-extension-source.spec) and the [GNU GCC spec file](https://gitcode.com/openeuler/kad/blob/master/packaging/gnu14-devel/gcc-gnu14-kad-devel.spec).

## 5. Uninstall KAD

Wait for compilations that use KAD to finish, then run `sudo dnf remove kad`. If it reports `PACKAGE_BUSY`, wait for any active compilations and try again. If a project still holds a pin and you have confirmed you can release it, replace `PROJECT_ID` with the project name used to create the pin and run the following commands.

```bash
sudo kadctl project unpin --state-root /var/lib/kad --project PROJECT_ID
sudo dnf remove kad
```

Remove the corresponding `-fplugin` option from projects that specify the GNU plugin directly. The package preserves its management state in `/var/lib/kad` after removal for recovery or reinstallation. If you see a state integrity error, keep the diagnostics and a backup of the state for your administrator.
