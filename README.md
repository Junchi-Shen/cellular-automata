# Python 元胞自动机 (Cellular Automata)

[![Python](https://img.shields.io/badge/Python-3.6+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

一个使用 Python 和 Pygame 实现的元胞自动机可视化项目，包含经典的**康威生命游戏（Conway's Game of Life）**实现，以及可学习的元胞自动机研究实验。

## 📖 项目简介 / Project Introduction

### 中文

元胞自动机（Cellular Automata）是 20 世纪 50 年代初由计算机之父冯·诺依曼（J.von Neumann）为了模拟生命系统所具有的自复制功能而提出来的。此后，史蒂芬·沃尔夫勒姆（Stephen Wolfram）对元胞自动机理论进行了深入的研究，例如，他对一维初等元胞机全部 256 种规则所产生的模型进行了深入研究，并将元胞自动机分为平稳型、周期型、混沌型和复杂型 4 种类型。

元胞自动机采用离散的空间布局和离散的时间间隔，将元胞分成有限种状态，元胞个体状态的演变仅与其当前状态以及其某个局部邻域的状态有关。

本项目实现了：
- **经典生命游戏**：使用固定规则的可视化模拟
- **可学习元胞自动机**：通过梯度下降优化规则的研究实验

### English

Cellular Automata (CA) was first proposed by John von Neumann in the early 1950s to simulate the self-replication functionality of life systems. Later, Stephen Wolfram conducted in-depth research on cellular automata theory, studying all 256 rules of elementary one-dimensional cellular automata and classifying them into four types: stable, periodic, chaotic, and complex.

Cellular automata use discrete spatial layouts and discrete time intervals, dividing cells into finite states. The evolution of individual cell states depends only on their current state and the state of their local neighborhood.

This project implements:
- **Classic Game of Life**: Visual simulation with fixed rules
- **Learnable Cellular Automata**: Research experiments optimizing rules through gradient descent

## 🎮 功能特性 / Features

### 经典生命游戏 (Classic Game of Life)

- ✅ 使用 Pygame 实现实时可视化
- ✅ 160×160 网格，800×800 像素窗口
- ✅ 增量渲染：只重绘状态变化的单元，提升性能
- ✅ 环形边界：上下、左右互联（边界连接）
- ✅ 交互控制：空格键暂停/恢复运行
- ✅ 随机初始化：可配置初始存活细胞数量

### 可学习元胞自动机 (Learnable CA)

- ✅ 基于梯度下降的规则优化
- ✅ 支持多层演化
- ✅ 自动梯度计算和反向传播
- ✅ 可视化训练过程和梯度图
- ✅ iRprop+ 优化算法实现

## 🚀 快速开始 / Quick Start

### 环境要求 / Requirements

- Python 3.6+
- pip

### 安装依赖 / Installation

```bash
# 基础依赖（运行经典生命游戏）
pip install pygame

# 完整依赖（包含可学习 CA 实验）
pip install -r requirements.txt
```

### 运行程序 / Run

```bash
# 运行经典生命游戏
python cellular_automata.py

# 或使用 Python 3
python3 cellular_automata.py
```

### 交互操作 / Controls

- **空格键 (Space)**: 暂停/恢复演化
- **关闭窗口**: 退出程序

## 📋 生命游戏规则 / Game of Life Rules

本项目实现的康威生命游戏遵循以下规则：

1. **存活规则**：
   - 周围存活细胞 < 2 → 死亡（生命稀少）
   - 周围存活细胞 = 2 或 3 → 保持存活
   - 周围存活细胞 > 3 → 死亡（过度拥挤）

2. **繁殖规则**：
   - 死亡细胞周围有 3 个存活细胞 → 变为存活（繁殖）

## 📁 项目结构 / Project Structure

```
python-Cellular-automata/
├── README.md                 # 项目说明文档
├── requirements.txt          # Python 依赖包列表
├── LICENSE                  # 开源许可证
├── .gitignore               # Git 忽略文件配置
│
├── cellular_automata.py     # 主程序：经典生命游戏实现
├── box.py                   # 核心类：Cell 和 Box 定义
│
├── try.ipynb                # 可学习元胞自动机实验（Jupyter Notebook）
├── discrete_spiral.csv      # 数据文件
│
└── 元胞自动机.gif           # 演示动画
```

### 文件说明 / File Description

- **`cellular_automata.py`**: 主程序入口，实现生命游戏的可视化
- **`box.py`**: 定义 `Cell`（细胞）和 `Box`（容器）类，实现核心逻辑
- **`try.ipynb`**: 高级实验文件，实现可学习的元胞自动机规则优化
- **`元胞自动机.gif`**: 项目演示动画

## 🔬 可学习元胞自动机实验 / Learnable CA Experiments

`try.ipynb` 文件包含了一个更高级的研究实验，实现了：

- **规则学习**：通过梯度下降优化元胞自动机规则
- **梯度计算**：自动计算误差对权重的梯度
- **多层演化**：支持深度演化过程
- **可视化**：绘制演化过程和梯度图

### 运行实验 / Run Experiments

```bash
# 需要安装 Jupyter Notebook
pip install jupyter numpy matplotlib scipy

# 启动 Jupyter Notebook
jupyter notebook try.ipynb
```

## 🎨 效果展示 / Demo

![元胞自动机演示](./元胞自动机.gif)

## 🛠️ 技术实现 / Technical Implementation

### 核心算法

1. **状态更新**：每个细胞检查周围 8 个邻居的状态
2. **增量渲染**：只更新状态发生变化的细胞，减少绘制开销
3. **边界处理**：使用模运算实现环形边界（上下、左右连接）

### 性能优化

- 增量渲染机制
- 使用类存储状态，避免重复计算
- 高效的邻居查找算法

## 📝 开发说明 / Development

### 配置参数

在 `cellular_automata.py` 中可以调整以下参数：

```python
win_width = 800      # 窗口宽度
win_height = 800     # 窗口高度
row_cell_num = 160   # 网格行数（也是列数）
life_num = 4800      # 初始存活细胞数量
```

### 代码特点

- 使用面向对象设计（`Cell` 和 `Box` 类）
- 代码简洁，易于理解和修改
- 支持扩展和自定义规则

## 🤝 贡献 / Contributing

欢迎提交 Issue 和 Pull Request！

## 📄 许可证 / License

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🙏 致谢 / Acknowledgments

- 感谢 John Conway 提出生命游戏规则
- 感谢 Stephen Wolfram 对元胞自动机理论的深入研究
- 感谢 Pygame 社区提供的优秀库

## 📚 参考资料 / References

- [Conway's Game of Life - Wikipedia](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life)
- [Cellular Automata - Wolfram MathWorld](https://mathworld.wolfram.com/CellularAutomaton.html)
- [Pygame Documentation](https://www.pygame.org/docs/)

---

⭐ 如果这个项目对你有帮助，请给个 Star！
