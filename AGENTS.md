# 项目协作说明

本项目用于准备组会展示：

**Horton (2026, REStat R&R), "Large Language Models as Simulated Economic Agents: What Can We Learn from Homo Silicus?"**

核心任务是完成该论文的组会汇报，并在可行范围内选择性尝试复现。复现不要求覆盖全文所有结果，可以选择一个实例、一个 scenario，或一个较小但能说明论文方法的实验流程。

## 项目资料

优先使用本目录中的已有资料：

- `experiments/`：作者新版论文代码。
- `homo_silicus/`：作者旧版论文代码。
- `Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus.pdf`：论文 PDF。
- `Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/full.md`：论文 Markdown 版本，优先用于阅读、引用和整理。
- `references/T8_Carpenter_2026_Slide.md`：组会 Marp PPT 模板。
- `references/edsl_essential_tutorial_for_replication.md`：EDSL 复现相关教程。
- `.env`：可能包含 API key 或环境变量，不要展示、提交或写入汇报正文。

## 工作目标

汇报应围绕以下问题组织：

1. 论文研究问题是什么：为什么要用 LLM 模拟经济主体。
2. Homo Silicus 的实验设定是什么：主体、提示词、场景、输出、验证方式。
3. 论文主要结果是什么：哪些经济行为或实验规律被复现，哪些地方失败或偏离。
4. 方法论贡献和局限是什么：LLM 作为模拟经济主体的可用性、边界和风险。
5. 选择性复现一个最小实例或 scenario：展示代码流程、输入输出、结果解释和失败点。

## 推荐工作流程

1. 先阅读 `full.md`，整理论文结构、核心实验、关键表图和结论。
2. 对照 `experiments/` 与 `homo_silicus/`，确认新版代码和旧版代码的差异。
3. 选择一个复现目标，优先选择成本低、逻辑清楚、适合组会展示的实验。
4. 如需调用 LLM 或 EDSL，先检查 `.env` 和 `references/edsl_essential_tutorial_for_replication.md`，但不要泄露密钥。
5. 将复现结果整理为简洁图表或代码流程图，放入 Marp 汇报。
6. 最后检查 PPT 的章节、页眉、文字密度、图片尺寸和可读性。

## 复现原则

- 复现目标以“能讲清楚论文方法”为第一优先级，不追求完整复现所有表格。
- 可以选择单个经济实验、单个 prompt/scenario、单个模型或少量样本。
- 复现结果应明确区分：
  - 原论文报告的结果。
  - 本地复现得到的结果。
  - 因模型、API、随机性、样本量或代码版本导致的偏差。
- 如果完整运行成本过高，可以做小样本 demo，并在汇报中说明限制。
- 不要伪造实验结果；无法运行时应如实说明，并展示代码路径、预期流程和阻塞原因。

## Marp 汇报要求

使用 `references/T8_Carpenter_2026_Slide.md` 作为模板。制作或修改 Marp 文件时遵守以下规则：

1. 每一页 slide 的页眉必须展示当前页所属章节，例如：

```markdown
<!--
header: '2. 债券回报的初步证据'
-->
```

2. 尽量不要改动全局 `<style>` 和局部 `<style>` 的字体等设置，除非页面文字确实放不下。
3. 能用句子就不用段落，能用短语就不用句子。
4. 每页文字容量参考 `references/T8_Carpenter_2026_Slide.md`，避免大段堆砌。
5. 图片尽量居中。
6. 图片页不需要加入：

```html
<hr style="height: 4px; background-color: black; border: none;">
```

7. 图片尽量占一整页；对图片的解释可以放在后一页。
8. 章节页、目录页和解释页应保持模板的视觉风格，不要随意更换主题。

## 写作风格

- 中文为主，必要的论文术语保留英文。
- 组会汇报要讲清楚直觉、实验设计和经济学含义，而不是只堆代码或表格。
- 每页只讲一个核心点。
- 引用论文结果时尽量标注来源页码、表号或图号。
- 复现部分要突出“为什么选这个实验”“怎么跑”“看到什么”“说明什么”。

## 文件编辑注意事项

- 不要删除或覆盖原始论文、作者代码和模板文件。
- 新增汇报文件时，建议使用清晰文件名，例如 `Horton_2026_Homo_Silicus_Slides.md`。
- 生成的中间数据、图表和 notebook 应放在清晰的子目录中，避免污染作者原始代码目录。
- 修改已有代码前先确认是否为作者原始文件；如需调整，优先复制到新的复现目录中再改。
- 不要把 `.env` 内容写入任何 Markdown、notebook 输出或日志。
