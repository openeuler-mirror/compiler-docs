# Installing ANNC

On openEuler 24.03 LTS Next, you can install the command-line tools from the distribution RPM. To build the latest tools or run the TensorFlow and ONNX Runtime plugin examples, use the source build below, based on the official ANNC `master` branch.

## Install the distribution tools

The ANNC 0.0.5 RPM for 24.03 LTS Next (source snapshot `012e9524`) provides command-line tools such as `annc-opt` and `annc-tf-pipeline` for model conversion and compilation. Executing fused operators in TensorFlow also requires plugins built for your TensorFlow version. This RPM omits those plugins. If you do not already have matching plugins, follow the [TensorFlow build steps](./quickstart_tensorflow.md#1-build-the-tensorflow-plugins). To check the installed RPM version, run `rpm -q ANNC`.

On an AArch64 host, check whether an enabled repository provides `ANNC`. If the package is listed, install it and check that the optimizer can read an empty MLIR module. [RPM specification for Next](https://gitcode.com/src-openeuler/ANNC/blob/openEuler-24.03-LTS-Next/ANNC.spec)

```shell
dnf info --available ANNC
sudo dnf install ANNC
printf 'module {}\n' | annc-opt
```

The command should print an empty `module` and exit successfully. If the package is unavailable, check whether the enabled repositories provide AArch64 packages for 24.03 LTS Next, or build from source on one of the SP4 configurations below. The framework examples use the plugins and tools from the same source build.

## Source build environment

| Component | Requirement |
| --- | --- |
| Operating system | openEuler 24.03 LTS SP4 with the system LLVM 20 toolset, or openEuler 22.03 LTS SP4 with a separate LLVM/MLIR 20 build |
| CPU | Kunpeng 920X (AArch64) |
| LLVM/MLIR | Version 20. The 24.03 baseline is 20.1.8. CMake locates the toolchain using the LLVM and MLIR package configuration files. |
| Disk space | Several GB for the ANNC build and additional space for a separate LLVM build on 22.03 |

You need Git, curl, Python 3, pip, and permission to install system packages with `sudo`. CMake downloads nlohmann/json from a Gitee mirror during configuration.

## Build from source

### 1. Get the source

```shell
git clone https://gitcode.com/openeuler/ANNC.git --branch master
cd ANNC
```

Unless a step specifies another directory, run commands from the root of this ANNC checkout. Replace `/path/to/ANNC` with its absolute path.

### 2. Choose a Python environment

For the command-line tools alone, continue to step 3.

| Task | Environment |
| --- | --- |
| TensorFlow inference | Prepare a [TensorFlow 1.15 or 2.20 environment](./quickstart_tensorflow.md#1-build-the-tensorflow-plugins) matching your application. |
| ONNX Runtime inference | Prepare [ONNX Runtime 1.26.0](./quickstart_onnx_runtime.md#1-build-the-annc-plugin), including the libraries and wheel from the same build. |
| ANNC Python bindings | `--enable-python` requires pybind11 and nanobind. The build script can install them. |

The TensorFlow 2.20 and ONNX Runtime build examples use Python 3.11. Check it with `python3.11 --version`. If it is missing, use conda on AArch64 to run `conda create -n annc-py311 python=3.11` and `conda activate annc-py311`, then recheck the version. [Installing conda](./quickstart_tensorflow.md#12-prepare-tensorflow-115)

### 3. Install the system dependencies

On both operating systems, install the build tools, headers, and Protobuf compiler.

```shell
sudo yum install -y cmake ninja-build gcc gcc-c++ python3-devel \
  gtest-devel openssl-devel unzip rpm cpio
sudo yum install -y protobuf-devel protobuf-compiler
```

CMake and Ninja drive the build with GCC and G++. The TensorFlow plugins use OpenSSL headers. The default KDNN release-package workflow checks for `unzip`, `rpm2cpio`, and `cpio`. Both frontends use `protoc` and the Protobuf development libraries. The Python bindings use `python3-devel`, and C++ tests use `gtest-devel`.

On openEuler 24.03 LTS SP4, also install the system LLVM/MLIR 20 toolset.

```shell
sudo yum install -y llvm-toolset-20-llvm llvm-toolset-20-llvm-devel \
  llvm-toolset-20-llvm-libs llvm-toolset-20-llvm-static \
  llvm-toolset-20-llvm-mlir llvm-toolset-20-llvm-mlir-devel \
  llvm-toolset-20-llvm-mlir-static llvm-toolset-20-python3-mlir \
  llvm-toolset-20-clang
```

On openEuler 22.03 LTS SP4, the distribution LLVM packages do not supply MLIR 20. Build the toolchain in step 4.

### 4. Prepare the LLVM toolchain

**openEuler 24.03 LTS SP4.** The build detects the system toolset at its standard location or through `llvm-config-20` on `PATH`. For a custom installation, set `ANNC_LLVM_BIN` to the LLVM binary directory or pass the LLVM and MLIR package directories to CMake.

**openEuler 22.03 LTS SP4.** Obtain the [LLVM 20.1.8 source](https://github.com/llvm/llvm-project/releases/tag/llvmorg-20.1.8). Run these commands at the root of the llvm-project checkout.

```shell
cmake -G Ninja -S llvm -B llvm-build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX="$HOME/llvm" \
  -DLLVM_ENABLE_PROJECTS="clang;mlir" \
  -DLLVM_TARGETS_TO_BUILD="AArch64" \
  -DLLVM_ENABLE_ASSERTIONS=OFF
ninja -C llvm-build install
```

In the shell where you will build ANNC, set the toolchain path and return to the ANNC source directory.

```shell
export ANNC_LLVM_BIN="$HOME/llvm/bin"
"$ANNC_LLVM_BIN/mlir-opt" --version
cd /path/to/ANNC
```

For manual CMake configuration, point `LLVM_DIR` and `MLIR_DIR` to `lib/cmake/llvm` and `lib/cmake/mlir` under the installation prefix. Use `lib64` if that is where the libraries are installed. If you use a build tree directly, set `MLIR_DIR` to `<llvm-build>/tools/mlir/cmake/modules`. The optional ANNC Python bindings also require shared MLIR libraries and MLIR Python bindings built with `-DMLIR_ENABLE_BINDINGS_PYTHON=ON`.

CMake fetches nlohmann/json into `third_party/json/`. At run time, `annc` and `annc-onnx-pipeline` use the toolchain to find `mlir-opt`, `mlir-translate`, `opt`, `llc`, and `clang`. Set `ANNC_LLVM_BIN` on the target host if the toolchain has moved since the build.

ANNC Python bindings are optional. With `--enable-python`, the build script installs missing pybind11 and nanobind dependencies unless you pass `--no-install-deps`. Install TensorFlow separately when building its plugins.

### 5. Prepare the optional GEMM binary package

For GEMM epilogue code generation, obtain the complete `annc-gemm-kernels.tar.gz` from your package provider. Keep the microkernel archive, code generator library and versioned links, headers, CMake files, manifest, and licenses together.

Start with an empty or new package directory. If the archive contains `annc-gemm-kernels/manifest.json`, extract it from the ANNC source root.

```shell
mkdir -p third_party
tar -xzf /path/to/annc-gemm-kernels.tar.gz -C third_party
```

If the manifest is at the archive root, create `third_party/annc-gemm-kernels/` and extract into that directory instead. In both cases, check that `third_party/annc-gemm-kernels/manifest.json` exists.

For a different location, pass `--gemm-package-dir /path/to/package` to the build. The directory must directly contain the manifest, libraries, `cmake/`, and `include/`. Add `--require-gemm-package` to verify the package at configuration time. The equivalent CMake options are `ANNC_GEMM_PACKAGE_DIR` and `ANNC_REQUIRE_GEMM_PACKAGE`.

Installation copies the package under `<prefix>/<libdir>/annc-gemm-kernels/` and makes the base archive available at `<prefix>/<libdir>/libannc_gemm_microkernels.a`. The compiler loads the code generator during compilation. Inference executes the linked machine code. [GEMM code generation package details](https://gitcode.com/openeuler/ANNC/blob/master/docs/design/gemm/gemm-epilogue-codegen.md)

### 6. Build and install ANNC

For command-line use, run the first command below at the ANNC source root. For a framework plugin, prepare the matching environment in the [TensorFlow](./quickstart_tensorflow.md#1-build-the-tensorflow-plugins) or [ONNX Runtime](./quickstart_onnx_runtime.md#1-build-the-annc-plugin) guide first, then build once in that environment. The default installation directory is `install/`.

| Use case | Command | Installed components |
| --- | --- | --- |
| Model conversion or compilation | `./build.sh --disable-tensorflow-addon` | Compiler tools and both model frontends |
| TensorFlow 1.15 or 2.20 inference | `./build.sh --enable-tf` | Tools, TensorFlow frontend, graph optimizer, and fused operator plugins for the active TensorFlow version |
| ONNX Runtime 1.26.0 inference | `./build.sh --enable-ort` | Tools, ONNX frontend, and execution provider plugin |
| Both frameworks | `./build.sh --all` | Tools, both frontends, plugins for the active TensorFlow version, and the ONNX Runtime plugin |

## Verify the source installation

```shell
printf 'module {}\n' | ./install/bin/annc-opt
```

The optimizer should print an empty `module` and exit successfully. Verify a framework plugin with the [TensorFlow item-scoring example](https://gitcode.com/openeuler/ANNC/blob/master/docs/getting-started/examples/graphdef.py) or the [ONNX Runtime matrix multiplication example](./quickstart_onnx_runtime.md#14-verify-the-plugin). For more build options, tests, and coverage instructions, see [Building from source](https://gitcode.com/openeuler/ANNC/blob/master/docs/guides/build-from-source.md).

## Troubleshooting

**The frontend build cannot find protoc.** Install `protobuf-compiler`, confirm that `protoc --version` prints a version in the build shell, and retry the build. The TensorFlow schema generator can try downloading a fallback. The ONNX frontend requires a working `protoc`.

**Model compilation reports a missing GEMM-ASM package.** Check the extracted directory against [step 5](#5-prepare-the-optional-gemm-binary-package). If you previously built the tools without the package in this checkout, add `--clean --require-gemm-package` to the original build command. This rebuilds `build/` and checks the complete package before model compilation.
