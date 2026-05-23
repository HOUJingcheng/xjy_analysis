# 徐静雨 NBA 预测分析

分析 B站 UP主「雨说体育徐静雨」的 NBA 预测视频，评估其预测准确率。

## 项目结构

```
xjy_analysis/
├── src/                    # 源码
│   ├── fetch_videos.py     # 获取视频列表
│   ├── fetch_subtitles.py  # 获取 AI 字幕
│   ├── classify.py         # LLM 分类（NBA/非NBA，预测/非预测）
│   ├── extract_predictions.py  # 从字幕提取结构化预测
│   ├── verify.py           # 对照 NBA 数据验证预测
│   ├── analyze.py          # 统计分析
│   ├── report.py           # 生成报告
│   ├── config.py           # 配置
│   └── utils.py            # 工具函数
├── data/
│   ├── raw/                # 原始数据
│   └── processed/          # 处理后的数据
├── output/                 # 输出报告
├── notebooks/              # Jupyter notebooks
├── tests/                  # 测试
├── requirements.txt        # Python 依赖
├── Makefile                # 常用命令
└── README.md
```

## 使用方法

```bash
make install    # 安装依赖
make all        # 运行完整流程
```

## 数据来源

- B站 API（视频列表、AI 字幕）
- nba_api（NBA 官方数据验证）
READ