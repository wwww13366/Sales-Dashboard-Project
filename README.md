# Sales Dashboard (销售数据交互式看板)

> An interactive sales data dashboard built with Python, Streamlit, and Plotly. 
> Supports multi-dimensional filtering and real-time visualization.

## 📌 项目简介 (Project Overview)
基于 Python + Streamlit + Plotly 构建的销售数据交互式分析看板。该项目支持用户通过侧边栏进行多维度（城市、客户类型、性别）数据筛选，并实时联动更新核心 KPI 与可视化图表。

## 🛠️ 技术栈 (Tech Stack)
* **Language**: Python
* **Data Processing**: Pandas
* **Visualization**: Plotly
* **Web Framework**: Streamlit

## ⚙️ 我的核心工作与改造点 (My Contributions)
1. **Data Integration**: 将原有示例数据替换为 Kaggle 公开的超市销售数据集（约 1000 条记录）。
2. **Data Cleaning**: 使用 Pandas 解析了包含 `AM/PM` 的时间戳格式并提取小时特征；通过 `rename` 方法统一了数据字段名。
3. **Feature Expansion**: 独立编写代码新增了“按性别划分的销售额占比”饼图，实现图表与筛选器实时联动。
4. **Troubleshooting**: 解决了 Windows 下 Python 3.14 导致的底层 C++ 编译报错和依赖缺失问题，最终在 Python 3.12 环境下成功部署。

## 🚀 如何运行 (Quick Start)
1. Clone the repository: `git clone 你的仓库地址`
2. Install dependencies: `pip install -r requirements.txt`
3. Run the app: `streamlit run app.py`
本项目基于 Sven-Bo/streamlit-sales-dashboard 修改，遵循 MIT 许可证。
