# EDSL / Expected Parrot 复现实验必要教程（离线 Markdown 摘要）

> 目的：为复现 Horton et al. (2026 revised)《Large Language Models as Simulated Economic Agents》中的 5 个 LLM 模拟实验，整理 EDSL / Expected Parrot 文档中最必要的部分。
>
> 说明：这不是官网完整镜像，而是从官方文档索引 `llms.txt` 与核心教程页面整理出来的“复现够用版”。若要查看完整 API 细节，请访问文末源链接。

---

## 0. `llms.txt` 是什么？

`llms.txt` 是一种面向 LLM 的文档索引/导航文件。它通常放在网站根目录或文档目录下，用 Markdown/纯文本列出网站的重要页面、简短说明和链接，方便 LLM 或 RAG 工具快速发现哪些页面值得读取。

Expected Parrot 的文档页提供了：

```text
https://docs.expectedparrot.com/llms.txt
```

这个文件列出了 EDSL 文档中的主要页面，例如：

- Installation
- Getting Started
- Managing Keys
- Questions
- Scenarios
- Agents
- Surveys
- Jobs
- Results
- Language Models
- Remote Inference
- Remote Caching
- Costs
- Starter Tutorial
- Offline Inference Services

因此，它可以理解为：**给 LLM/自动化工具用的文档地图**。你可以先读它，再决定要抓取哪些具体教程页面。

---

## 1. 复现论文前的推荐环境

强烈建议新建 conda 环境，不要在全局 Python 或 open-webui 环境里安装 EDSL。

```bat
conda create -n edsl-replication python=3.12 -y
conda activate edsl-replication
python -m pip install --upgrade pip
pip install edsl
```

验证安装：

```bat
python -c "import edsl; print(edsl.__version__)"
```

如果要在 Jupyter / VSCode 使用该环境：

```bat
pip install ipykernel
python -m ipykernel install --user --name edsl-replication --display-name "Python (edsl-replication)"
```

---

## 2. EDSL 是否必须登录 Expected Parrot？

不一定。

EDSL 有两种运行方式：

### 2.1 本地运行 local inference

你的电脑运行 EDSL 代码，然后用你自己的模型服务商 API key 调用模型。

流程：

```text
本地 Python / Notebook
    ↓
EDSL 构造 survey / agent / scenario / model
    ↓
用你的 API key 调用 OpenAI / Anthropic / DeepSeek / Google 等模型
    ↓
结果返回本地
```

这种方式不一定需要 Expected Parrot 账号，但你需要自己的模型服务商 key。

### 2.2 远程运行 remote inference

开启 remote inference 后，`run()` 会把 survey/job 发送到 Expected Parrot 服务器运行。它会自动保存：

- job history
- results
- costs
- logs
- remote cache

这种方式需要 Expected Parrot 账号和 Expected Parrot API key。它的好处是：统一访问模型、远程缓存、协作分享、结果留档。

---

## 3. API key 管理

EDSL 支持两种 key 管理方式。

### 3.1 Expected Parrot 账号管理

适合：使用 remote inference、团队协作、共享 key、使用统一模型入口。

你可以在 Expected Parrot 的 Keys 页面添加自己的模型 key，或用 Expected Parrot key 调用平台支持的模型。

### 3.2 本地 `.env` 文件

适合：本地复现论文实验，不想通过 Expected Parrot 服务器运行。

在你的项目目录创建 `.env`：

```env
OPENAI_API_KEY='your_openai_key'
ANTHROPIC_API_KEY='your_anthropic_key'
DEEPSEEK_API_KEY='your_deepseek_key'
GOOGLE_API_KEY='your_google_key'
MISTRAL_API_KEY='your_mistral_key'
TOGETHER_API_KEY='your_together_key'
XAI_API_KEY='your_xai_key'

# 只有需要 remote inference / posting content 时才需要
EXPECTED_PARROT_API_KEY='your_expected_parrot_key'
```

注意：不要把 `.env` 上传到 GitHub。

---

## 4. EDSL 的核心抽象

复现这篇论文时，可以把每个实验都拆成：

```text
Question + Scenario + Agent + Model + Survey/Job + Results
```

### 4.1 Question：实验问题

Question 是你问 LLM 的问题。常用类型包括：

- `QuestionFreeText`：自由文本回答
- `QuestionMultipleChoice`：单选题
- `QuestionCheckBox`：多选题
- `QuestionLinearScale`：量表题
- `QuestionNumerical`：数值回答
- `QuestionDict`：结构化字典回答
- `QuestionLikertFive`：五点 Likert 量表

例子：价格公平实验可以用 multiple choice。

```python
from edsl import QuestionMultipleChoice

q = QuestionMultipleChoice(
    question_name="fairness_rating",
    question_text=(
        "A hardware store has been selling snow shovels for $15. "
        "The morning after a large snowstorm, the store raises the price to $20. "
        "Rate this action."
    ),
    question_options=["Very Unfair", "Unfair", "Acceptable", "Completely Fair"],
    use_code=True,
    include_comment=False,
)
```

