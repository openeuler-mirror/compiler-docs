# ANNC User Guide

Accelerated Neural Network Compiler (ANNC) compiles groups of operators that match its fusion rules into native functions for Kunpeng CPUs. Your application continues to load the model, supply its inputs, and read predictions through the original inference framework.

## Choose a guide

This guide explains how to install ANNC and use it with TensorFlow or ONNX Runtime to accelerate model inference on Kunpeng CPUs. [Choose an installation method](./installation.md) for your task, then follow the TensorFlow or ONNX Runtime instructions below.

For an existing deployment that uses an earlier ANNC version with TensorFlow 2.15 and XLA patches, see the [Legacy ANNC User Manual](./legacy_user_manual.md).

## Supported environments for the source build

| Component | Supported configuration |
| --- | --- |
| CPU | Kunpeng 920X (AArch64) |
| Operating system | openEuler 22.03 LTS SP4 or 24.03 LTS SP4 |
| Inference framework | TensorFlow 1.15, TensorFlow 2.20, or ONNX Runtime 1.26.0 |

## Choose an integration

Follow [Installing ANNC](./installation.md) to prepare the system dependencies and LLVM/MLIR. For a first TensorFlow run, [build the plugins for your TensorFlow version](./quickstart_tensorflow.md#1-build-the-tensorflow-plugins), then [run the Wide & Deep model](./quickstart_tensorflow.md#2-run-the-recommendation-model) to compare predictions and samples per second. For ONNX Runtime, [build the plugin](./quickstart_onnx_runtime.md#1-build-the-annc-plugin), [verify it with the matrix multiplication example](./quickstart_onnx_runtime.md#14-verify-the-plugin), then [run the CGC scoring model](./quickstart_onnx_runtime.md#2-run-the-two-task-scoring-model) to compare scores and latency.

| Your application | Where to start | How to verify execution |
| --- | --- | --- |
| A Python program reads a TensorFlow GraphDef (`.pb`). | [Compile a TensorFlow graph](./quickstart_tensorflow.md#3-compile-a-tensorflow-graph). | Compare predictions and check the execution count for a fused operator. |
| TensorFlow Serving hosts a SavedModel. | [Enable ANNC in TensorFlow Serving](./quickstart_tensorflow.md#4-enable-annc-in-tensorflow-serving). | Repeat the same request, compare the responses, and check that the fused operator count increases. |
| ONNX Runtime loads an `.onnx` model. | [Enable ANNC in a Python application](./quickstart_onnx_runtime.md#3-enable-annc-in-an-existing-python-application). | Compare outputs for the same inputs and look for a node executed by `AnncExecutionProvider` in the profile. |
