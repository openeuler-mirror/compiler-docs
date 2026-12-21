# Using ANNC with TensorFlow

Build the plugins for your TensorFlow version (1.15 or 2.20). Once the tools and plugins are installed, choose a task.

- [Run Wide & Deep](#2-run-the-recommendation-model) to compare predictions and throughput.
- [Compile a TensorFlow graph](#3-compile-a-tensorflow-graph) if your Python program loads a GraphDef from a `.pb` file.
- [Enable ANNC in TensorFlow Serving](#4-enable-annc-in-tensorflow-serving) if your service hosts a SavedModel.

## 1. Build the TensorFlow plugins

On the Kunpeng host, [get the ANNC source](./installation.md#1-get-the-source), [install the system dependencies](./installation.md#3-install-the-system-dependencies), and [prepare LLVM](./installation.md#4-prepare-the-llvm-toolchain). For GEMM-ASM, also [prepare the binary package](./installation.md#5-prepare-the-optional-gemm-binary-package).

Choose the environment matching your application and then build the plugins once. If you need both TensorFlow versions, use a separate shell, Python environment, and ANNC checkout for each so their compiler flags and plugins remain separate.

### 1.1 Prepare TensorFlow 2.20

Activate your existing TensorFlow 2.20 environment. To create one, [prepare Python 3.11](./installation.md#2-choose-a-python-environment), then run the following at the ANNC source root with Python 3.11. [ANNC Python requirements](https://gitcode.com/openeuler/ANNC/blob/master/requirements.txt)

```bash
python3.11 -m venv /path/to/tf220-venv
source /path/to/tf220-venv/bin/activate
python3 -m pip install -r requirements.txt
```

### 1.2 Prepare TensorFlow 1.15

The example uses the Ascend AArch64 wheel and Python 3.7. Activate an existing matching environment or create one with conda. If conda is not installed, download the [Miniconda AArch64 installer](https://repo.anaconda.com/miniconda/Miniconda3-py311_24.11.1-0-Linux-aarch64.sh) and run the following in the download directory.

```bash
bash Miniconda3-py311_24.11.1-0-Linux-aarch64.sh -b -p "$HOME/miniconda3"
source "$HOME/miniconda3/etc/profile.d/conda.sh"
```

Create and activate the environment.

```bash
conda create -n annc-tf115 -c conda-forge python=3.7 'pip<24.1' numpy=1.19.5 h5py=2.10
conda activate annc-tf115
```

Download the [TensorFlow 1.15.0 AArch64 wheel](https://ascend-repo.obs.cn-east-2.myhuaweicloud.com/MindX/OpenSource/python/packages/tensorflow-1.15.0-cp37-cp37m-manylinux2014_aarch64.whl) and install it from the download directory. The C++ standard and ABI settings below match this wheel. For another package, use the settings with which it was built.

```bash
python3 -m pip install numpy==1.19.5 protobuf==3.20.3 h5py==2.10.0 ./tensorflow-1.15.0-*.whl
export ANNC_TENSORFLOW_CXX_STANDARD=14
export ANNC_TENSORFLOW_CXX11_ABI=0
```

### 1.3 Build the plugins

In the chosen Python environment, check that the version matches the target application, then build from the ANNC source root.

```bash
cd /path/to/ANNC
python3 -c 'import tensorflow as tf; print(tf.__version__)'
./build.sh --enable-tf
find install -name libannc_fused_op.so
```

The compiler pipeline is `install/bin/annc-tf-pipeline`. The last command locates the fused operator plugin. The graph optimizer plugin, `libannc_optimizer.so`, is installed alongside it.

## 2. Run the recommendation model

Wide & Deep predicts click probability from numerical and categorical features. The example loads a trained model and compares native TensorFlow with ANNC on the same batch of 96 samples.

### 2.1 Get the model and weights

In a directory for models, check out the specified Wide & Deep model and its weights. [openEuler benchmark models](https://atomgit.com/openeuler/sra_benchmark)

```bash
cd /path/to/models
git clone --filter=blob:none --no-checkout https://atomgit.com/openeuler/sra_benchmark.git
cd sra_benchmark
model=modelzoo/wide_and_deep/result/model_WIDE_AND_DEEP/1731296400/1
git sparse-checkout set "$model"
git checkout --detach b7dc9ed372bb94fc7b18d09594cbd633e710d5f7
```

### 2.2 Run predictions

Stay in the same shell and model repository so that `$model` points to the checked-out directory. Use the Python environment that built the plugins. Set `ANNC_LIB_DIR` to the actual directory reported in step 1.3 and use the pipeline from the same installation. [Wide & Deep example](https://gitcode.com/openeuler/ANNC/blob/master/docs/getting-started/examples/wide_and_deep.py)

```bash
export ANNC_LIB_DIR=/path/to/ANNC/install/lib64
export ANNC_FUSED_OP_PATH="$ANNC_LIB_DIR/libannc_fused_op.so"
export ANNC_PIPELINE_PATH=/path/to/ANNC/install/bin/annc-tf-pipeline
python3 /path/to/ANNC/docs/getting-started/examples/wide_and_deep.py "$model"
```

The script prints `预测结果一致` when all 96 predictions agree within tolerance and at least one ANNC fused node executed. A mismatch or an empty fused-node count raises an error. After warm-up, `每秒处理样本数` reports samples per second for each configuration. A positive `吞吐量变化` means higher throughput than native TensorFlow on this host.

## 3. Compile a TensorFlow graph

Run your existing GraphDef application once and record its inputs and predictions as a baseline. Use the tools and plugins from [step 1.3](#13-build-the-plugins). The [item-scoring example](https://gitcode.com/openeuler/ANNC/blob/master/docs/getting-started/examples/graphdef.py) demonstrates compilation, inference, and verification.

### 3.1 Compile the model

Set `--output_tensor` to the tensor your application reads. For example, `sess.run("scores:0", feed_dict=feeds)` reads `scores:0`. If the program passes a tensor object to `sess.run`, inspect its `.name` and remove any prefix added when importing the graph. Specify one option per output to keep.

```bash
/path/to/ANNC/install/bin/annc-tf-pipeline --input_graphdef /path/to/model.pb \
  --output_tensor '<output-tensor-name>' \
  --output_graphdef annc-model/rewritten.pb --work_dir annc-model
```

The rewritten graph is `annc-model/rewritten.pb`. Keep the entire `annc-model/` directory at its compile-time location because the graph reads companion artifacts there.

### 3.2 Update the Python application

After `import tensorflow as tf` and before importing the graph, load the TensorFlow runtime and the ANNC operator library. Use the library path from step 1.3.

```python
import ctypes
from pathlib import Path

runtime = Path(tf.sysconfig.get_lib()) / "python/_pywrap_tensorflow_internal.so"
ctypes.CDLL(str(runtime), mode=ctypes.RTLD_GLOBAL)
tf.load_op_library("/path/to/libannc_fused_op.so")
```

Load `annc-model/rewritten.pb` and reuse the original inputs and `sess.run` call. Prefix the application command with `ANNC_FUSED_PROFILE=1 ANNC_FUSED_PROFILE_INTERVAL=1` and run it on the baseline inputs.

Compare the scores within the tolerance for your model. A TensorFlow INFO log entry containing `[ANNC-FUSED-PROFILE]` with `count` greater than zero confirms that a fused operator ran. [Troubleshoot missing execution counts](#52-predictions-match-but-the-fused-operator-count-is-missing)

## 4. Enable ANNC in TensorFlow Serving

Use your existing client to send a prediction request to the deployed SavedModel. Save the inputs and response for comparison.

### 4.1 Configure the service

1. Place `libannc_optimizer.so` and `libannc_fused_op.so` in the same directory. Both must match the TensorFlow version and ABI of the server. Prefix `tensorflow_model_server` in the launch command with `LD_PRELOAD=/path/to/libannc_optimizer.so`. The server binary must export the Grappler optimizer registration symbols.

2. Enable `ANNCOptimizer` using the configuration file your service already uses. [Example ANNC session configuration](https://gitcode.com/openeuler/ANNC/blob/master/tensorflow_addons/session_config.pbtxt)

   - **Serving 2.20.** Add `--tensorflow_session_config_file=/path/to/session_config.pbtxt` to the launch command. If you already have a session configuration, merge the `optimizers: "ANNCOptimizer"` entry and the corresponding `custom_optimizers` entry into `graph_options.rewrite_options`. [Serving 2.20 flags](https://github.com/tensorflow/serving/blob/2.20.0/tensorflow_serving/model_servers/main.cc)
   - **Serving 1.15.** Use `--platform_config_file=/path/to/platform.pbtxt`. Merge the optimizer name and its corresponding custom optimizer settings into `legacy_config.session_config.graph_options.rewrite_options` for the `tensorflow` platform. Use this method for Serving 2.20 as well if it already uses a platform configuration file. [Serving 1.15 flags](https://github.com/tensorflow/serving/blob/1.15.0/tensorflow_serving/model_servers/main.cc)

   When creating `platform.pbtxt`, use the following structure. Replace the comment with the complete contents of the [sample session configuration](https://gitcode.com/openeuler/ANNC/blob/master/tensorflow_addons/session_config.pbtxt).

   ```text
   platform_configs {
     key: "tensorflow"
     value { source_adapter_config {
       [type.googleapis.com/tensorflow.serving.SavedModelBundleSourceAdapterConfig] {
         legacy_config {
           saved_model_tags: "serve"
           session_config {
             # Insert the contents of session_config.pbtxt here.
           }
         }
       }
     } }
   }
   ```

3. Set the compiler pipeline and enable execution counts in the service environment. An interval of 1 records every fused operator execution.

   ```bash
   export ANNC_PIPELINE_PATH=/path/to/ANNC/install/bin/annc-tf-pipeline
   export ANNC_FUSED_PROFILE=1 ANNC_FUSED_PROFILE_INTERVAL=1
   ```

   Restart the service with the updated launch command and wait for the original SavedModel to load.

### 4.2 Verify ANNC execution

Send the original request again and compare each response value with the baseline using the model's tolerance. Check the server INFO logs for `[ANNC-FUSED-PROFILE]`. With no other requests running, repeat the same request. An increase in `count` for the same `key` shows that the request executed that fused computation. [Troubleshoot missing execution counts](#52-predictions-match-but-the-fused-operator-count-is-missing)

Before benchmarking, remove both profiling variables from the service environment and restart. For a service launched from a shell, run `unset ANNC_FUSED_PROFILE ANNC_FUSED_PROFILE_INTERVAL` there first.

## 5. Troubleshooting

### 5.1 The TensorFlow 1.15 build cannot find headers

If the compiler cannot find `tensorflow/core/public/version.h` or `unsupported/Eigen/CXX11/ThreadPool`, extract the wheel used for installation into an empty directory. If the extraction contains `tensorflow-1.15.0.data/purelib/`, merge the headers from the extraction root.

```bash
cp -a tensorflow-1.15.0.data/purelib/. .
```

Locate the include root containing both missing paths and set `ANNC_TENSORFLOW_INCLUDE_DIR` to it. For example, if the headers are in `tensorflow_core/include`, run `export ANNC_TENSORFLOW_INCLUDE_DIR="$PWD/tensorflow_core/include"`. Return to the ANNC source root and rerun `./build.sh --enable-tf`.

### 5.2 Predictions match but the fused operator count is missing

Check that profiling and TensorFlow INFO logging are enabled in the inference process.

**Python with a compiled graph.** After loading `rewritten.pb` into `graph_def`, inspect the fused nodes and their rule names.

```python
for node in graph_def.node:
    if node.op == "ANNCFused":
        print(node.name, node.attr["fusion_pattern"].s.decode())
```

If no nodes are printed, check the compiler output tensor names and whether the enabled rules match the model. If there are fused nodes, trace the dependencies of the requested outputs. A fused node runs only if the prediction depends on it.

**TensorFlow Serving.** Look for `ANNCOptimizer initialized` and `ANNCOptimizer loaded fused op library` in the server log. If initialization is missing, check the launch flags and configuration in [step 4.1](#41-configure-the-service). For `ANNCOptimizer could not load fused op library`, inspect the path and error on the same line. Restart after correcting the cause and [repeat the request](#42-verify-annc-execution).

If both initialization messages appear, look for `annc-tf-pipeline graph rewrite failed`. The service uses the original graph after that warning. To see the compiler error, set `ANNC_VERBOSE=1` in the service launch environment, restart the service, and repeat the same request. Check the server log for the compiler output.

If rewriting succeeded but the count stays unchanged, check the model version and signature used by the request and whether the requested outputs depend on operators matching an enabled rule.
