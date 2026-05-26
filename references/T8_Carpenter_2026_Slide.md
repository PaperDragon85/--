---
marp: true
theme: gaia
backgroundColor: white
color: black
math: latex
style: |
  /* 1. 修改正文默认字体大小 */
  section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
  }

  /* 2. 单独修改标题字体大小 */
  h1 {
    font-size: 65px;
  }
  h2 {

    font-size: 40px;
  }
  /* 3. 页眉样式设置 */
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
    font-size: 40px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
    }
</style>

# 中美政府债券的风险与回报

Carpenter J N, Lu F, Whitelaw R F. Government bond risk and return in the US and China[J]. Journal of Financial Economics, 2026, 176: 104224.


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

本文借鉴权益资产风险 - 收益领域的相关研究成果，提出一种全新的债券风险与风险溢价建模方法。该方法摒弃了传统模型为推导债券价格解析解而施加的严格约束条件。本文基于美国与中国两大市场，对债券主成分因子投资组合的波动率与夏普比率的联合动态特征展开参数估计，选取的预测变量涵盖收益率曲线相关指标，针对美国市场额外纳入波动率指数（VIX）。研究结果表明，利率风险的价格与数量之间存在复杂的时变关系，这一特征与现有文献的理论分析框架并不相符。而美国与中国市场之间呈现的显著差异，进一步印证了本文所提出的更具灵活性的建模方法具有应用必要性。

**研究方法：** 随机过程、无套利原理、主成分分析、广义矩估计、时间序列分析、无套利定价

---

<!--
header: '目录'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
    }
</style>

## 目录
<hr style="height: 4px; background-color: black; border: none;">

1.  引言
2.  债券回报的初步证据
3.  理论框架与估计方法
4.  美国国债实证结果
5.  中国国债实证结果
6.  结论
7.  参考文献

---
<!--
header: '1. 引言'
-->