### 4.2 Scenario：实验参数

Scenario 是 prompt 里的可变参数，例如价格、政治倾向、工资、概率等。

```python
from edsl import Scenario, ScenarioList

scenarios = ScenarioList([
    Scenario({"old_price": 15, "new_price": 20}),
    Scenario({"old_price": 15, "new_price": 40}),
])
```

Question 中可使用 Jinja2 模板：

```python
q = QuestionMultipleChoice(
    question_name="fairness_rating",
    question_text=(
        "A hardware store has been selling snow shovels for ${{ old_price }}. "
        "The morning after a large snowstorm, the store raises the price to ${{ new_price }}. "
        "Rate this action."
    ),
    question_options=["Very Unfair", "Unfair", "Acceptable", "Completely Fair"],
)
```

### 4.3 Agent：模拟主体 / persona

Agent 用来给 LLM 加上身份、偏好或约束。

```python
from edsl import Agent

agent = Agent(traits={
    "persona": "You are a libertarian."
})
```

论文第二个实验中，社会偏好 persona 可以写成：

```python
Agent(traits={"persona": "You only care about fairness between players."})
Agent(traits={"persona": "You only care about the total payoff of both players."})
Agent(traits={"persona": "You only care about your own payoff."})
```

### 4.4 Model：底层大模型

Model 指定使用哪个 LLM。

```python
from edsl import Model

model = Model("gpt-4o")
```

如果要复现论文，不同实验需要使用论文图表注释中的模型设置。例如：GPT-4、GPT-4o、Claude、DeepSeek、Llama 等。

### 4.5 Survey / Job：组合并运行

简单问题可以直接运行：

```python
results = q.by(agent).by(scenarios).by(model).run()
```

多个问题可以组合成 Survey：

```python
from edsl import Survey

survey = Survey(questions=[q1, q2, q3])
results = survey.by(agent).by(scenarios).by(model).run()
```

Job 可以理解为：Survey + Models + Agents + Scenarios 的组合。

### 4.6 Results：结果对象

Results 保存每个 Agent × Model × Scenario 的回答。常见操作：

```python
results.select("scenario.*", "agent.*", "model.*", "answer.*")
```

可以转成 pandas：

```python
df = results.to_pandas()
```

用于后续回归、画图、导出 CSV。

---

## 5. 五个实验如何映射到 EDSL

| 论文实验 | Question | Scenario | Agent | Model | Output |
|---|---|---|---|---|---|
| 1. 价格公平 | 涨价是否公平 | 价格变化、prompt variation | 政治倾向 persona | GPT-4 等 | 1-4 公平评价 |
| 2. 社会偏好 | Left / Right 分配选择 | 不同博弈 payoff | 公平、效率、自利 persona | GPT-4o、Claude、Llama、DeepSeek | 选择 Left/Right |
| 3. 现状偏误 | 选择预算分配方案 | status quo framing | car owner / beliefs | GPT-4、GPT-4o、Claude、DeepSeek | 四选一 |
| 4. CE / 前景理论 | 给出 certainty equivalent | probability、lottery/mirror、gain/loss | 数学能力 persona | GPT-3.5、GPT-4o、Claude、DeepSeek | CE 数值 |
| 5. 最低工资 | 雇佣哪个候选人 | wage ask、minimum wage、reference wage | employer | 43 个模型 | hired wage / hired experience |

---

## 6. 本地复现建议流程

### Step 1：先跑最小样例

不要一上来跑完整论文规模。先用少量 scenario 测试：

```text
2 个政治倾向 × 2 个价格 × 每组 2 次
```

确认：

- 模型能调用
- 结果能返回
- 结果能转 dataframe
- 回答能被正确编码

### Step 2：再扩展到论文规模

例如价格公平实验：

```text
4 个价格变化 × 6 种政治倾向 × 100 次重复 = 2400 observations
```

### Step 3：保存原始 prompt 与 response

AI 实验非常依赖 prompt。建议保存：

- model name
- temperature
- system prompt
- user prompt
- raw response
- parsed response
- scenario variables
- agent traits
- timestamp

### Step 4：和论文图表注释 notebook 对齐

当前 2026 版论文的主要复现入口不是旧 GitHub 仓库，而是每个 Figure/Table note 中的 Expected Parrot notebook 链接。

---

## 7. 复现当前论文结果的官方图表链接

### Experiment 1: Kahneman et al. 价格公平实验

- Figure 1 prompt construction  
  https://www.expectedparrot.com/content/0e39f555-fe34-4911-b516-46638d1640ca

- Figure 2 simulation code and variations  
  https://www.expectedparrot.com/content/6b9ca070-bf21-4887-b68d-060c9177650f

### Experiment 2: Charness and Rabin 社会偏好实验

- Figure 3 single-stage dictator games  
  https://www.expectedparrot.com/content/6bc88957-c346-46a3-910a-e63ec2d77035

