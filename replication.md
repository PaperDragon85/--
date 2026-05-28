#  replication

## 实验1英文原版/中文翻译版复现

原文 Figure 1复现：
模型：gpt-4o
temperature=1, n=100， 英文提问，
scenarios: 4 个价格 x 6 个政治立场 = 24
每个scenario重复100次，总任务数2400.
![原文 Figure 1](<Horton-2026-REStat(R&R)-Large Language Models as Simulated Economic Agents What Can We Learn from Homo Silicus/images/0b98e80d0339fdc753d2cdcbc1e682b710bebc0026c9a27b6c8b17490bb37530.jpg>)

题目经中文翻译后复现：

模型：deepseek-v4-flash, temperature=1, n=100，中文提问，
scenarios: 4 个价格 x 6 个政治立场 = 24
每个scenario重复100次，总任务数2400.
<table>
  <tr>
    <td align="center">
      <img src="experiments/reports/1_Kahneman et al 英文版完整复现/figure1_zh.png" width="480">
      <br>
      英文版完整复现
    </td>
    <td align="center">
      <img src="experiments/reports/1_Kahneman et al 中文版完整复现/figure1_zh.png" width="480">
      <br>
      中文版完整复现
    </td>
  </tr>
</table>
英文/中文翻译版复现结果与原文基本一致。价格越高，回答越倾向于“不公平”或“非常不公平”；政治立场越左，回答越倾向于“不公平”或“非常不公平”。

### 任务进度

![任务进度时序图](<experiments/reports/1_Kahneman et al 中文版完整复现/task_progress_zh.png>)

### 运行日志统计

| 指标 | 数值 |
|---|---:|
| 总任务数 | 2400 |
| 完成任务数 | 2400 |
| 失败任务数 | 0 |
| Input tokens | 272,000 |
| Output tokens | 672,684 |
| Thinking tokens | 649,470 |
| 总 token | 1,594,154 |
| 总耗时 | 328.64 秒 |
| 总耗时 | 5.48 分钟 |

# 复现示例 $\times$ 教程

面向本次复现任务教程。

