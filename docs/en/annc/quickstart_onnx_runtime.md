# Using ANNC with ONNX Runtime

An ONNX Runtime 1.26.0 Python application loads its existing `.onnx` model. The ANNC execution provider (EP) runs computations that match enabled fusion rules. The CPU execution provider handles the remaining nodes.

For a first run, [build the plugin](#1-build-the-annc-plugin) and [verify it](#14-verify-the-plugin) with the bundled matrix multiplication model. Then [run the scoring example](#2-run-the-two-task-scoring-model) to compare predictions and latency, or [enable ANNC in your own application](#3-enable-annc-in-an-existing-python-application).

## 1. Build the ANNC plugin

On the Kunpeng host, [get the ANNC source](./installation.md#1-get-the-source), [install the system dependencies](./installation.md#3-install-the-system-dependencies), and [prepare LLVM](./installation.md#4-prepare-the-llvm-toolchain). The plugin uses the ONNX Runtime 1.26.0 headers and libraries. Inference must use the Python wheel from the same build.

| Available artifacts | Steps |
| --- | --- |
| No ONNX Runtime installation, or only a pip package | [Build ONNX Runtime](#12-build-onnx-runtime-from-source), [compile the plugin](#13-compile-the-plugin), then [verify it](#14-verify-the-plugin). |
| Wheel, sources, and Release directory from the same ONNX Runtime build | [Set the build paths](#11-use-an-existing-onnx-runtime-build), [compile the plugin](#13-compile-the-plugin), then [verify it](#14-verify-the-plugin). |

### 1.1 Use an existing ONNX Runtime build

Activate the Python environment used for inference. Set `ORT_SRC` to the ONNX Runtime source root and `ANNC_EP_ORT_BUILD_TREE` to the Release directory containing `libonnxruntime_mlas.a`.

```bash
export ORT_SRC=/path/to/onnxruntime
export ANNC_EP_ORT_BUILD_TREE=/path/to/ort-build/Release
python3 -I -c 'import onnxruntime as ort; print(ort.__version__)'
```

The reported version should be `1.26.0`. Check that the following files exist, then continue to [step 1.3](#13-compile-the-plugin).

| Location | Required files |
| --- | --- |
| `$ORT_SRC/include/onnxruntime/core/session/` | `onnxruntime_c_api.h`, `onnxruntime_ep_c_api.h` |
| `$ORT_SRC/onnxruntime/core/mlas/inc/` | `mlas.h` |
| `$ANNC_EP_ORT_BUILD_TREE/` | `libonnxruntime_mlas.a`, `libonnxruntime_common.a` |
| `_deps/` under that build directory | `kleidiai-build/libkleidiai.a`, `pytorch_cpuinfo-build/libcpuinfo.a` |
| `onnxruntime/capi/` in the installed Python package | `libonnxruntime.so.1.26.0` |

### 1.2 Build ONNX Runtime from source

Prepare GCC 12 and Python 3.11. Check both versions with `gcc --version` and `python3.11 --version`. If necessary, [prepare Python 3.11](./installation.md#2-choose-a-python-environment). For GCC 12 on openEuler 22.03 LTS SP4, see the [GCC Toolset guide](https://docs.openeuler.org/en/docs/22.03_LTS_SP4/server/development/gcc/gcc_toolset_user_guide.html).

Create a virtual environment and install CMake 3.31.6 and the build dependencies.

```bash
sudo dnf install patch
python3.11 -m venv /path/to/ort-venv
source /path/to/ort-venv/bin/activate
python3 -m pip install cmake==3.31.6 numpy==1.26.4 packaging setuptools==75.8.0 wheel build
```

Get the 1.26.0 release commit. The commands use a GitCode mirror of the Microsoft repository. The build script initializes the required submodules. [Microsoft source repository](https://github.com/microsoft/onnxruntime) · [Release version and commit](https://www.nuget.org/packages/Microsoft.ML.OnnxRuntime/1.26.0)

```bash
git init onnxruntime
cd onnxruntime
git remote add origin https://gitcode.com/GitHub_Trending/on/onnxruntime.git
git fetch --depth 1 origin 8c546c37b43caaca1fa25db430dab94b901cf277
git checkout --detach FETCH_HEAD
export ORT_SRC="$PWD"
```

Build the shared library and wheel with SVE and KleidiAI enabled. Install the wheel and check that the version is `1.26.0`. The isolated Python invocation imports the installed package even when the current directory contains the ONNX Runtime sources.

```bash
./build.sh --config Release --build_dir "$PWD/build" --cmake_generator Ninja \
  --build_shared_lib --build_wheel --skip_tests --compile_no_warning_as_error \
  --cmake_extra_defines FETCHCONTENT_TRY_FIND_PACKAGE_MODE=NEVER \
  onnxruntime_BUILD_UNIT_TESTS=OFF onnxruntime_USE_SVE=ON onnxruntime_USE_KLEIDIAI=ON
export ANNC_EP_ORT_BUILD_TREE="$PWD/build/Release"
python3 -m pip install "$ANNC_EP_ORT_BUILD_TREE"/dist/onnxruntime-1.26.0-*.whl
python3 -I -c 'import onnxruntime as ort; print(ort.__version__)'
```

### 1.3 Compile the plugin

In the same shell, change to the ANNC checkout, set the ONNX Runtime header directories, and build the plugin and tools.

```bash
cd /path/to/ANNC
export ANNC_ONNXRUNTIME_INCLUDE_DIR="$ORT_SRC/include/onnxruntime/core/session"
export ANNC_MLAS_INCLUDE_DIR="$ORT_SRC/onnxruntime/core/mlas/inc"
./build.sh --enable-ort
```

Install your application’s other dependencies and run it in the Python environment containing this wheel. Keep the ONNX Runtime Release directory. ANNC reads its static libraries when linking kernels at inference time.

### 1.4 Verify the plugin

If continuing from step 1.3, stay in the same shell and skip to the plugin paths below. In a new shell, activate the Python environment that matches the plugin, set the path to the same Release directory, and return to the ANNC checkout.

```bash
source /path/to/ort-venv/bin/activate
export ANNC_EP_ORT_BUILD_TREE=/path/to/onnxruntime/build/Release
cd /path/to/ANNC
```

If you used an existing build in step 1.1, substitute its actual Release directory.

Set the plugin paths from the ANNC source root. If you passed `--install-prefix` during the build, set `install_dir` to that directory.

```bash
ANNC_SRC="$PWD"
install_dir="$ANNC_SRC/install"
export ANNC_EP_LIBRARY="$(find "$install_dir" -name libannc_ep.so -print -quit)"
```

Check that `printf '%s\n' "$ANNC_EP_LIBRARY"` prints the absolute plugin path. If the output is empty, check the installation prefix and the build in step 1.3. Once you locate the plugin, set the tool and library paths.

```bash
export ANNC_KERNEL_LIB_PATH="$(dirname "$ANNC_EP_LIBRARY")"
export ANNC_EP_PIPELINE="$install_dir/bin/annc-onnx-pipeline"
```

Run the bundled matrix multiplication model from the ANNC source root. The script generates input and compares ANNC results with CPU results. The fusion and debug switches below apply to this run.

```bash
ANNC_EP_FUSION_TENSORDOT_MATMUL=1 ANNC_EP_DEBUG=1 \
  python3 tests/integration/ort_ep/ftdmm_aot_e2e.py --ep-library "$ANNC_EP_LIBRARY"
```

A log entry containing `[annc-ep] ctx compute:` shows that the plugin executed the fused matrix multiplication. Both `session 1: numeric match` and `session 2: numeric match` indicate that each session's output matches the CPU output within tolerance.

## 2. Run the two-task scoring model

The CGC model (`model4.onnx`) takes encoded feature vectors and produces two scores between 0 and 1, `Sigmoid_9:0` and `Sigmoid_10:0`. The script runs a batch of four samples through the complete model using the CPU and ANNC sessions.

### 2.1 Get the model

Use Git LFS to download the example model, [model4.onnx (about 111 MiB)](https://gitcode.com/gcw_DS17sIxY/onnxruntime/blob/a86cb19a6fe64c3c44e635453e95d69712961b3c/onnxruntime_test/model4.onnx). If you already have the file, go directly to [Run predictions and compare latency](#22-run-predictions-and-compare-latency).

Run the commands below in the terminal configured in step 1.4. If Git LFS is missing, install it first with `sudo dnf install git-lfs`.

```bash
cd /path/to/models
git init ort-models
cd ort-models
git lfs install --local
git remote add origin https://gitcode.com/gcw_DS17sIxY/onnxruntime.git
git sparse-checkout set --no-cone /onnxruntime_test/model4.onnx
git fetch --depth 1 --filter=blob:none origin a86cb19a6fe64c3c44e635453e95d69712961b3c
git checkout --detach FETCH_HEAD
```

### 2.2 Run predictions and compare latency

In the `ort-models` directory, enable fusion for the tensor contraction followed by matrix multiplication used in this model and run the script. Replace the model path if you obtained the file elsewhere. [Scoring example](https://gitcode.com/openeuler/ANNC/blob/master/docs/getting-started/examples/onnx_cgc.py)

```bash
ANNC_EP_FUSION_TENSORDOT_MATMUL=1 \
  python3 "$ANNC_SRC/docs/getting-started/examples/onnx_cgc.py" onnxruntime_test/model4.onnx
```

- **Scores.** The script prints the two CPU and ANNC scores for the first sample and checks agreement across the batch.
- **Execution.** The script counts ANNC nodes in the profile and raises an error if all computation ran on the CPU provider.
- **Latency.** `每批平均延迟` is the average latency for the four-sample batch after warm-up. A positive `延迟降低比例` indicates a reduction relative to the CPU session on this host.

## 3. Enable ANNC in an existing Python application

First run the model with the CPU provider and record the inputs and results. Set up the runtime paths as in [step 1.4](#14-verify-the-plugin), then update the session in your existing program. [Complete example](https://gitcode.com/openeuler/ANNC/blob/master/docs/getting-started/examples/onnx_cgc.py)

### 3.1 Choose the fusion rules

Enable a rule in the shell before launching the application. The four rules below are disabled by default. The scoring example uses the first rule. If the applicable rule is unclear, enable all four in a test shell and inspect the profile after inference.

| Computation | Command |
| --- | --- |
| Tensor contraction followed by matrix multiplication | `export ANNC_EP_FUSION_TENSORDOT_MATMUL=1` |
| Layer normalization | `export ANNC_EP_FUSION_LAYER_NORM=1` |
| Masked elementwise multiplication | `export ANNC_EP_FUSION_MASKED_MUL=1` |
| Batched matrix multiplication followed by bias addition | `export ANNC_EP_FUSION_BATCHED_MATMUL_ADD=1` |

### 3.2 Update the application

Register the plugin once per process, before creating the first inference session. Set `ANNC_EP_LIBRARY` as described in [step 1.4](#14-verify-the-plugin).

```python
import ctypes
import os
from pathlib import Path

import onnxruntime as ort
import onnxruntime.capi.onnxruntime_pybind11_state as rtpy

runtime = Path(rtpy.__file__).with_name("libonnxruntime.so.1.26.0")
ctypes.CDLL(str(runtime), mode=ctypes.RTLD_GLOBAL)
rtpy.register_execution_provider_library(
    "AnncExecutionProvider", os.environ["ANNC_EP_LIBRARY"]
)
```

List the ANNC provider before the CPU provider when constructing the session. Enable profiling for the verification run. If the application already has a session options object, reuse it from the `options.enable_profiling` line onward.

```python
options = ort.SessionOptions()
options.enable_profiling = True
session = ort.InferenceSession(
    model_path,
    sess_options=options,
    providers=["AnncExecutionProvider", "CPUExecutionProvider"],
)
```

Keep the existing `session.run(...)` call. For the verification run, add `print(session.end_profiling())` after that call to print the profile file path.

### 3.3 Verify ANNC execution

Run the application with the same inputs used for the CPU baseline.

- **Predictions.** Check that the output shapes match, floats agree within the model's tolerance, and integer or string outputs are identical.
- **Profile.** Open the JSON file whose path the application printed. An event with `cat` equal to `Node` and `args.provider` equal to `AnncExecutionProvider` confirms that ANNC executed that node. [Troubleshoot a missing ANNC node](#41-the-model-runs-but-the-profile-contains-no-annc-node)

## 4. Troubleshooting

### 4.1 The model runs but the profile contains no ANNC node

Check that the fusion flags were set before the application started and that ANNC precedes the CPU provider in the session. Retry with a fresh cache and enable compiler diagnostics.

```bash
export ANNC_EP_CACHE_DIR=$(mktemp -d)
ANNC_EP_DEBUG=1 python3 /path/to/your_app.py
```

| Log entry | Interpretation and next step |
| --- | --- |
| `runtime compile failed` | Inspect the error and recheck the paths from step 1.4. |
| `sites=0` | No computation matched the enabled rules. The CPU provider can run the prediction. |
| `sites` is greater than zero | Locate the report with `find "$ANNC_EP_CACHE_DIR" -name sites.json`. Its `pattern` field identifies the matched rule. If `claimed=0`, inspect the `drop site` messages to see why the plugin did not take those nodes. |

### 4.2 The example runs but my application cannot find crtbeginS.o

The matrix multiplication example tries to supply the GCC 12 library path on openEuler. For `cannot find crtbeginS.o` in your own program, run `gcc -print-file-name=crtbeginS.o` in its launch shell.

If it prints only the filename, check the GCC installation. If it prints an absolute path, check that the parent directory is on `LIBRARY_PATH` and that clang can locate the same GCC installation. Retry after correcting the path. [Kernel linking troubleshooting](https://gitcode.com/openeuler/ANNC/blob/master/tests/ort-ep-build-and-deploy.md)