<style scoped>
section {
    font-size: 32px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 1. 引言
<hr style="height: 4px; background-color: black; border: none;">

**现有研究的局限**
* **主流范式**：仿射期限结构模型 (Affine Term Structure Models)
* **核心矛盾**：为追求**封闭解 (closed-form solution)** 的数学便利
* **缺陷**：对风险价格与数量施加过强的线性限制，削弱了捕捉现实动态的能力

**本文提出的框架**
* **理论基础**：基于**无套利 (no-arbitrage)** 条件
* **机制分解**：风险溢价 = **风险数量** (条件波动率) $\times$ **风险价格** (条件夏普比率)
* **动态特征**：允许两者存在复杂且灵活的时变关系，不预设函数形式

---
<!--
header: '2. 债券回报的初步证据'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 2.1 美国国债的回报因子结构


<center>

![w:1000](https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Tab01-pca-%E4%BB%98%E9%B9%8F%E5%AE%87.png)

</center>


---
<!--
header: '2. 债券回报的初步证据'
-->

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 2.1 美国国债的回报因子结构
<hr style="height: 4px; background-color: black; border: none;">

**主成分分析 (PCA) 结果**
* **解释力度**：前两个因子合计解释超过 **98%** 的样本方差
* **因子1 (水平因子)**：所有期限 (2-30年) 载荷均为正且数值相近，移动整条曲线
* **因子2 (斜率因子)**：短期载荷为正，长期为负，改变曲线斜率

**因子定价与风险补偿**
* **夏普比率**：两个因子均为被市场定价的风险源 (SR分别为 0.47 和 0.58)
* **"押注久期" (Duration Bet) 现象解释**
    * 现象：短期债券夏普比率高于长期债券
    * 原因：非单一风险反常，而是对**斜率因子**不同方向风险暴露的补偿

---


<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 2.2 中国国债的回报因子结构
<hr style="height: 4px; background-color: black; border: none;">

**中美市场的结构共性**
* **相似性**：因子结构与美国高度一致，前两因子解释 **>96%** 方差
* **因子形态**：同样表现为清晰的"水平"因子和"斜率"因子
* **跨市场一致性**：尽管经济制度与开放度差异巨大，主权债风险结构具有普适性

**因子定价特征**
* **显著性**：两个因子在中国市场均有显著为正的夏普比率 (0.44 和 0.63)
* **结论**：水平和斜率因子是中美两国共同的重要定价风险源

---
<!--
header: '3. 理论框架与估计方法'
-->

<style scoped>
section {
    font-size: 28px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 3.1 无套利条件与基本环境
<hr style="height: 4px; background-color: black; border: none;">

**基本设定**
* 真实资产含息价格 $S_{i,t}$ 动态过程：
$$\frac{d S_{i,t}}{S_{i,t}} = \mu_{i,t} dt + \sigma_{i,t} dB_t \tag{1}$$
* $\mu_{i,t}$: 瞬时期望回报率
* $\sigma_{i,t}$: 波动率暴露向量

---
<style scoped>
section {
    font-size: 25px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

<br>

<hr style="height: 4px; background-color: black; border: none;">

**无套利核心推导**
* **自融资投资组合**：价值 $W_t$，分配向量 $\pi_t$
$$dW_t = (r_t W_t + \pi_t(\mu_t - r_t \mathbf{1})) dt + \pi_t \sigma_t dB_t \tag{2}$$
* **无套利原则**：局部无风险组合 ($\pi_t \sigma_t = 0$) 的回报必须等于无风险利率
* **风险的市场价格 (Market Price of Risk)**：存在向量 $\theta_t$ 满足
$$\mu_t - r_t \mathbf{1} = \sigma_t \theta_t \tag{3}$$

**资产定价基本方程**
* 任何资产的瞬时超额回报过程：
$$\frac{d S_{i,t}}{S_{i,t}} - r_t dt = \sigma_{i,t} \theta_t dt + \sigma_{i,t} dB_t \tag{4}$$

---

<style scoped>
section {
    font-size: 28px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 3.2 局部无风险通胀与名义价格
<hr style="height: 4px; background-color: black; border: none;">

**通胀与名义利率**
* **局部确定性通胀**：价格水平 $q_t$ 仅由预期通胀 $i_t$ 驱动
$$\frac{dq_t}{q_t} = i_t dt \tag{8}$$
* **名义无风险利率**：$r_t + i_t$

**名义资产定价方程**
* 名义价格 $P_{i,t} = q_t S_{i,t}$ 的超额回报过程：
$$\frac{d P_{i,t}}{P_{i,t}} - (r_t+i_t) dt = \sigma_{i,t} \theta_t dt + \sigma_{i,t} dB_t \tag{9}$$

---

<style scoped>
section {
    font-size: 28px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 3.3 债券因子与隐含零息债回报
<hr style="height: 4px; background-color: black; border: none;">

**因子动态分解**
* 因子 $j$ ($j=1,2$) 的超额回报过程：
$$dF_{j,t} = \sigma_{j,t} \theta_{j,t} dt + \sigma_{j,t} dB_{j,t} \tag{12}$$
* **风险数量 (Quantity of Risk)**：$\sigma_{j,t}$ (标量条件波动率)
* **风险价格 (Price of Risk)**：$\theta_{j,t}$ (标量条件夏普比率)
* **模型灵活性**：允许 $\sigma_{j,t}$ 和 $\theta_{j,t}$ 依赖广泛信息集 (容纳 Unspanned Stochastic Volatility)

---

<br>
<hr style="height: 4px; background-color: black; border: none;">

**零息债券定价**
* 期限为 $i$ 的债券超额回报是因子回报的线性组合：
$$\frac{dP_{i,t}}{P_{i,t}} - (r_t+i_t)dt = \beta_{i,1}dF_{1,t} + \beta_{i,2}dF_{2,t} \tag{13}$$
* $\beta_{i,j}$：主成分分析得到的因子载荷

---

<style scoped>
section {
    font-size: 26px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 3.4 离散实证模型设定
<hr style="height: 4px; background-color: black; border: none;">

**离散时间动态**
* 月度超额回报 $R_{j,t+1}$：
$$R_{j,t+1} = \sigma_{j,t}\theta_{j,t} + \sigma_{j,t}\epsilon_{j,t+1} \tag{14}$$

**参数线性设定**
* 假设风险数量与价格是预测变量 $X_t$ 的线性函数：
$$\sigma_{j,t} = X_t'\beta_j^\sigma \tag{15}$$
$$\theta_{j,t} = X_t'\beta_j^\theta \tag{16}$$

---
<br>
<hr style="height: 4px; background-color: black; border: none;">

**预测变量向量 $X_t$**
* **收益率曲线**：水平 (2Y)、斜率 (10Y-2Y)、曲率 (Butterfly)
* **宏观/市场变量**：
    * **VIX 指数** (仅美国)：捕捉波动率预期与风险厌恶
    * **滞后已实现波动率**：捕捉波动率聚集 (Volatility Clustering)
    * **ZLB 虚拟变量** (仅美国)：捕捉零利率下限时期的结构性变化

---

<style scoped>
section {
    font-size: 24px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 3.4 GMM 估计方程与检验
<hr style="height: 4px; background-color: black; border: none;">

**矩估计方程**
1. **回报方程** (加入检验截距项 $a_j$)：
$$R_{j,t+1} = a_j + (X_t'\beta_j^\theta)(X_t'\beta_j^\sigma) + u_{j,t+1} \tag{17}$$
2. **波动率方程** (利用正态分布性质)：
$$\sqrt{\pi/2}|u_{j,t+1}| = X_t'\beta_j^\sigma + v_{j,t+1} \tag{18}$$

**矩条件 (Moment Conditions)**
$$E\{[R_{j,t+1} - [a_j + (X_t\beta_j^\theta)(X_t\beta_j^\sigma)]]Z_t\} = 0 \tag{19}$$
$$E\{[\sqrt{\pi/2}|u_{j,t+1}| - X_t\beta_j^\sigma]X_t'\} = 0 \tag{20}$$
* $Z_t$: 工具变量矩阵 (含 $X_t$ 的平方项与交叉项)

---
<br>

<hr style="height: 4px; background-color: black; border: none;">

**关键假设检验**
* **J-test**：模型超额识别约束检验
* **无套利约束 ($H_{0,0}: a_j = 0$)**：检验风险溢价是否仅为风险报酬
* **Wald Tests**：检验波动率 ($H_{0,1}$) 和夏普比率 ($H_{0,2}$) 是否恒定。以波动率恒定检验为例：
$$
        H_{0,1}: \beta_{j,1}^\sigma = \beta_{j,2}^\sigma = \dots = \beta_{j,k}^\sigma = 0
        $$

* **ZLB 效应**：检验零利率时期参数 ($H_{0,3}, H_{0,4}$) 是否发生结构性变化。以波动率恒定检验为例：
$$
        H_{0,3}: \gamma_{j,1}^\sigma = \gamma_{j,2}^\sigma = \dots = \gamma_{j,k}^\sigma = 0
        $$
---

<!--
header: '4. 美国实证结果'
-->

<style scoped>
section {
    font-size: 24px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 4.1 因子动态的 GMM 估计 (基准模型)
<hr style="height: 4px; background-color: black; border: none;">

<div style="display: flex; gap: 20px;">
<div style="flex: 1;">

![w:550](https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Tab03-noZLB-%E4%BB%98%E9%B9%8F%E5%AE%87.png)

</div>
<div style="flex: 1;">



**无套利约束成立**
* 截距项 $a_1, a_2$ 统计上不显著 (设定 1a/2a)
* 支持"风险溢价仅为风险报酬"理论

**风险动态显著时变**
* **拒绝**波动率恒定假设 ($H_{0,1}$)
* **拒绝**夏普比率恒定假设 ($H_{0,2}$)

* **因子 1 (水平)驱动因素**：
    * 波动率：Level(+), Slope(+), VIX(+)
    * 夏普比率：Level(+), Slope(+)
* **因子 2 (斜率)驱动因素**：
    * 波动率：Curvature(-), VIX(+)
    * 夏普比率：Level(+), VIX(+)

</div>
</div>

---

<style scoped>
section {
    font-size: 26px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 4.2 零利率下限 (ZLB) 的影响
<hr style="height: 4px; background-color: black; border: none;">

<div style="display: flex; gap: 20px;">
<div style="flex: 1;">

![w:550](https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Tab04-ZLB-%E4%BB%98%E9%B9%8F%E5%AE%87.png)

</div>
<div style="flex: 1;">

**具体变化特征**
* **因子 1**：在 ZLB 时期，夏普比率与**斜率 (Slope)** 的正相关性显著增强
* **因子 2**：
    * **Level 效应反转**：利率水平对波动率和夏普比率的影响由正转负
    * **VIX 失效**：VIX 对波动率的正向传导被显著削弱

**启示**
* 非常规货币政策改变了风险定价机制，单一模型参数难以涵盖所有时期

</div>
</div>

---

<style scoped>
section {
    font-size: 26px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 4.3 风险价格与数量的动态关系：脱钩
<hr style="height: 4px; background-color: black; border: none;">

<div style="display: flex; justify-content: space-around;">
<img src="https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Fig03-A-%E4%BB%98%E9%B9%8F%E5%AE%87.png" width="45%">
<img src="https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Fig03-B-%E4%BB%98%E9%B9%8F%E5%AE%87.png" width="45%">
</div>

<center>
图 3：拟合的因子波动率 (虚线) 与夏普比率 (实线)（左：因子 1；右：因子 2）

</center>

<br>

<div style="display: flex; gap: 80px;">
  <div style="flex: 1;">
    <strong>非 ZLB 时期：强正相关</strong><br>
    • 风险价格 (Price) 与风险数量 (Quantity) 高度同步<br>
    • 因子 1 相关性高达 <strong>93%</strong>，支持仿射模型的线性假设
  </div>
  <div style="flex: 1;">
    <strong>ZLB 时期：显著脱钩</strong><br>
    • 相关性大幅下降 (因子 1 降至 56%)<br>
    • 风险与回报的传统权衡关系被打破
  </div>
</div>

---

<style scoped>
section {
    font-size: 30px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 4.4 债券层面的风险分解 (2年期与10年期)
<hr style="height: 4px; background-color: black; border: none;">

<div style="display: flex; gap: 10px;">
<div style="width: 33%;">
<img src="https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Fig05-A-%E4%BB%98%E9%B9%8F%E5%AE%87.png" width="100%">
<center>Panel A: 波动率</center>
</div>
<div style="width: 33%;">
<img src="https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Fig05-B-%E4%BB%98%E9%B9%8F%E5%AE%87.png" width="100%">
<center>Panel B: 夏普比率</center>
</div>
<div style="width: 33%;">
<img src="https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Fig05-C-%E4%BB%98%E9%B9%8F%E5%AE%87.png" width="100%">
<center>Panel C: 风险溢价</center>
</div>
</div>

**结论**
* **周期性**：风险溢价呈现明显的逆周期特征 (衰退期上升)
* **危机驱动源 (2008)**：风险溢价的飙升是 **夏普比率 (价格)** 和 **波动率 (数量)** 共同上升的结果，忽略任一维度都会误判
* **ZLB 影响**：非常规政策时期，长期债券的夏普比率波动加剧

---

<style scoped>
section {
    font-size: 26px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 4.5 稳健性检验与 $R^2$ 差异解释
<hr style="height: 4px; background-color: black; border: none;">

1. **稳健性检验**
* **GARCH 模型替代**：使用 GARCH(1,1)-M 替代随机波动率模型，结果高度一致
* **排除 VIX 变量**：虽然 VIX 对美国市场拟合至关重要，但排除后其余变量 (Level, Slope) 的显著性模式依然稳健

2. **月度 vs 年度 $R^2$ 的统计解释**
* **现象**：本文月度 $R^2$ (~4%) 远低于文献常见的年度 $R^2$ (~30%)
* **原因分析 (表 5)**：
    * 波动率具有极高持续性 (自相关系数 > 0.9)
    * 使用**重叠 (Overlapping)** 年度数据会机械地放大 $R^2$
* **结论**：低月度 $R^2$ 并非模型缺陷，而是避免了统计假象，结果在经济意义上与高 $R^2$ 文献一致

---
<br>
<hr style="height: 4px; background-color: black; border: none;">

为了清晰地展示这一点，作者进行了一个简单的两阶段OLS回归分析，结果见表5。更换为年度数据后，$R^2$ 由4.32%显著提升至29.5%。


<center>

![w:500](https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Tab05-robust-%E4%BB%98%E9%B9%8F%E5%AE%87.png)

</center>

---
<!--
header: '5. 中国实证结果'
-->

<style scoped>
section {
    font-size: 25px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 5.1 中国国债因子的 GMM 估计
<hr style="height: 4px; background-color: black; border: none;">

<div style="display: flex; gap: 20px;">
<div style="flex: 1;">


![w:600](https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Tab06-china-%E4%BB%98%E9%B9%8F%E5%AE%87.png)

</div>
<div style="flex: 1;">

**无套利与时变性**
* 施加无套利约束 ($a=0$) 后，Wald 检验**拒绝**了波动率和夏普比率恒定的原假设
* 结论：中国国债风险溢价也是作为风险的补偿，且风险数量与价格均显著时变

**与美国市场的异同**
* **相似点**：预测变量的系数符号大多与美国市场一致
* **关键差异 (曲率)**：
    * **美国**：曲率不显著
    * **中国**：曲率是因子 1 波动率方程中**最显著**的预测变量

</div>
</div>

---

<style scoped>
section {
    font-size: 24px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 5.2 风险价格与数量的动态关系：负相关
<hr style="height: 4px; background-color: black; border: none;">

<div style="display: flex; justify-content: space-around;">
<img src="https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Fig07-A-%E4%BB%98%E9%B9%8F%E5%AE%87.png" width="45%">
<img src="https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Fig07-B-%E4%BB%98%E9%B9%8F%E5%AE%87.png" width="45%">
</div>

**图 7：中国国债因子动态 (虚线：波动率 / 实线：夏普比率)(左因子1，右因子2)**


* **现象**：整体呈现显著的**负相关** (因子 1 为 -27%，因子 2 为 -56%)
* **驱动因素**：两次重大的政府干预 (2009 刺激计划 & 2015 救市)
    * **政策宽松** $\rightarrow$ 稳定预期 $\rightarrow$ **波动率 (数量) 下降**
    * **危机状态** $\rightarrow$ 避险情绪 $\rightarrow$ **夏普比率 (价格) 上升**

**启示：** 风险价格与数量的正相关性并非普遍规律，挑战了传统仿射模型的普适性

---

<style scoped>
section {
    font-size: 26px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 5.3 债券层面的风险分解 (2年期与10年期)
<hr style="height: 4px; background-color: black; border: none;">

<div style="display: flex; gap: 10px;">
<div style="width: 33%;">
<img src="https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Fig08-A-%E4%BB%98%E9%B9%8F%E5%AE%87.png" width="100%">
<center>Panel A: 波动率</center>
</div>
<div style="width: 33%;">
<img src="https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Fig08-B-%E4%BB%98%E9%B9%8F%E5%AE%87.png" width="100%">
<center>Panel B: 夏普比率</center>
</div>
<div style="width: 33%;">
<img src="https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/Carpenter-2026-Fig08-C-%E4%BB%98%E9%B9%8F%E5%AE%87.png" width="100%">
<center>Panel C: 风险溢价</center>
</div>
</div>

**分解结果分析**
* **波动率 (Panel A)**：随时间推移呈现下降趋势，反映市场逐渐成熟或政策管控
* **夏普比率 (Panel B)**：无长期趋势，存在显著的时间变化；短期债券的高夏普比率主要集中在样本后半段
* **风险溢价 (Panel C)**：
    * 后金融危机时期：长期溢价远高于短期
    * 近年趋势：随着短债夏普比率上升，长短期溢价差距缩小

---

<style scoped>
section {
    font-size: 25px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 6.1 核心发现
<hr style="height: 4px; background-color: black; border: none;">

**风险结构的共性**
* **跨市场一致性**：尽管制度迥异，中美政府债券市场均由"水平"和"斜率"两个主成分因子驱动
* **基本特征**：双因子结构可能是主权债券市场的普遍规律

**风险与回报关系的复杂性**
* **非固定关系**：风险价格 (夏普比率) 与风险数量 (波动率) 的关系并非一成不变
* **市场差异**：
    * **美国**：大部分时间呈强**正相关**
    * **中国**：整体呈显著**负相关**

**货币政策的调节作用**
* **脱钩 (Decoupling) 现象**：在非常规政策环境下 (美国 ZLB、中国强力干预)，风险价格与数量的传统相关性被打破甚至逆转

---

<style scoped>
section {
    font-size: 28px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 6.2 理论与实践意义
<hr style="height: 4px; background-color: black; border: none;">

**对理论的挑战**
* **模型普适性**：中美市场的差异证据，挑战了隐含固定风险价格/数量关系的传统期限结构模型
* **发展方向**：未来理论需构建能容纳这种复杂、时变关系的更灵活模型

**对实践的启示**
* **风险识别**：将风险溢价视为单一指标是危险的
* **分解的重要性**：识别风险溢价是由**风险数量 (波动率)** 驱动还是由**风险价格 (夏普比率)** 驱动，对资产配置和投资策略至关重要

---

<style scoped>
section {
    font-size: 24px;
    font-family: 'Microsoft YaHei', 'SimHei', sans-serif;
}
</style>

## 7. 参考文献
<hr style="height: 4px; background-color: black; border: none;">

* **Carpenter, J. N., Lu, F., & Whitelaw, R. F. (2026).** Government bond risk and return in the US and China. *Journal of Financial Economics, 176*, 104224.
* **Adrian, T., Crump, R. K., & Moench, E. (2013).** Pricing the term structure with linear regressions. *Journal of Financial Economics, 110*(1), 110-138.
* **Cochrane, J. H., & Piazzesi, M. (2005).** Bond risk premia. *American Economic Review, 95*(1), 138-160.
* **Duffee, G. R. (2002).** Term premia and interest rate forecasts in affine models. *The Journal of Finance, 57*(1), 405-443.
* **Litterman, R., & Scheinkman, J. (1991).** Common factors affecting bond returns. *The Journal of Fixed Income, 1*(1), 54-61.
* **Boudoukh, J., Richardson, M., & Whitelaw, R. F. (2008).** The myth of long-horizon predictability. *The Review of Financial Studies, 21*(4), 1577-1605.


