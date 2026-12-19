# Colab Notebooks

独立存放 Jupyter / Google Colab 实验、环境检测与研究笔记的轻量项目。

## 目录结构

```text
colab-notebooks/
├── .gitignore
├── README.md
└── notebooks/
    └── env_check.ipynb   # Python / 依赖 / GPU (nvidia-smi & PyTorch CUDA) 检测模板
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
