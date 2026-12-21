# 基于深度学习的人脸识别与表情分类

基于 20 位明星人脸图像的人脸身份识别与表情分类实验。在原有 CNN 基线的基础上，逐步研究小样本过拟合缓解、身份识别与表情分类联合建模，以及从训练到可视化演示的完整流程。

详细的调研结论与扩展方案见：
[docs/人脸识别与表情分类_开源项目调研与扩展方案.md](docs/人脸识别与表情分类_开源项目调研与扩展方案.md)

## 目录结构

```text
.
├── README.md            # 项目说明
├── LICENSE              # 许可证（MIT）
├── requirements.txt     # Python 依赖
├── .gitignore           # Git 忽略规则
├── docs/                # 调研方案、实验记录
├── src/                 # 模型、训练、评估代码
├── configs/             # 实验配置
├── scripts/             # 数据处理、训练入口脚本
├── notebooks/           # 探索性分析
├── data/                # 数据集（本地存放，不提交）
├── models/              # 模型权重（本地存放，不提交）
└── results/             # 指标、图表等结果
```

## 数据说明

- 数据为从网络收集的 20 位明星人脸图像，仅用于学习研究，**不随仓库分发**。
- 本地目录约定：

```text
data/
└── raw/
    └── <人物名>/
        └── *.jpg
```

- `data/` 与 `models/` 已加入 `.gitignore`，不会被提交到仓库。
- 数据清洗、划分与增强流程将在 `scripts/` 中实现；划分时先按原始图片切分训练/验证/测试集，再仅对训练集做增强，避免数据泄漏。

## 环境与依赖

```bash
pip install -r requirements.txt
```

## 进度

- [x] 项目初始化（目录结构、说明文档）
- [ ] 数据整理与划分脚本
- [ ] 基线 CNN 训练与评估
- [ ] 数据增强对比实验
- [ ] ResNet18 迁移学习对照实验
- [ ] 多任务（共享 Backbone + 双分类头）实验
- [ ] 可视化演示 Demo

## 实验记录

见 [docs/experiments.md](docs/experiments.md)。所有指标均以真实运行结果为准。

## 参考的开源项目

SwinFace、DeepFace、DFace、OpenEmotion、FacialNet、Emotion-Detection 等，详见方案文档第 2 节。

## License

[MIT](LICENSE)
