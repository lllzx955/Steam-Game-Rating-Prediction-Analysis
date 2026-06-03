readme = """# Steam Game Rating Prediction Analysis

## 项目简介
基于Steam平台89,000+款游戏数据，通过数据清洗、探索性分析和机器学习，对游戏好评率进行预测分析。

## 数据来源
- 数据集：[Steam Games Dataset 2025](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset)
- 原始数据：89,618条游戏记录，47个字段
- 清洗后：53,199条有效记录，38个特征

## 项目结构
Steam Game Rating Prediction Analysis/
├── data/
│   ├── raw/                  # 原始数据
│   └── processed/            # 清洗后数据
├── notebook/
│   ├── 02_data_cleaning.ipynb    # 数据清洗
│   ├── 03_eda.ipynb              # 探索性分析
│   └── 04_modeling.ipynb         # 建模预测
├── images/                   # 可视化图表
└── README.md
## 主要发现
- **游戏类型**：Casual和Indie类游戏好评率最高（78%），Gore和Violent最低（60%）
- **价格影响**：价格对好评率影响有限，各价格区间好评率集中在76-79%
- **关键特征**：发布月份、价格、成就数量对好评率预测贡献最大

## 模型结果
| 模型 | MAE | RMSE | R² |
|------|-----|------|-----|
| 线性回归 | 12.61 | 16.21 | 0.148 |
| 随机森林 | 12.15 | 15.85 | 0.185 |
| 梯度提升 | 12.16 | 15.71 | 0.199 |

梯度提升模型表现最佳，R²=0.199。好评率预测难度较高，
因为游戏质量本身难以被结构化特征完全量化。

## 技术栈
- 数据处理：Pandas、NumPy
- 可视化：Matplotlib、Seaborn
- 建模：Scikit-learn

## 环境依赖
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```
"""

with open('../README.md', 'w', encoding='utf-8') as f:
    f.write(readme)
print("README写入完成")