# Claude 项目说明

本项目用于准备组会展示：

**Horton (2026, REStat R&R), "Large Language Models as Simulated Economic Agents: What Can We Learn from Homo Silicus?"**

你的任务是帮助完成该论文的组会汇报，并在可行范围内选择性尝试复现。复现不要求完整覆盖全文，可以选择一个实例、一个 scenario，或一个最小可运行 demo 来说明论文方法。

## 已有资料

请优先使用本地资料：

- `experiments/`：作者新版论文代码。
- `homo_silicus/`：作者旧版论文代码。
- `Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus.pdf`：论文 PDF。
- `Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/full.md`：论文 Markdown 版本，优先用于阅读和摘录。
- `references/T8_Carpenter_2026_Slide.md`：组会 Marp PPT 模板。
- `references/edsl_essential_tutorial_for_replication.md`：EDSL 复现教程。
- `.env`：可能包含密钥，只能用于本地运行环境，不能泄露到输出文件或汇报中。

## 核心任务

围绕论文完成一份适合组会展示的 Marp 汇报，内容应包括：

1. 研究问题：LLM 为什么可以被当作 simulated economic agents。
2. 论文方法：Homo Silicus 的实验框架、prompt、scenario 和结果评估方式。
3. 主要发现：LLM 在哪些经济实验中表现接近人类，在哪些地方存在偏差。
4. 经济学解释：这些结果对实验经济学、行为经济学和计算社会科学意味着什么。
5. 复现尝试：选择一个小规模实例或 scenario，展示复现流程、结果和限制。

## 推荐执行顺序

1. 先读 `full.md`，提炼论文结构、摘要、实验设计、主要表图和结论。
2. 再查看 `experiments/` 和 `homo_silicus/`，判断哪些实验最适合做小规模复现。
3. 优先选择运行成本低、讲解价值高、输出容易可视化的复现对象。
4. 如果需要 EDSL，参考 `references/edsl_essential_tutorial_for_replication.md`。
5. 将复现过程整理成组会能听懂的形式：实验问题、prompt/scenario、代码流程、输出、解释。
6. 按 `references/T8_Carpenter_2026_Slide.md` 的格式制作或修改 Marp slides。

## 复现要求

- 可以只复现一个实例或某个 scenario。
- 不需要做到论文全部表格或全部实验的 100% 复现。
- 要明确说明复现范围、样本量、模型版本、运行条件和随机性。
- 本地结果与论文结果不一致时，不要强行解释为“复现成功”；应说明可能原因。
- 无法运行完整实验时，可以展示最小 demo、伪代码式流程、已定位的代码入口和阻塞点。
- 不要编造数据、图表或实验输出。

## Marp 制作规则

使用 `references/T8_Carpenter_2026_Slide.md` 作为模板，并严格遵守：

1. 每一个 slide 的页眉展示当前页所属章节，例如：

```markdown
<!--
header: '2. 债券回报的初步证据'
-->
```

2. 尽量不要改动全局 `<style>` 和局部 `<style>` 的字体等设置。除非页面字太多放不下。
3. 能用句子就不用段落，能用短语就不用句子。
4. 每一页的字数容量参考当前模板。
5. 图片尽量居中。
6. 图片页不需要：

```html
<hr style="height: 4px; background-color: black; border: none;">
```

7. 图片尽量占一整页；对图片的解释可以放在后一页。
8. 不要把解释性长段落塞进图片页。

## 汇报写作风格

- 中文表达为主，关键术语可以保留英文。
- 每页只服务一个核心论点。
- 少用长段落，多用短句和关键词。
- 论文贡献、实验机制和复现 demo 要形成清楚主线。
- 对论文表格、图像或结论的引用要尽量给出表号、图号或章节位置。

## 安全与文件约束

- 不要输出 `.env` 中的任何内容。
- 不要覆盖原始论文 PDF、`full.md`、作者原始代码或模板，除非用户明确要求。
- 如需修改代码，优先新建复现副本或单独 notebook。
- 新生成的 slides、图表和结果文件要命名清楚，便于组会前检查。
- 保留失败日志和限制说明，因为复现失败本身也可以成为汇报中的方法论讨论。
