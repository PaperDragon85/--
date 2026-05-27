三、论文报告基本要求

1. 使用 AI 工具制作 PPT；
2. 使用 AI 对论文进行整理与总结；
3. 如论文有公开数据或获取难度较低，需完成一个简单复现 demo。无需做到所有表格 100% 复现，可重点展示核心方法实现过程或复现论文中的关键结果（也欢迎在此基础上进行适当拓展）。

四、报告内容与形式补充说明

1.报告需注重对论文研究问题、核心机制与细节的理解，如有不清楚的问题，请及时向对接的博士生请教。
2.若完整 demo 实现难度较大或时间不足，请提前说明，并可考虑：分享在论文复现或分析过程中使用 AI 的经验与方法。



edsl教程
https://docs.expectedparrot.com/en/latest


模型api
https://docs.expectedparrot.com/en/latest/language_models.html


## 并发数
set EDSL_MAX_CONCURRENT_TASKS=20

## experiments

- experiments/1_Kahneman et al.ipynb

场景：4 个价格 × 6 个政治立场 = 24 次

- experiments/1.1_the alternative versions of Kahneman et al.ipynb

这个 notebook 有 5 段会调模型：

Translation 生成结果：4 × 6 × 2 languages × 4 questions = 192 次
Alternative phrasings 先生成 2 个替代题干：1 次
Alternative phrasings 正式跑：4 × 6 × 2 questions = 48 次
Adversarial phrasings 先生成 2 个对抗题干：1 次
Adversarial phrasings 正式跑：4 × 6 × 2 questions = 48 次
合计：290 次

- experiments/2_Charness and Rabin.ipynb

6 个 scenarios × 4 个 agents × 1 个 question = 24 次
experiments/2.2_two-stage games Charness and Rabin.ipynb

当前我保留了两段运行：

deepseek mixture agents：6 scenarios × 100 sampled agents × 2 questions = 1200 次
baseline agent：6 scenarios × 1 baseline agent × 2 questions = 12 次
合计：1212 次

- experiments/3_Samuelson and Zeckhauser.ipynb

agents: 12 个 views + 2 个 car ownership = 14 个
scenarios: 4 个
1 个 question
合计：14 × 4 = 56 次

- experiments/4_Oprea.ipynb

agents: 4 个
scenarios: 5 个 box counts
survey 里 4 个 numerical questions
合计：4 × 5 × 4 = 80 次

- experiments/5_Horton.ipynb

scenarios: 2 min_wages × 6 pay1_levels × 2 reference_wages = 24 次
1 个 question
合计：24 次
总计如果你把这 7 个 notebook 的 demo 都按当前版本完整跑一遍：

24 + 290 + 24 + 1212 + 56 + 80 + 24 = 1710 次模型调用