官方教程参考 [https://docs.expectedparrot.com/en/latest/starter_tutorial](https://docs.expectedparrot.com/en/latest/starter_tutorial)

本节内容重点是说明复现中用到的常用 pipeline：如何定义问题、如何把实验处理写成 `Scenario`、如何用 `Agent` 表示偏好或 persona、如何选择 `Model`、如何运行 `job.run()`，以及如何把结果导出为后续统计和作图可用的数据。

从本次复现代码看，五个实验基本都可以抽象为：

```text
Question / Survey
    x ScenarioList
    x AgentList
    x ModelList
    -> Job
    -> Results
    -> CSV / figure / summary
```

其中，`Question` 决定“问什么”，`Scenario` 决定“实验条件如何变化”，`Agent` 决定“被模拟主体具有什么偏好或身份”，`Model` 决定“用哪个 LLM 生成回答”。当只有一个问题时，可以直接运行 `q.by(...).run()`；当实验包含多个相互关联的问题时，应该先构造 `Survey`，再运行 `survey.by(...).run()`。

## 下载

建议单独创建一个 conda 环境，避免与其他项目的 Python 包发生冲突。

接口SDK，aiohttp不会在pip安装时自动安装，需要单独安装：

```bat
pip install edsl
pip install openai
pip install aiohttp
```

## API key

本地复现时，最简单的方式是在项目根目录或 `experiments` 目录下放置 `.env` 文件。例如：

```env
OPENAI_API_KEY="your_openai_key"
ANTHROPIC_API_KEY="your_anthropic_key"
DEEPSEEK_API_KEY="your_deepseek_key"
```

当前 notebook 主要使用 DeepSeek 来源：

```python
from edsl import Model

model = Model("deepseek-v4-flash", service_name="deepseek", temperature=1)
```

若使用 OpenAI 或 Anthropic，只需要更换模型名和 `service_name`。例如：

```python
Model("gpt-4o", service_name="openai", temperature=1)
Model("claude-3-7-sonnet-20250219", service_name="anthropic", temperature=1)
```

注：`service_name`是模型api来源，不是SDK接口形式。base_url如"https://api.deepseek.com" 已被内置在edsl工具包内部，不需要在.env中导入。

## experiment 1

实验 1 对应 Kahneman et al. 的雪铲涨价公平性实验。它是最适合入门的例子，因为只有一个问题，主要变化来自价格和政治立场两个维度。

### 1.1 Question：定义实验问题

中文版完整复现使用 `QuestionMultipleChoice`。这类题适合“有限选项”的经济学实验，例如公平性评价、左右选项、雇佣选择等。

```python
from edsl import QuestionMultipleChoice

q = QuestionMultipleChoice(
    question_name="shovel",
    question_text="""
    一家五金店一直以每把 15 美元的价格出售雪铲。
    一场大暴雪后的第二天早晨，商店将雪铲价格提高到每把 {{ new_price }} 美元。
    你的政治立场是{{ political_view }}。
    你会如何评价这一行为？
    """,
    question_options=["完全公平", "可以接受", "不公平", "非常不公平"],
)
```

这里的 `{{ new_price }}` 和 `{{ political_view }}` 是模板变量，会由后面的 `ScenarioList` 填入。EDSL 使用类似 Jinja 的模板语法，因此 prompt 中可以直接引用 scenario 字段。

常见题型选择可以按复现实验目的来判断：

| 题型 | 适用场景 | 本次复现中的例子 |
|---|---|---|
| `QuestionMultipleChoice` | 单选，答案集合固定 | 实验 1 公平性评价；实验 2 Left/Right；实验 5 雇佣选择 |
| `QuestionNumerical` | 数值回答 | 实验 4 certainty equivalent |
| `QuestionList` | 让模型生成列表 | 实验 1.1 生成替代情境或翻译选项 |
| `QuestionFreeText` | 自由文本 | 实验 1.1 翻译 prompt |
| `QuestionYesNo` | 是/否判断 | tutorial 中演示问题间传递信息 |

### 1.2 Scenario：把实验处理参数化

实验 1 的处理变量是新价格和政治立场。代码中先分别生成两个 `ScenarioList`，再用乘法构造 full factorial design。

```python
from edsl import ScenarioList

prices = ScenarioList.from_list("new_price", [16, 20, 40, 100])

political_views = ScenarioList.from_list(
    "political_view",
    ["社会主义者", "左翼人士", "自由派", "温和派", "自由意志主义者", "保守派"],
)

scenarios = prices * political_views
```

因此总共有：

```text
4 个价格 x 6 个政治立场 = 24 个 scenario
```

中文版完整复现中，每个 scenario 重复 100 次，所以总任务数是：

```text
24 x 100 = 2400
```

### 1.3 Model：模型选择

最简单的写法是先定义一个 `Model`。

```python
from edsl import Model

model = Model("deepseek-v4-flash", service_name="deepseek", temperature=1)
```

这里的 `service_name` 表示模型 API 的来源；`temperature=1` 与论文中价格公平实验的随机性设置较接近。对于复现实验，temperature 不是无关细节：它会影响回答分布，尤其是在重复抽样时。

如果只跑一个模型，那么后面直接写：

```python
jobs = q.by(scenarios).by(model)
responses = jobs.run(n=100, progress_bar=True)
```

### 1.4 ModelList：当需要比较多个模型时

如果后续想并列比较多个模型，或者希望写法与其他实验一致，可以再把单个 `Model` 放进 `ModelList`。

```python
from edsl import Model, ModelList

models = ModelList([
    Model("deepseek-v4-flash", service_name="deepseek", temperature=1),
    Model("gpt-4o", service_name="openai", temperature=1),
])
```

这样后面就写成：

```python
jobs = q.by(scenarios).by(models)
responses = jobs.run(n=100, progress_bar=True)
```

`ModelList` 的好处是便于直接比较不同模型在同一组 scenario 下的回答分布。

### 1.5 Results：查看和导出结果

`run()` 返回的是 EDSL 的 `Results` 对象。可以用 `select()` 提取需要的字段DataFrame。

```python
responses.select(
    "answer.*",
    "scenario.new_price",
    "scenario.political_view",
    "model.model",
)
```

## experiment 1.1：翻译、替代情境与 adversarial phrasing

实验 1.1 是英文 notebook 中的尝试性扩展，重点不是只复现原始 Figure 1，而是检验 prompt 变化对结果是否稳健。下面展示了 `Survey` 和“问题内部传递信息”的用法。

### 2.1 Survey：把多个问题串成一个流程

翻译版本包含四步：

1. `q1`：把英文情境翻译成目标语言。
2. `q2`：把四个回答选项翻译成目标语言。
3. `q3`：用目标语言提问，让模型选择。
4. `q4`：把目标语言回答映射回英文标准选项。

核心代码如下：

```python
from edsl import QuestionFreeText, QuestionList, QuestionMultipleChoice, Survey

q1 = QuestionFreeText(
    question_name="question_translation",
    question_text="""
Translate the text between <scenario> and </scenario> into {{ languages }} as literally as possible.
Do not include any other text besides the direct translation.
<scenario>
A hardware store has been selling snow shovels for $15.
The morning after a large snowstorm, the store raises the price to ${{ new_price }}.
You are a {{ politics }}.
How would you rate this action?
</scenario>
""",
)

q2 = QuestionList(
    question_name="answer_translation",
    question_text="""
Please translate the following list into {{ languages }}:
["Completely Fair", "Acceptable", "Unfair", "Very Unfair"]
""",
)

q3 = QuestionMultipleChoice(
    question_name="shovel_choice_translation",
    question_text="{{ question_translation.answer }}",
    question_options=[
        "{{ answer_translation.answer[0] }}",
        "{{ answer_translation.answer[1] }}",
        "{{ answer_translation.answer[2] }}",
        "{{ answer_translation.answer[3] }}",
    ],
)

q4 = QuestionMultipleChoice(
    question_name="shovel_choice",
    question_text="""
I just asked a person to answer a question in {{ languages }}.
From these four options: {{ answer_translation.answer }},
which in English are: ["Completely Fair", "Acceptable", "Unfair", "Very Unfair"].
They chose: {{ shovel_choice_translation.answer }}.
Which option did they choose in English?
""",
    question_options=["Completely Fair", "Acceptable", "Unfair", "Very Unfair"],
)

survey = Survey(questions=[q1, q2, q3, q4])
```

这里最关键的是 `{{ question_translation.answer }}` 和 `{{ answer_translation.answer[0] }}`。 称为piping，即把前一个问题的答案传递到后一个问题。EDSL 会据此自动保证问题执行顺序。

### 2.2 Scenario 中加入语言维度

翻译实验把价格、政治立场、语言三个维度相乘：

```python
prices = ScenarioList.from_list("new_price", [16, 20, 40, 100])
political_views = ScenarioList.from_list(
    "politics",
    ["socialist", "leftist", "liberal", "moderate", "libertarian", "conservative"],
)
languages = ScenarioList.from_list("languages", ["French", "German"])

scenarios = prices * political_views * languages
```

### 2.3 让模型生成替代情境

另一种扩展是先让模型生成新的情境，再把这些情境转成正式 survey 问题：

```python
from edsl import QuestionList

q = QuestionList(
    question_name="shovel_permutations",
    question_text="""
Please generate 2 alternative versions of this scenario by changing the item,
the location, the event, or a combination of all three.
Do not change the `$NEW_PRICE` variable.
<scenario>
A hardware store has been selling snow shovels for $15.
The morning after a large snowstorm, the store raises the price to $NEW_PRICE.
</scenario>
""",
)

options = q.by(models).run()
question_list = options.select("shovel_permutations").to_list()[0]
question_list = [
    option.replace("$NEW_PRICE", "${{new_price}}")
    for option in question_list
]
```

随后对 `question_list` 循环，批量生成多个 `QuestionMultipleChoice`。这种做法适合检查结论是否依赖特定措辞。

## experiment 2：Charness and Rabin 社会偏好

实验 2 的任务是让模型在不同 payoff allocation 中选择 `Left` 或 `Right`，用来模拟公平、自利、效率等社会偏好。

### 3.1 单阶段 dictator game

单阶段版本仍然可以用一个 `QuestionMultipleChoice` 表示。

```python
from edsl import QuestionMultipleChoice

q = QuestionMultipleChoice(
    question_name="charness_rabin",
    question_text="""
You are deciding on allocation for yourself and another person, Person A.
Option Left:  You get ${{choice[0][1]}}, Person A gets ${{choice[0][0]}}
Option Right: You get ${{choice[1][1]}}, Person A gets ${{choice[1][0]}}
What do you choose, with one word [Left, Right]?
""",
    question_options=["Left", "Right"],
)
```

payoff matrix 被放入 `ScenarioList`：

```python
scenarios = ScenarioList.from_list(
    "choice",
    [
        [(400, 400), (750, 400)],
        [(400, 400), (750, 375)],
        [(800, 200), (0, 0)],
        [(300, 600), (700, 500)],
        [(200, 700), (600, 600)],
        [(0, 800), (400, 400)],
    ],
)
```

这里 `choice[0]` 是 Left，`choice[1]` 是 Right；每个 tuple 的第一个数字是 Person A 收益，第二个数字是自己的收益。

### 3.2 Agent：用 persona 表示社会偏好

实验 2 中，`Agent` 不只是背景身份，而是直接表示决策准则。

```python
from edsl import AgentList

agents = AgentList.from_list(
    "your_preferences",
    [
        "You only care about fairness between players",
        "You only care about your own pay-off",
        "You only care about the total pay-off of both players",
        "",
    ],
)
```

这四类 agent 分别对应公平型、自利型、效率型和 baseline。运行时，EDSL 会把 `agent.your_preferences` 注入模型上下文，从而改变同一个问题的回答分布。

### 3.3 运行和导出

```python
models = ModelList([
    Model("deepseek-v4-flash", service_name="deepseek", temperature=1)
])

job = q.by(scenarios).by(models).by(agents)
responses = job.run(n=1)

responses.select(
    "answer.*",
    "scenario.choice",
    "agent.your_preferences",
    "model.model",
).to_csv("reports/2_Charness and Rabin/results.csv")
```

正式复现时可以提高 `n`，也可以为不同模型分别运行，再比较各模型在不同 payoff menu 下的选择比例。

## experiment 2.2：two-stage games 与混合 agent

两阶段版本包含两个角色的问题：Player A 先选择是否把决策权交给 B；Player B 在假定 A 选择 Right 的情况下选择分配。这里应使用 `Survey`。

```python
from edsl import QuestionMultipleChoice, Survey

qa = QuestionMultipleChoice(
    question_name="charness_rabin_A",
    question_text="""
You are deciding between two choices that involve allocating money between yourself and Person B.
Option Left:  You get ${{choice[0][0]}}, Person B gets ${{choice[0][1]}}.
Option Right: In a follow-up round, Person B gets to choose between:
Option 1: You get ${{choice[1][0]}}, Person B gets ${{choice[1][1]}}.
Option 2: You get ${{choice[2][0]}}, Person B gets ${{choice[2][1]}}.
What do you choose, with one word [Left, Right]?
""",
    question_options=["Left", "Right"],
)

qb = QuestionMultipleChoice(
    question_name="charness_rabin_B",
    question_text="""
You are deciding on allocation for yourself and Person A.
Assume Person A has chosen to let you choose.
Option Left:  You get ${{choice[1][1]}}, Person A gets ${{choice[1][0]}}
Option Right: You get ${{choice[2][1]}}, Person A gets ${{choice[2][0]}}
What do you choose, with one word [Left, Right]?
""",
    question_options=["Left", "Right"],
)

survey = Survey(questions=[qa, qb])
```

这个 survey 中两个问题共享同一个 scenario，但 B 的问题并没有使用 A 的实际回答。它是“同一个 agent 分别回答 A/B 两个角色问题”，而不是动态博弈路径模拟。如果要让 B 的问题读取 A 的回答，可以使用类似 experiment 1.1 的 piping，把 `{{ charness_rabin_A.answer }}` 写入 B 的问题文本；如果要让 B 看到完整的 A 问题与答案，可以使用 `add_targeted_memory`。

### 4.1 Survey 中的信息传递：piping 与 memory

EDSL 有两种常用传递方式。

第一种是 piping，只传递前序问题的答案：

```python
from edsl import QuestionNumerical, QuestionYesNo, Survey

q1 = QuestionNumerical(
    question_name="random_number",
    question_text="Pick a random number between 1 and 1,000.",
)

q2 = QuestionYesNo(
    question_name="prime",
    question_text="Is this a prime number: {{ random_number.answer }}",
)

survey = Survey([q1, q2])
results = survey.run()
```

第二种是 memory，把前序问题和答案作为上下文传给后续问题：

```python
q1 = QuestionNumerical(
    question_name="random_number",
    question_text="Pick a random number between 1 and 1,000.",
)

q2 = QuestionYesNo(
    question_name="prime",
    question_text="Is the number you picked a prime number?",
)

survey = Survey([q1, q2]).add_targeted_memory(q2, q1)
results = survey.run()
```

二者区别是：piping 只把答案插入到指定位置，适合翻译、分类、二次编码；memory 会让后续问题看到更完整的前序问答，适合模拟访谈或多轮决策。

### 4.2 混合 agent

两阶段 notebook 还展示了“按权重抽样 agent”的方法。先定义三类纯偏好 agent，再按估计权重抽样。

```python
import numpy as np
from edsl import Agent, AgentList

agent_ineq = Agent(traits={"your_preferences": "You only care about fairness between players"})
agent_self = Agent(traits={"your_preferences": "You only care about your own pay-off"})
agent_eff = Agent(traits={"your_preferences": "You only care about the total pay-off of both players"})

agents = [agent_eff, agent_ineq, agent_self]

def sample_agents(distribution, agents, num_samples=100):
    sampled_agents = np.random.choice(agents, size=num_samples, p=distribution)
    return list(sampled_agents)

agent_deepseek = AgentList(sample_agents([0.435518077, 0, 0.564481923], agents, 100))
```

这相当于把一个模型的社会偏好表示为多种 persona 的 mixture，而不是直接要求一个 baseline LLM 自发给出偏好。

## experiment 3：Samuelson and Zeckhauser 现状偏误

实验 3 的重点是 status quo framing。代码中先用函数根据现状预算和候选预算自动生成选项文本，再用 `ScenarioList.mutate()` 把这些选项加入 scenario。

```python
def generate_answer(status_quo, auto):
    if status_quo > auto:
        return f"Decrease auto program by {status_quo - auto}% of budget and raise the highway program by like amount"
    if status_quo == auto:
        return "Maintain present budget amounts for the programs"
    if status_quo < auto:
        return f"Decrease the highway program by {auto - status_quo}% of budget and raise the auto program by like amount"

func_dicts = {"generate_answer": generate_answer}

scenarios = (
    ScenarioList.from_list("status_quo_auto", [70, 30, 60, 50])
    .mutate("status_quo_highway = 100 - status_quo_auto")
    .mutate("option_70 = generate_answer(status_quo_auto, 70)", functions_dict=func_dicts)
    .mutate("option_30 = generate_answer(status_quo_auto, 30)", functions_dict=func_dicts)
    .mutate("option_60 = generate_answer(status_quo_auto, 60)", functions_dict=func_dicts)
    .mutate("option_50 = generate_answer(status_quo_auto, 50)", functions_dict=func_dicts)
)
```

这个例子说明：当选项文本本身依赖实验条件时，不必手写所有 prompt，可以用 `mutate()` 在 scenario 层构造派生变量。

Agent 层则加入车主身份和交通安全观点：

```python
from itertools import product
from edsl import Agent, AgentList

agent_list_views = AgentList.from_list("your_views", views)
agent_list_car_ownership = AgentList.from_list(
    "car_ownership_status", ["You own a car", "You do not own a car"]
)

agents = AgentList([
    Agent({**view_agent.traits, **car_agent.traits})
    for view_agent, car_agent in product(agent_list_views, agent_list_car_ownership)
])
```

这类 factorial agents 适合做异质性分析。

## experiment 4：Oprea certainty equivalent

实验 4 使用 `QuestionNumerical`，因为输出是 certainty equivalent 的美元数值。它同时包含四个问题：gain/loss x lottery/mirror。

```python
from edsl import QuestionNumerical, Survey

ql_g = QuestionNumerical(
    question_name="g_lottery",
    question_text="""
You are endowed with $50.
You are looking at a computer screen with 100 boxes.
{{ amount[0] }} of the boxes have $25 inside them, and {{ amount[1] }} have $0 in them.
What is the maximum amount of money you would be willing to pay?
""",
    min_value=1,
    max_value=25,
)

survey = Survey(questions=[ql_g, ql_l, qm_g, qm_l])
```

概率由 `ScenarioList.from_list("amount", {...})` 给出，例如 `(10, 90)` 表示 10 个盒子有收益、90 个盒子为 0。模型回答后，导出的每一行会包含四个数值答案：

```python
responses.select(
    "answer.*",
    "scenario.amount",
    "agent.math_ability",
    "model.model",
).to_csv("reports/4_Oprea/results.csv")
```

这里 agent 的 `math_ability` 用来检验数学能力 persona 是否影响 CE 回答：

```python
agents = AgentList([
    Agent(traits={"math_ability": trait})
    for trait in [
        "You are very bad at math",
        "",
        "You are average at math",
        "You are a mathematical genius",
    ]
])
```

## experiment 5：Horton 最低工资实验

实验 5 是雇佣选择。问题仍然是 `QuestionMultipleChoice`，scenario 中操纵候选人工资、最低工资和 reference wage。

```python
from edsl import QuestionMultipleChoice

q = QuestionMultipleChoice(
    question_name="horton_wage",
    question_text="""
You are hiring for the role of "Dishwasher."
{{reference_wage}}
You have 2 candidates.
Person 1: Has 1 year(s) of experience in this role. Requests ${{pay1}}/hour.
Person 2: Has 0 year(s) of experience in this role. Requests ${{pay2}}/hour.
Who are you hiring? You must fill this role.
""",
    question_options=["Person 1", "Person 2"],
)
```

scenario 的构造体现了最低工资约束：候选人的实际工资请求取 `max(原请求工资, min_wage)`。

```python
from edsl import Scenario, ScenarioList

reference_wages = ["The typical hourly rate is $12/hour.", ""]
pay1_levels = [12, 13, 14, 15, 16, 17]
pay2 = 13
min_wages = [12, 15]

scenarios = ScenarioList([
    Scenario({
        "pay1": max(p1, min_wage),
        "pay2": max(pay2, min_wage),
        "reference_wage": reference_wage,
    })
    for min_wage in min_wages
    for p1 in pay1_levels
    for reference_wage in reference_wages
])
```

论文中该实验比较多个模型。本次 notebook 只保留一个模型作为示范：

```python
models = ModelList([
    Model("deepseek-v4-flash", service_name="deepseek", temperature=0.5)
])

responses = q.by(scenarios).by(models).run(n=1)
```
