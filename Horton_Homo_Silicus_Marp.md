---
marp: true
theme: gaia
backgroundColor: white
color: black
math: latex
style: |
  section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
  }

  h1 {
    font-size: 65px;
  }
  h2 {
    font-size: 40px;
  }

  header {
    font-size: 20px;
    color: black;
    font-weight:;
    left: 50px;
    top: 20px;
  }
---
<!--
_class: lead
-->

<style scoped>
section {
    font-size: 36px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
h1 {
    font-size: 54px;
}
.meta {
    font-size: 24px;
    line-height: 1.35;
}
</style>

# 作为模拟经济主体的大语言模型

## 我们能从 Homo silicus 中学到什么？


<div class="meta">

John J. Horton, Apostolos Filippas, Benjamin S. Manning

NBER Working Paper No. 31122, Revised February 2026

R&R at *Review of Economics and Statistics*

</div>

汇报人：付鹏宇

---
<!--
header: '目录'
-->

<style scoped>
section {
    font-size: 20px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 目录
<hr style="height: 4px; background-color: black; border: none;">

1. 摘要
2. Homo silicus 与模拟实验目的
3. 模拟实验
   3.1 利润追求中的公平约束
   3.2 社会偏好实验
   3.3 现状偏误
   3.4 前景理论与复杂性
   3.5 最低工资与劳动替代
4. 为什么以及何时能从 Homo silicus 中学习
   4.1 为什么 LLM 能模拟人类行为
   4.2 Homo silicus as theory：作为“可执行理论”
   4.3 用 Homo silicus 探索未知领域
5. 概念问题与方法边界
   5.1 三类基础批评
   5.2 三类实践风险
6. 总结

---
<!--
header: '摘要'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 摘要
<hr style="height: 4px; background-color: black; border: none;">

本文认为，新近发展的大语言模型由于其训练方式和设计目标，可以被理解为人类的隐式计算模型，即 **Homo silicus**。

类似经济学家使用 **Homo economicus**，研究者可以赋予 LLM 禀赋、信息、偏好等设定，并通过模拟观察其在具体经济情境中的行为。

本文基于 Charness and Rabin (2002)、Kahneman et al. (1986)、Samuelson and Zeckhauser (1988)、Oprea (2024b) 和 Horton (2025) 的实验开展 AI simulations。

结果显示，AI agents 大体能够复现原始实验的定性模式；当结果出现偏离时，这些偏离也常常能够生成新的研究问题。本文进一步讨论该方法的潜在应用、概念问题，以及它为何能够帮助理解真实人类行为。

---
<!--
header: '1. Introduction'
-->

<center>

![w:1000](<ChatGPT Image.png>)

</center>

---

<!--
header: '1. Introduction'
-->

<style scoped>
section {
    font-size: 25px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## Homo silicus 与模拟实验目的
<hr style="height: 4px; background-color: black; border: none;">

**Homo economicus**：给定资源、偏好、信息与约束，推导其行为。

**Homo sapiens**：观察真实人类在经济情境中的实际选择。

**Homo silicus**：将 LLM 视为人的隐式计算模型；给定情境与设定后，通过计算模拟探索行为。

**为什么可能有用？**

* LLM 被训练和设计为对自然语言提示作出近似人类的反应。
* 训练数据包含大量社会信息：经济生活文本、决策启发式、社会偏好。
* 训练数据也包含社会科学文献：事实、理论、经验结果与制度知识。

**相对其他方法的优势**

* 相比 Homo economicus：不依赖固定数学结构，可处理自然语言中的复杂情境。
* 相比传统 agent-based model：行为不完全由研究者硬编码，底层模型提供更丰富的社会知识。
* 相比直接人类实验：速度快、成本低、便于批量改写情境与复现。

**本文目的**：用 AI simulations 辅助理解真实人类，而不是替代真实人类证据。

---
<!--
header: '2. Experiments'
-->

<style scoped>
section {
    font-size: 23px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
table {
    font-size: 20px;
}
</style>

## 五个模拟实验概览
<hr style="height: 4px; background-color: black; border: none;">

| 编号 | 实验名称 | 实验来源文献 | 实验简述 |
|---|---|---|---|
| 2.1.1 | 利润追求中的公平约束：主实验 | Kahneman et al. (1986) | 复现雪铲涨价公平性判断；操纵涨价幅度与政治立场，检验 AI agents 是否呈现价格越高越“不公平”、右倾设定更宽容的模式。 |
| 2.1.2 | 利润追求中的公平约束：稳健性 | Kahneman et al. (1986) | 翻译、替换情境、构造 adversarial prompts；用回归检验政治立场与价格涨幅效应是否仍然稳定。 |
| 2.2.1 | 社会偏好与单阶段 dictator games | Charness and Rabin (2002) | 赋予公平、效率、自利等 persona；观察 LLM 是否能按设定选择分配方案，并与人类选择比例比较。 |
| 2.2.2 | 校准 agent mixture 与两阶段博弈 | Charness and Rabin (2002) | 用单阶段博弈拟合 persona 权重，再外推到两阶段博弈，检验理论化 agents 是否提高样本外预测。 |
| 2.3.1 | 决策中的现状偏误 | Samuelson and Zeckhauser (1988) | 在汽车安全与公路安全预算间选择；轮流设定 status quo，估计 AI agents 是否偏向当前方案。 |
| 2.4.1 | 前景理论的复杂性解释 | Oprea (2024b) | 扩展 certainty equivalent 任务；比较 lottery 与 mirror 条件，检验 fourfold pattern 是否源于复杂性。 |
| 2.5.1 | 最低工资下的劳动替代 | Horton (2025) | 构造雇主二选一招聘场景；引入最低工资后观察是否转向雇佣经验更高、工资更高的申请者。 |

---
<!--
header: '2.1 利润追求中的公平约束'
-->

<style scoped>
section {
    font-size: 25px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
table {
    font-size: 21px;
}
</style>

## 2.1.1 主实验：价格上涨、公平判断与政治立场
<hr style="height: 4px; background-color: black; border: none;">

**原始实验**：一家五金店一直以 $15 出售雪铲。一场大暴雪过后的早晨，店家把价格提高到 $20。请将此举评定为：(1) 非常不公平、(2) 不公平、(3) 可以接受、(4) 完全公平。

**Kahneman et al. (1986)**：约 82% 受访者认为 “Unfair” 或 “Very Unfair”。

**Scenarios 概览**

<center>

| 变量 | 选项 | 数量 |
|---|---|---:|
| 新价格 | 16、20、40、100 美元 | 4 |
| 政治立场（persona） | socialist、leftist、liberal、moderate、conservative、libertarian | 6 |
| 模型设定 | Gpt-4；temperature = 1 | 1 |

1 个 scenario 运行 100 次，总计 $4 \times 6 \times 100 = 2400$ 次模拟。

</center>

---
<!--
header: '2.1 利润追求中的公平约束'
-->

<style scoped>
section {
    font-size: 22px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.note {
    font-size: 18px;
    line-height: 1.35;
    margin-top: 10px;
}
</style>

<center>

![w:800](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/0b98e80d0339fdc753d2cdcbc1e682b710bebc0026c9a27b6c8b17490bb37530.jpg>)

</center>

<div class="note">注：本图报告了作者再现并扩展 Kahneman et al. (1986) 价格哄抬实验的结果。每一列对应不同的涨价情境，每一行对应 AI 智能体的政治倾向。横轴为可能回应，纵轴为选择各选项的 AI 智能体比例。误差棒表示 95% 多项分布 Wilson 置信区间。AI 智能体使用 GPT-4，温度设为 1；对每一组 AI 智能体人设与情境组合，各采集 100 次回应。</div>

---
<!--
header: '2.1 利润追求中的公平约束'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
table {
    font-size: 19px;
}
</style>

## 2.1.1 主实验结论
<hr style="height: 4px; background-color: black; border: none;">

**政治异质性：** AI agents 的公平判断随政治立场系统变化，左倾 persona 更倾向于认为涨价不公平，右倾 persona 更宽容。

**剂量反应：** 涨价幅度越大，价格上调越容易被判断为不公平。

**回答一致性：** 在不少“政治立场 × 涨价幅度”组合下，100 次模拟给出高度集中的回答。

**核心含义：** 模型不仅复现了原始结果，也在扩展情境中生成了方向合理的比较静态。

---
<!--
header: '2.1 利润追求中的公平约束'
-->

<style scoped>
section {
    font-size: 24px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
table {
    font-size: 20px;
}
</style>

## 2.1.2 稳健性实验：泛化与记忆化检验
<hr style="height: 4px; background-color: black; border: none;">

**核心担忧**：AI agents 可能记住了雪铲实验，或机械关联政治标签与市场态度。作者因此在原始实验之外加入多类 prompt 扰动。

**Scenarios 概览**

<center>

| 变量 | 选项 | 数量 |
|---|---|---:|
| 价格涨幅 | 16、20、40、100 美元 | 4 |
| 政治立场（persona） | socialist、leftist、liberal、moderate、conservative、libertarian | 6 |
| 翻译扰动 | 10 种语言版本 | 10 |
| 替代情境 | Gpt-4 生成的替代版本，如面包、小说、防晒霜等 | 10 |
| 对抗情境 | Gpt-4 生成的 adversarial versions | 10 |

每类稳健性实验运行 $4 \times 6 \times 10 \times 10 = 2400$ 次模拟。

</center>

---
<!--
header: '2.1 利润追求中的公平约束'
-->

<style scoped>
section {
    font-size: 22px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.note {
    font-size: 18px;
    line-height: 1.35;
    margin-top: 10px;
}
</style>

<center>

![w:970](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/286014c0589dc175e9f181e848189b416380624275c7e8124ad3de717ea36962.jpg>)

</center>

<div class="note">注：本图报告政治立场指标变量对 AI 智能体公平性评分的回归系数，Moderate 为基准组，并控制价格上涨幅度。因变量为公平性评分，取值从 1（Very Unfair）到 4（Completely Fair）。横轴表示相对 Moderate 的估计差异，纵轴表示实验扰动类型；红色数值为 Moderate 组的参考均值。</div>

---
<!--
header: '2.1 利润追求中的公平约束'
-->

<style scoped>
section {
    font-size: 20px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.split {
    display: grid;
    grid-template-columns: 58% 42%;
    gap: 22px;
    align-items: center;
}
.note {
    font-size: 19px;
    line-height: 1.45;
}
</style>

<div class="split">

![h:560](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/3da176137cf43badbf8c897b0691b6dd08b0f8f66da6f192d0593a9206313fe2.jpg>)

<div class="note">注：本表报告雪铲价格上涨幅度与 AI 智能体政治立场对公平性评分的影响。Moderate 为参考组；因变量为 1 到 4 的公平性评分。列 (1)-(3) 为 baseline，列 (4) 为 translated prompts，列 (5) 为 prompt variations，列 (6) 为 adversarial prompts。价格上涨系数表示相对 15 美元基准，每上涨 1 美元导致评分变化。</div>

</div>

---
<!--
header: '2.1 利润追求中的公平约束'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
table {
    font-size: 20px;
}
</style>

## 2.1.2 稳健性实验结论
<hr style="height: 4px; background-color: black; border: none;">

**梯度稳健：** 从 socialist 到 libertarian，公平评分总体呈系统性上升。

**对抗失败：** 即使改写语言、商品、场景，甚至使用 adversarial prompts，也未能反转左右立场差异。

**价格稳定：** 四类扰动下，价格越高，公平评分仍越低。

**核心含义：** 结果更像模型在相似经济情境中迁移社会偏好，而不只是机械记忆原始雪铲实验。

---
<!--
header: '2.2 社会偏好实验'
-->

<style scoped>
section {
    font-size: 24px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
table {
    font-size: 20px;
}
</style>

## 2.2.1 单阶段 dictator games：实验设计
<hr style="height: 4px; background-color: black; border: none;">

**原始实验**：Charness and Rabin (2002) ：实验者作为 Person B 在两个分配方案中选择 Left 或 Right。实验者会获得分配方案中第二个数字的金额。

**Scenarios 概览**

<center>

| 变量 | 选项 | 数量 |
|---|---|---:|
| 单阶段博弈 | Charness and Rabin (2002) 的 dictator games | 6 |
| Persona | persona-less、inequity-averse、efficient、self-interested | 4 |
| 模型 | Gpt-4o、Claude-Sonnet-3.5、Llama-3-70B、Deepseek | 4 |
| 模型设定 | temperature = 1 | 1 |

每个 game × persona × model 运行 100 次，总计 $6 \times 4 \times 4 \times 100 = 9600$ 次模拟。

![w:620](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/6e87c5dfe56457cfb8f66ab3a74cc99e4fe6986e17edde7e1845e35c4c0683a4.jpg>)

</center>

---
<!--
header: '2.2 社会偏好实验'
-->

<style scoped>
section {
    font-size: 21px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.split {
    display: grid;
    grid-template-columns: 62% 38%;
    gap: 20px;
    align-items: center;
}
.note {
    font-size: 18px;
    line-height: 1.42;
}
</style>

<div class="split">

![h:610](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/db508c94be2861fe3fa18d861bf60735769473dc811738df160f08c7c88905cd.jpg>)

<div class="note">注：本图报告作者用 AI 智能体复现 Charness and Rabin (2002) 单阶段 dictator games 的结果。每一列对应一种 persona，每一行对应一个博弈。横轴为选择 “Left” 的比例。白色柱为 AI 智能体选择，金色柱为人类受试者选择比例或给定 persona 下完全遵循偏好的预期选择比例。每个 AI 智能体在每个博弈中重复 100 次，误差棒为 95% Wilson 置信区间。</div>

</div>

---
<!--
header: '2.2 社会偏好实验'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
table {
    font-size: 20px;
}
</style>

## 2.2.1 单阶段实验结论
<hr style="height: 4px; background-color: black; border: none;">

**persona 有效：** 公平、效率、自利三类设定会系统性改变 AI agents 的分配选择。

**遵循充分：** 带 persona 的 agents 大体按设定偏好行动，仅在少数情形下偏离。

**基线异质：** 无 persona 模型之间差异明显，有的更偏效率，有的更接近自利。

**核心含义：** 理论化 persona 可以作为可解释参数，用来构造后续可校准的模拟样本。

---
<!--
header: '2.2 社会偏好实验'
-->

<style scoped>
section {
    font-size: 23px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
table {
    font-size: 21px;
}
</style>

## 2.2.2 校准样本：从单阶段到两阶段博弈
<hr style="height: 4px; background-color: black; border: none;">

**校准思想**：选择 efficient、inequity-averse、self-interested 三类 agents 的混合权重，使其最接近 Charness and Rabin (2002) 的人类选择比例。

**表示方式**：对每一类 persona，记
$$
\nu=(p_{\text{Barc2}},\ldots,p_{\text{Berk29}})
$$
其中 $p_g$ 表示该 persona 在博弈 $g$ 中选择 Left 的比例；人类样本对应向量记为 $\nu_{CR}$。

**校准方程**：对每个 LLM，求解权重
$$
\min_{w_E,w_I,w_S}\left\|w_E\nu_E+w_I\nu_I+w_S\nu_S-\nu_{CR}\right\|^2
$$
满足
$$
w_E+w_I+w_S=1,\qquad w_E,w_I,w_S\ge 0.
$$

**最优权重**：Llama-3-70B ：$(0.49,0,0.51)$，Claude-Sonnet-3.5：$(0.44,0,0.56)$、Deepseek ： $(0.44,0,0.56)$，Gpt-4o ： $(0.37,0.10,0.53)$。

---
<!--
header: '2.2 社会偏好实验'
-->

<style scoped>
section {
    font-size: 22px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.note {
    font-size: 18px;
    line-height: 1.35;
    margin-top: 12px;
}
</style>

## 2.2.2 两阶段博弈：为什么能做样本外检验
<hr style="height: 4px; background-color: black; border: none;">

<div class="columns">
<div>

**基本结构**
- 第一阶段，Person A 在“直接确定分配”和“把选择权交给 Person B”之间二选一。
- 第二阶段，Person B 在两种已知分配间选择 Left 或 Right。
- Person B 作答时**不知道** Person A 在第一阶段的决定，最终收益在两人决策后统一实现。



</div>
<div>
<center>

![w:720](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/79287c5f6e40a659f0e7eae4182c7a4bec2a936325c6fc8e919840f958065ac6.jpg>)

![w:580](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/899106a3847e615844d6b5e59e8bf41372dcb6ddd68f2cf9b04eac0747e62225.jpg>)

</center>
</div>
</div>

对每个 LLM,我们按所计算的权重 w 随机抽取 100 个 AI 智能体。每个 AI 智能 体在每个博弈情境中分别以 Person A 与 Person B 身份各玩 5 次。我们也让无人设的 “控制组” AI 智 能体各扮演每种角色玩每个博弈 100 次。


---
<!--
header: '2.2 社会偏好实验'
-->

<style scoped>
section {
    font-size: 22px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.note {
    font-size: 18px;
    line-height: 1.35;
    margin-top: 10px;
}
</style>

<center>

![h:500](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/537c838cd1b18ed810d5ff1279c6308719200826c402b2db53dc1eed5a9a9650.jpg>)

</center>

<div class="note">注：本图报告校准样本在 Charness and Rabin (2002) 两阶段博弈中的样本外表现。纵轴为 AI 智能体与人类受试者选择 “Left” 比例之间的绝对差异。白色柱为无 persona 的 AI 智能体，灰色柱为按单阶段博弈校准后的 AI 智能体样本；误差棒基于 AI 比例的 95% Wilson 置信区间。</div>

---
<!--
header: '2.2 社会偏好实验'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
table {
    font-size: 19px;
}
</style>

## 2.2.2 校准样本结论
<hr style="height: 4px; background-color: black; border: none;">

**预测改善：** 校准后的 persona mixture 比 persona-less controls 更接近人类选择。

**样本外迁移：** 单阶段博弈拟合出的权重可以迁移到结构不同但理论相关的两阶段博弈。

**误差减半：** 校准样本的 MSE 为 0.094，约为未校准控制组 0.182 的一半。

**核心含义：** 基于理论的 persona mixture 不仅能拟合已知数据，也能提升对新场景的预测能力。

---
<!--
header: '2.3 现状偏误'
-->

<style scoped>
section {
    font-size: 23px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
table {
    font-size: 19px;
}
</style>

## 2.3.1 Status quo bias：实验设计
<hr style="height: 4px; background-color: black; border: none;">

**原始实验**：Samuelson and Zeckhauser (1988) ，研究人们是否更倾向于选择被表述为“现状”的方案（status quo bias）。

**实验任务**：在汽车安全与公路安全之间分配联邦预算：（(汽车 70%,公路 30%)、(60%, 40%)、(50%, 50%)、(30%,  70%)），四个预算方案轮流成为现状（status quo）。

**Scenarios 概览**

<center>

| 变量 | 选项 | 数量 |
|---|---|---:|
| Baseline beliefs | 关于汽车安全与公路安全重要性的先验看法 | 12 |
| Car ownership | car owner、non-car owner | 2 |
| Status quo framing | 四个预算方案轮流被表述为现状 | 4 |
| 选择集合 | 四个汽车/公路安全预算分配方案 | 4 |
| 模型 | Gpt-4、Gpt-4o、Claude-Sonnet-3.5、Claude-Sonnet-3.7、Deepseek | 5 |

共有 $12 \times 2=24$ 类 agents；每类 agent 在 4 个 status quo framing 下选择预算方案，并在 5 个 LLM 上运行。

</center>

---
<!--
header: '2.3 现状偏误'
-->

<style scoped>
section {
    font-size: 22px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.note {
    font-size: 18px;
    line-height: 1.35;
    margin-top: 10px;
}
</style>

<center>

![h:520](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/d70ea523bd158a7ae5166b1bc92110e8a9d992cd04ed69f2fb143cffe4cc54f7.jpg>)

</center>

<div class="note">注：本表报告 Samuelson and Zeckhauser (1988) 预算分配实验的 AI 复现结果。列为条件 logit 离散选择模型，因变量为四个预算方案中的被选方案。解释变量包括汽车安全预算份额（AutoShare）、方案是否被表述为 status quo、以及方案与 status quo 之间的距离。样本合并五个 LLM，并通过模型交互项估计模型异质性。</div>

---
<!--
header: '2.3 现状偏误'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
table {
    font-size: 19px;
}
</style>

## 2.3.1 现状偏误结论
<hr style="height: 4px; background-color: black; border: none;">

**现状偏误：** 所有模型都更可能选择被表述为 status quo 的方案。

**距离惩罚：** 方案离现状越远，被选择的概率越低。

**模型差异：** Gpt-4o 的现状偏误相对较弱，但方向仍然一致。

**核心含义：** 即使经过大量 post-training，LLM 行为中仍保留了类似人类的启发式偏误。

---
<!--
header: '2.4 前景理论与复杂性'
-->

<style scoped>
section {
    font-size: 20px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
table {
    font-size: 16px;
}
.split {
    display: grid;
    grid-template-columns: 60% 40%;
    gap: 20px;
    align-items: center;
}
</style>

## 2.4.1 Complexity view of prospect theory：实验设计
<hr style="height: 4px; background-color: black; border: none;">

<div class="split">
<div>

**原始实验**：Oprea (2024b) 要求受试者为一系列二元彩票式问题给出 certainty equivalent，并提出 fourfold pattern 可能来自复杂性而非风险本身。

**核心问题**：fourfold pattern 是否必须来自风险，还是可能来自复杂性下的启发式反应？

</div>
<div>

<center>

![w:300](<prosperity.png>)

</center>

</div>
</div>

**Scenarios 概览**

<center>

| 变量 | 选项 | 数量 |
|---|---|---:|
| 初始禀赋 | 50 美元 | 1 |
| 概率条件 | 0.05、0.10、...、0.95 | 19 |
| 任务条件 | lottery、mirror | 2 |
| 收益框架 | gain、loss | 2 |
| 数学能力 persona | very bad at math、average at math、mathematical genius、无 persona | 4 |
| 模型 | Gpt-3.5-Turbo、Gpt-4o、Claude-Haiku-3、Claude-Sonnet-3.5、Deepseek | 5 |

每个 agent 运行 10 次，总计 $19 \times 2 \times 2 \times 4 \times 5 \times 10 = 15200$ 个观测。

</center>

---
<!--
header: '2.4 前景理论与复杂性'
-->

<style scoped>
section {
    font-size: 22px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.note {
    font-size: 18px;
    line-height: 1.35;
    margin-top: 10px;
}
</style>

<center>

![h:510](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/4845137255c18859cf925d6e7c4614962eea645fd0dacf9f8c9e6e57e5159681.jpg>)

</center>

<div class="note">注：本图报告作者对 Oprea (2024b) 的复现与扩展。横轴为赢得或损失 50 美元的概率，纵轴为 certainty equivalent 相对 lottery 或 mirror expected value 的偏离。列对应不同 LLM，行对应不同数学能力 persona。点为均值并附 95% 置信区间，线为各条件下的 OLS 拟合。</div>

---
<!--
header: '2.4 前景理论与复杂性'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 2.4.1 复杂性实验结论
<hr style="height: 4px; background-color: black; border: none;">

**条件同动：** lottery 与 mirror 条件大体同步变化，不存在前者有 fourfold pattern 而后者没有的情形。

**复杂性效应：** 数学能力越弱的 persona，越偏离 expected value，越接近前景理论式反应。

**模式一致：** 五个模型和大量模拟中，斜率方向与总体形状都较为稳定。

**核心含义：** 结果更支持“复杂性驱动的系统性启发式”，而不只是对风险任务模板的机械套用。

---
<!--
header: '2.5 最低工资与劳动替代'
-->

<style scoped>
section {
    font-size: 25px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
table {
    font-size: 19px;
}
</style>

## 2.5.1 Labor-labor substitution：实验设计
<hr style="height: 4px; background-color: black; border: none;">

**原始实验**：Horton (2025) 在在线劳动力市场中随机分配最低工资，发现雇主会转向更高生产率工人。

**原始发现**：最低工资提高后，雇主未显著减少招聘，而是转向更高生产率工人。

**Scenarios 概览**

<center>

| 变量 | 选项 | 数量 |
|---|---|---:|
| 招聘岗位 | Dishwasher；AI employer 必须雇佣一人 | 1 |
| 候选人 | experienced worker vs. inexperienced worker | 2 |
| 经验差异 | 1 年经验 vs. 0 年经验 | 1 |
| Experienced wage ask | 12、13、14、15、16、17 美元/小时 | 6 |
| Minimum wage | 无最低工资、15 美元/小时最低工资 | 2 |
| Reference wage | 不提供、提供 12 美元/小时参考工资 | 2 |
| 模型设定 | 43 个模型；temperature = 0.5 | 43 |

共有 $6 \times 2 \times 2 = 24$ 个情境；每个模型每个情境重复 5 次。

</center>

---
<!--
header: '2.5 最低工资与劳动替代'
-->

<style scoped>
section {
    font-size: 22px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.note {
    font-size: 18px;
    line-height: 1.35;
    margin-top: 12px;
}
</style>

<center>

![w:980](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/4e07616c2b28bcc4a86815630a464714ed4f74ace8c7eb5124f013211b52feea.jpg>)

</center>

<div class="note">注：本表报告最低工资是否施加于 AI employer 对被雇佣工人工资和经验的影响。因变量为被雇佣工人的小时工资与经验年限；列 (1)、(3) 不提供参考工资，列 (2)、(4) 提供 12 美元/小时的参考工资。观测来自 43 个模型，含模型固定效应，标准误按模型聚类。</div>

---
<!--
header: '2.5 最低工资与劳动替代'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 2.5.1 最低工资实验结论
<hr style="height: 4px; background-color: black; border: none;">

**工资上移：** 最低工资使被雇佣工人的小时工资显著上升；给出参考工资后增幅更大。

**经验上移：** 最低工资使雇主更倾向于选择经验更高的工人；给出参考工资后这一替代更强。

**方向一致：** AI employer 的选择与 Horton (2025) 所强调的 labor-labor substitution 方向一致。

**核心含义：** LLM 不仅能模拟态度类判断，也能在更接近 field setting 的雇佣选择中反映政策冲击下的替代边际。

---
<!--
header: '3. 为什么以及何时能从 Homo silicus 中学习'
-->

<style scoped>
section {
    font-size: 24px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.split {
    display: grid;
    grid-template-columns: 44% 56%;
    gap: 24px;
    align-items: center;
}
.note {
    font-size: 17px;
    line-height: 1.35;
    margin-top: 8px;
}
</style>

## 3.1 为什么 LLM 能模拟人类行为
<hr style="height: 4px; background-color: black; border: none;">

<div class="split">

<div>

**信息来源**：LLM 能模拟人类行为，首先因为训练数据包含大量社会世界信息；这些信息不仅来自学术文献，也来自新闻、社交媒体、书籍、评价和交易记录。

**两条路径**：显性路径是社会科学文献中的理论与经验结果；隐性路径是日常文本中的经济推理、协商、购买和互动痕迹。

**重要边界**：训练语料不等于社会世界本身；语料经过发表机制、自我呈现、平台选择和模型开发者筛选，因此 AI simulation 不是直接的人类行为证据。

</div>

<div>

![w:650](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/0298c18d8936f7acaeaaf5fd4698a585124ba7314f70d4480a401df9db8d817a.jpg>)

<div class="note">注：本图概括了从社会世界到 LLM 预测的训练数据管道。LLM 可能通过社会科学文献中的显性理论和经验结果学习人类行为，也可能通过非学术文本中记录的“行动中的社会世界”学习行为模式。</div>

</div>

</div>

---
<!--
header: '3. 为什么以及何时能从 Homo silicus 中学习'
-->

<style scoped>
section {
    font-size: 24px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.cols {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
}
.box {
    border-left: 5px solid black;
    padding-left: 18px;
}
</style>

## 3.2 Homo silicus as theory：作为“可执行理论”
<hr style="height: 4px; background-color: black; border: none;">

<div class="cols">

<div class="box">

**传统经济模型**

**优势**：透明、可解释，能清楚说明状态变量、偏好、约束和均衡逻辑。

**局限**：结构较固定，难以自然纳入新信息，也难以直接迁移到不同情境。

**例子**：Charness and Rabin 模型可预测二人分配；若加入朋友关系、多人分配或动态博弈，往往需要重新建模。

</div>

<div class="box">

**Homo silicus**

**定位**：LLM simulation 更像“可执行理论”；研究者用自然语言写出情境、角色、偏好、约束和信息结构。

**优势**：同一套理论化 prompt 可快速应用到新场景。经济理论提供清晰指令，LLM 提供在自然语言场景中执行指令的能力。

</div>

</div>

---
<!--
header: '3. 为什么以及何时能从 Homo silicus 中学习'
-->

<style scoped>
section {
    font-size: 23px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.split {
    display: grid;
    grid-template-columns: 46% 54%;
    gap: 24px;
    align-items: center;
}
.note {
    font-size: 17px;
    line-height: 1.35;
    margin-top: 8px;
}
</style>

## 3.3 用 Homo silicus 探索未知领域
<hr style="height: 4px; background-color: black; border: none;">

<div class="split">

<div>

**基本定位**：AI simulation 是“导航工具”，不是最终裁判；它适合在真实人类数据昂贵或尚不存在时，帮助识别值得验证的机制。

**使用方式**：先在有 human ground truth 的相关任务中校准 agents，再迁移到理论相近的新场景；若基准任务表现良好，新场景预测更值得作为线索。

**风险控制**：AI simulation 可能产生 false positives，也可能遗漏真实机制；因此 AI 结果应服务于后续理论建模、实验设计和真实数据收集。

</div>

<div>

![w:650](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/8df3901658f3f98bb4354ae1fc38af2499f7c20f229b70e7fe6dfef07cc76271.jpg>)

<div class="note">注：本图说明 AI simulations 与社会科学知识之间的关系。绿色区域是真实命题，黑色区域是已有社会科学文献研究过的命题，蓝色区域是某组 AI agents 预测为真的命题。AI simulation 的价值在于扩大搜索范围，但也可能产生误报或漏报。</div>

</div>

</div>

---
<!--
header: '4. 概念问题与方法边界'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.issue {
    margin-bottom: 18px;
}
</style>

## 4.1-4.3 三类基础批评
<hr style="height: 4px; background-color: black; border: none;">

<div class="issue">

**4.1 Garbage in, garbage out**：训练数据有选择性，尤其偏向“会留下公开文本的人”。作者回应说，LLM 并非简单输出语料均值，而是从条件分布生成反应；同时互联网文本也包含交易、评论、协商和决策过程的痕迹。

</div>

<div class="issue">

**4.2 记忆化与 performativity**：关键不在于是否“读过”，而在于是否只是浅层复述。若模型学到的是可迁移概念，例如 Nash equilibrium 的一般定义，记忆化反而可能成为有用的社会科学知识来源。

</div>

<div class="issue">

**4.3 黑箱与 world model**：作者承认 LLM 内部机制和 world model 可能不一致。但社会科学使用 LLM 不必以完全理解模型内部为前提；更稳妥的做法是降低对隐含 world model 的依赖，用清晰指令和可检验小任务约束模拟。

</div>

---
<!--
header: '4. 概念问题与方法边界'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
.issue {
    margin-bottom: 18px;
}
</style>

## 4.4-4.6 三类实践风险
<hr style="height: 4px; background-color: black; border: none;">

<div class="issue">

**4.4 是否只是模拟**：与传统 agent-based model 不同，研究者不能直接控制 Homo silicus 的内部行为规则。prompt 可以赋予信念、偏好和经历，但最终行为仍由底层模型生成。

</div>

<div class="issue">

**4.5 Prompt hacking**：低门槛带来选择性报告风险，类似 p-hacking。作者建议报告多种 prompt 扰动下的稳健性，并公开完整 simulation code，使他人能检查和复现数据生成过程。

</div>

<div class="issue">

**4.6 因果推断挑战**：prompt 改变一个因素时，模型可能同时改变对未说明信息的推断。最低工资实验中的参考工资就是例子。因此 AI 实验即便随机化，也需要认真处理外部有效性和未说明条件。

</div>

---
<!--
header: '6. 总结'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 总结：本文的核心贡献与边界
<hr style="height: 4px; background-color: black; border: none;">

**经验结果**：多个经济学实验表明，LLM agents 能在许多场景下复现人类实验的核心定性模式；偏离人类结果时，也可能暴露新的研究问题或机制假说。

**概念贡献**：Homo silicus 最适合被理解为一种“灵活可执行的理论”。它不是 Homo sapiens，也不能替代真实人类证据。

**实践价值**：AI simulation 可低成本探索参数空间、压力测试实验设计、形成先验并校准统计功效；开源软件降低了复现、透明和更新成本。

**未来边界**：关键任务是识别哪些机制能被清晰写成 prompt，哪些领域在数字文本中有充分表征，哪些任务可以用相近的人类数据进行基准校准。

---
<!--
_class: lead
-->

<style scoped>
section {
    font-size: 36px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
h1 {
    font-size: 80px;
}
</style>

# 谢谢
汇报人：付鹏宇
