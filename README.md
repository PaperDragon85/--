# Horton Homo Silicus 论文汇报与复现

本项目用于准备组会汇报，主题为 Horton 的论文：

**Large Language Models as Simulated Economic Agents: What Can We Learn from Homo Silicus**

项目内容包括论文阅读材料、作者新版与旧版代码、Marp 汇报稿、复现尝试材料以及相关参考资料。

## 项目结构

```text
.
├── AGENTS.md
│   └── 项目任务说明与 Marp 制作要求
├── CLAUDE.md
│   └── 辅助说明文件
├── README.md
│   └── 当前项目说明
├── .env
│   └── 本地环境变量配置
│
├── Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus.pdf
│   └── 原始论文 PDF
├── Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/
│   ├── full.md
│   │   └── 论文 Markdown 版本，便于阅读、摘录和整理
│   ├── images/
│   │   └── 从论文中提取的图片
│   ├── *_origin.pdf
│   │   └── 论文解析得到的原始 PDF 副本
│   ├── *_content_list.json
│   ├── *_content_list_v2.json
│   ├── *_model.json
│   └── layout.json
│       └── PDF 解析与版面识别中间文件
│
├── experiments/
│   ├── README.md
│   │   └── 作者新版论文代码说明
│   ├── reports/
│   │   └── 新版代码运行或分析输出
│   ├── 1_Kahneman et al.ipynb
│   ├── 1_Kahneman et al 中文版完整复现.ipynb
│   ├── 1_Kahneman et al 英文版完整复现.ipynb
│   ├── 1.1_the alternative versions of Kahneman et al.ipynb
│   ├── 2_Charness and Rabin.ipynb
│   ├── 2.2_two-stage games Charness and Rabin.ipynb
│   ├── 3_Samuelson and Zeckhauser.ipynb
│   ├── 4_Oprea.ipynb
│   └── 5_Horton.ipynb
│       └── 作者新版实验代码与本地复现 notebook
│
├── experiments - 副本/
│   └── experiments 目录的备份版本
│
├── homo_silicus/
│   ├── README.md
│   ├── analysis/
│   ├── data/
│   ├── experiments/
│   └── writeup/
│       └── 作者旧版 Homo Silicus 代码、数据、分析与写作材料
│
├── references/
│   ├── T8_Carpenter_2026_Slide.md
│   │   └── PPT 模板
│   ├── edsl_essential_tutorial_for_replication.md
│   │   └── EDSL 复现教程摘录
│   ├── totorial.ipynb
│   │   └── EDSL 或相关工具教程 notebook
│   ├── homo_silicus_translate.pdf
│   │   └── 旧版论文或材料翻译参考
│   └── Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus.pdf
│       └── 论文 PDF 参考副本
│
├── Horton_Homo_Silicus_Marp.md
├── Horton_Homo_Silicus_Marp.html
├── Horton_Homo_Silicus_Marp.pdf
│   └── 论文汇报 Marp 源文件及导出结果
│
├── replication.md
├── replication.html
├── replication.pdf
│   └── 复现尝试说明、网页版与 PDF 版
│
├── test.ipynb
│   └── 临时测试 notebook
├── ChatGPT Image.png
│   └── 汇报或说明中使用的图片素材
└── prosperity.png
    └── 汇报或说明中使用的图片素材
```

## 主要工作流

1. 阅读 `full.md` 和原始论文 PDF，整理研究问题、实验设计、主要结果与局限。
2. 参考 `experiments/` 与 `homo_silicus/` 中的作者代码，选择一个实验或 scenario 进行复现尝试。
3. 将复现过程和结果整理到 `replication.md`。
4. 基于 `references/T8_Carpenter_2026_Slide.md` 的 Marp 模板，完成 `Horton_Homo_Silicus_Marp.md`。
5. 导出 `html` 与 `pdf` 版本，用于组会展示。

## 相关链接

- EDSL 教程：https://docs.expectedparrot.com/en/latest
- 模型 API 说明：https://docs.expectedparrot.com/en/latest/language_models.html