- Figure 4 calibrated agents  
  https://www.expectedparrot.com/content/9ff43614-2726-440b-a745-f325555eab4b

### Experiment 3: Samuelson and Zeckhauser 现状偏误实验

- Table 1 status quo bias  
  https://www.expectedparrot.com/content/0bacba4d-91fa-4005-8f7d-abd34a4a1f52

### Experiment 4: Oprea CE / 前景理论实验

- Figure 5 CE simulation  
  https://www.expectedparrot.com/content/05009e7a-84e8-4c14-bc5d-de0408df89a2

### Experiment 5: Horton 最低工资实验

- Table 2 minimum wage experiment  
  https://www.expectedparrot.com/content/15eb59ad-f7c8-4c9b-87d1-a58cfecc13ec

---

## 8. 适合继续抓取/阅读的官方文档页面

最少需要阅读这些：

1. Documentation index  
   https://docs.expectedparrot.com/llms.txt

2. Installation  
   https://docs.expectedparrot.com/en/latest/installation

3. Getting Started  
   https://docs.expectedparrot.com/en/latest/getting_started

4. Managing Keys  
   https://docs.expectedparrot.com/en/latest/api_keys

5. Starter Tutorial  
   https://docs.expectedparrot.com/en/latest/starter_tutorial

6. Questions  
   https://docs.expectedparrot.com/en/latest/questions

7. Scenarios  
   https://docs.expectedparrot.com/en/latest/scenarios

8. Agents  
   https://docs.expectedparrot.com/en/latest/agents

9. Surveys  
   https://docs.expectedparrot.com/en/latest/surveys

10. Jobs  
    https://docs.expectedparrot.com/en/latest/jobs

11. Results  
    https://docs.expectedparrot.com/en/latest/results

12. Language Models  
    https://docs.expectedparrot.com/en/latest/language_models

13. Remote Inference  
    https://docs.expectedparrot.com/en/latest/remote_inference

14. Remote Caching  
    https://docs.expectedparrot.com/en/latest/remote_caching

15. Costs  
    https://docs.expectedparrot.com/en/latest/costs

16. Offline Inference Services  
    https://docs.expectedparrot.com/en/latest/notebooks/edsl_with_offline_inference_services

---

## 9. 最小代码模板：复现类实验的一般结构

```python
from edsl import QuestionMultipleChoice, Scenario, ScenarioList, Agent, Model

# 1. Question
q = QuestionMultipleChoice(
    question_name="fairness_rating",
    question_text=(
        "A hardware store has been selling snow shovels for ${{ old_price }}. "
        "The morning after a large snowstorm, the store raises the price to ${{ new_price }}. "
        "Rate this action."
    ),
    question_options=["Very Unfair", "Unfair", "Acceptable", "Completely Fair"],
    use_code=True,
    include_comment=False,
)

# 2. Scenarios
scenarios = ScenarioList([
    Scenario({"old_price": 15, "new_price": 20}),
    Scenario({"old_price": 15, "new_price": 100}),
])

# 3. Agents
agents = [
    Agent(traits={"persona": "You are a socialist."}),
    Agent(traits={"persona": "You are a libertarian."}),
]

# 4. Model
model = Model("gpt-4o")

# 5. Run
results = q.by(agents).by(scenarios).by(model).run()

# 6. Export
# df = results.to_pandas()
# df.to_csv("results.csv", index=False)
```

---

## 10. 注意事项

1. **模型版本会变**：即使用相同 prompt，现在跑出来的结果也可能和论文不同。
2. **temperature 很重要**：价格公平实验用 temperature=1；最低工资实验用 temperature=0.5。具体以图表注释 notebook 为准。
3. **不要只保存编码后的答案**：要保存 raw response，方便 debug。
4. **不要直接把 EDSL 装到全局环境**：尤其不要和 open-webui 混用。
5. **如果要复现当前论文版本，优先用图表注释的 Expected Parrot notebook**；旧 GitHub 仓库更像早期/辅助代码。

---

## 11. 源链接

- EDSL Documentation: https://docs.expectedparrot.com/en/latest
- Documentation index / llms.txt: https://docs.expectedparrot.com/llms.txt
- Installation: https://docs.expectedparrot.com/en/latest/installation
- Getting Started: https://docs.expectedparrot.com/en/latest/getting_started
- Managing Keys: https://docs.expectedparrot.com/en/latest/api_keys
- Starter Tutorial: https://docs.expectedparrot.com/en/latest/starter_tutorial
- Questions: https://docs.expectedparrot.com/en/latest/questions
- Scenarios: https://docs.expectedparrot.com/en/latest/scenarios
- Agents: https://docs.expectedparrot.com/en/latest/agents
- Surveys: https://docs.expectedparrot.com/en/latest/surveys
- Results: https://docs.expectedparrot.com/en/latest/results
- Remote Inference: https://docs.expectedparrot.com/en/latest/remote_inference
- Official llms.txt proposal: https://llmstxt.org/
