# ANNC 用户指南

ANNC（Accelerated Neural Network Compiler）将模型中符合融合规则的一组算子编译为鲲鹏 CPU 上的计算函数。应用仍用原框架加载模型、传入数据和读取结果。

## 选择适用的指南

本指南介绍如何安装 ANNC，以及如何在 TensorFlow 或 ONNX Runtime 中使用 ANNC 加速鲲鹏 CPU 上的模型推理。先按用途[选择安装方式](./installation.md)，再按下文选择 TensorFlow 或 ONNX Runtime 接入步骤。

如果现有部署使用旧版 ANNC、TensorFlow 2.15 和 XLA 补丁，请参阅[旧版 ANNC 使用手册](./legacy_user_manual.md)。

## 源码指南的适用环境

| 项目 | 支持范围 |
| --- | --- |
| 处理器 | 鲲鹏 920X（AArch64） |
| 操作系统 | openEuler 22.03 LTS SP4、openEuler 24.03 LTS SP4 |
| 推理框架 | TensorFlow 1.15、TensorFlow 2.20、ONNX Runtime 1.26.0 |

## 选择接入方式

先按[安装 ANNC](./installation.md)准备系统依赖和 LLVM/MLIR。首次使用 TensorFlow 时，先[构建与 TensorFlow 版本匹配的插件](./quickstart_tensorflow.md#1-构建-tensorflow-插件)，再[运行 Wide & Deep 推荐模型](./quickstart_tensorflow.md#2-运行推荐模型)，比较预测分数和每秒处理的样本数。

首次使用 ONNX Runtime 插件时，从[构建 ANNC 插件](./quickstart_onnx_runtime.md#1-构建-annc-插件)开始。已构建插件时，可直接[运行仓库自带的矩阵乘模型](./quickstart_onnx_runtime.md#14-验证插件安装)确认安装成功，再按需[运行 CGC 双任务评分模型](./quickstart_onnx_runtime.md#2-运行双任务评分模型)，比较评分和推理延迟。

| 我已有的模型或应用 | 从哪里开始 | 如何知道 ANNC 已经生效 |
| --- | --- | --- |
| Python 程序加载 TensorFlow GraphDef（`.pb`） | [用 ANNC 编译 TensorFlow 计算图](./quickstart_tensorflow.md#3-用-annc-编译-tensorflow-计算图) | 对比原图和编译后的图的预测结果，在执行记录中确认 ANNC 融合节点参与了预测。 |
| TensorFlow Serving 部署 SavedModel | [在 TensorFlow Serving 中启用 ANNC](./quickstart_tensorflow.md#4-在-tensorflow-serving-中启用-annc) | 发出相同请求，对比预测结果，查看服务进程的融合算子执行计数。 |
| ONNX Runtime 加载 `.onnx` | [在已有 ONNX Runtime 程序中启用 ANNC](./quickstart_onnx_runtime.md#3-在已有-python-推理程序中启用-annc) | 对比同一组输入的预测结果，并在执行记录中查看是否有节点由 `AnncExecutionProvider` 执行。 |
