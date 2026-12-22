# Colab Notebooks

独立存放 Jupyter / Google Colab 实验、环境检测与研究笔记的轻量项目。

## 目录结构

```text
colab-notebooks/
├── .gitignore
├── README.md
└── notebooks/
    ├── env_check.ipynb         # Python / 依赖 / GPU (nvidia-smi & PyTorch CUDA) 检测模板
    ├── persistence_test.ipynb  # 运行时重启后资源保留测试（Drive / pip 包 / 断点续训）
    ├── drive_io_benchmark.ipynb # 大文件 I/O 基准：本地盘 vs Drive（模型加载 / checkpoint / HF 下载）
    ├── train_01_mini_gpt.ipynb  # 练习 01：从零训练字符级迷你 GPT 写唐诗（训练循环 / 混合精度 / 断点续训）
    └── train_02_lora_identity.ipynb # 练习 02：LoRA 微调 Qwen2.5 自我认知 + 说话风格（T4 可跑）
```

## 常用操作（Google Colab 扩展）

- **连接内核**：打开任意 `.ipynb` -> 点击右上角 **选择内核 (Select Kernel)** -> **Colab** -> 选择 CPU / GPU 运行时。
- **释放机器（停止计费）**：
  - 按 `Ctrl+Shift+P` 执行 **`Colab: Remove Server`**；或
  - 在 Notebook 中运行：
    ```python
    from google.colab import runtime
    runtime.unassign()
    ```
  - 也可在 https://colab.research.google.com/ 的 **代码执行程序 -> 管理会话** 中确认关闭。
