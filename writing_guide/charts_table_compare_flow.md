# 图表数据报告模板 — 表格 · 对比图 · 流程图/框图

> 用于 Section VII 数据报告写作备考
> 结构参考：Source → Summary claim → Highlighted data → Interpretation → Comment
> 时态规则参考 SN-6.3.1，委婉策略参考 SN-6.3.2

---

## Table（表格）

---

### 模板 1: Performance comparison table（性能对比表）

> 来源: D6-para2 — "Table 1 summarizes the comparison with existing designs."（电子工程论文真实案例）
> 对应题目: 类似样题 VII 表格变体 — 对比不同配置/方案的性能参数
> 适用场景: 展示本研究方案与已有方案的性能指标对比，用数字说话

**段落结构**:

| 段落 | 功能 | 内容要点 |
|------|------|----------|
| 1 | Source + Summary | 表格位置 + 总体对比结论 |
| 2 | Highlighted data | 本研究方案表现最好的指标及具体数值 |
| 3 | Interpretation | 性能优势/劣势的原因推测 |
| 4 | Comment | 方法创新点的客观评价 |

**模板句**:

1. "Table X summarizes the comparison between _____ and _____ in terms of _____."
2. "As can be seen from the table, the proposed _____ achieves _____ compared to _____."
3. "Specifically, _____ improved from _____ to _____, representing _____."
4. "This enhancement may be attributed to _____."
5. "However, _____ showed _____ performance, which _____."
6. "Despite these limitations, the results suggest that _____."

**完整示例** (~180 words):

Table 1 summarizes the comparison between the proposed dual-band bandpass filter and three existing designs in terms of key performance metrics. As can be seen from the table, the proposed design achieves the best overall performance across most parameters compared to the reference designs in [12]–[14]. Specifically, the insertion loss improved from 2.1 dB in the best existing design to 1.2 dB in the proposed filter, representing a 43% reduction. The return loss also improved, reaching −28 dB compared to −18 dB in the conventional design. This enhancement may be attributed to the novel stepped-impedance stub configuration, which introduces additional resonant modes while maintaining compact size. However, the proposed design showed slightly larger footprint (12.4 mm × 8.6 mm) compared to the smallest reference (11.2 mm × 6.8 mm), which may limit its use in extremely space-constrained applications. Despite these limitations, the results suggest that the proposed filter offers a favorable trade-off between electrical performance and physical size, making it a strong candidate for 5G communication systems. (182 words)

---

### 模板 2: Statistical summary table（统计汇总表 — 调查结果）

> 来源: 模拟，基于 SN-6.1.2 数据报告四核心要素
> 对应题目: Discussion 6 式比较 — 对比本发明与现有方案的参数差异
> 适用场景: 展示问卷调查 / 实验数据的统计汇总（均值、标准差、范围等）

**段落结构**:

| 段落 | 功能 | 内容要点 |
|------|------|----------|
| 1 | Source + Summary | 数据来源 + 整体发现 |
| 2 | Highlighted data | 最高/最低数值及其含义 |
| 3 | Interpretation | 统计结果的置信度或意义 |
| 4 | Comment | 样本局限或未来方向 |

**模板句**:

1. "Table X presents the _____ from the _____ conducted in _____."
2. "A total of _____ respondents _____."
3. "Among all _____, _____ received the highest _____ with _____."
4. "In comparison, _____ scored the lowest at _____."
5. "The results indicate that _____ may be _____."
6. "While the _____ provides useful insight, the relatively _____ should be acknowledged."

**完整示例** (~180 words):

Table 2 presents the survey results from a study on remote work productivity conducted among 350 engineering professionals in China in 2024. A total of 312 respondents completed the full questionnaire, yielding an 89% response rate. Among all productivity factors measured, "flexible scheduling" received the highest mean satisfaction score of 4.52 out of 5.00, with a standard deviation of 0.48, suggesting strong consensus. In comparison, "team collaboration efficiency" scored the lowest at 3.21, with a wider standard deviation of 0.87, indicating more varied experiences across respondents. The results indicate that while individual productivity may be well supported by remote work arrangements, collaborative tasks remain a challenge for many teams. Interestingly, respondents with more than five years of professional experience reported significantly higher collaboration scores than junior staff, suggesting that experience may play a role in adapting to virtual teamwork. While the sample size provides useful insight, the relatively narrow demographic range — predominantly from the IT sector — should be acknowledged as a limitation. (183 words)

---

## Comparison Chart（对比图）

---

### 模板 1: Two-group comparison（两组对比 — 价格上涨 vs 下跌）

> 来源: A6-L20-L26 — 美国消费品 1997–2022 年价格变化（教育与医疗费用上涨 vs 电子产品下跌）
> 对应题目: Assignment 6 — 美国消费品1997-2022年价格变化对比图

![Assignment 6 价格变化图](_attachments/_chart_a6.png)
> *（原图，来自 Assignment 6 作业）*
> 适用场景: 展示两组截然不同的趋势，强调"分离"或"两极分化"

**段落结构**:

| 段落 | 功能 | 内容要点 |
|------|------|----------|
| 1 | Source + Summary | 数据来源 + 两组分化趋势总述 |
| 2 | Highlighted data | 涨幅最大组 vs 跌幅最大组的具体数字 |
| 3 | Interpretation | 分化的经济/技术原因分析 |
| 4 | Comment | 对消费者或政策的影响 |

**模板句**:

1. "Figure X compares _____ between _____ over the period _____."
2. "Published by _____, the data reveals a striking _____ between _____ and _____."
3. "On the one hand, _____ increased by _____, with _____ rising the most at _____."
4. "On the other hand, _____ saw a dramatic _____, with _____ falling by _____."
5. "This divergence is likely explained by _____."
6. "These contrasting trends highlight _____."

**完整示例** (~180 words):

Figure 8 compares price changes of consumer goods and services in the United States from 1997 to 2022, based on data from the Bureau of Labor Statistics (BLS) published by Our World in Data. The data reveals a striking divergence between services and technology products over this 25-year period. On the one hand, college tuition and medical care increased substantially, with tuition rising the most at approximately 200% and medical care costs climbing by about 160%. Household energy and food prices also rose, though at a more moderate pace. On the other hand, technology products saw a dramatic decline, with television prices falling by nearly 95% and computer software dropping by around 80%. This divergence is likely explained by fundamental differences in the nature of these categories: services such as education and healthcare are labor-intensive and thus sensitive to wage inflation, whereas electronics benefit from continuous technological advancement and cheaper global manufacturing. These contrasting trends highlight the widening gap between service-sector inflation and technology-driven deflation — a pattern that has profound implications for household purchasing power and economic policy. (183 words)

---

### 模板 2: Before/after comparison（前后对比 — 政策影响）

> 来源: 模拟，参考 A6 对比思路 + D6 比较语言
> 对应题目: 样题 VII 双图变体 — 两组数据在同一时期的走势对比

![北京PM2.5政策前后对比折线图](_attachments/_chart_line_pm25.png)
> *（纯模拟图，数据虚构）*
> 适用场景: 展示某个干预/政策/实验前后的数据变化

**段落结构**:

| 段落 | 功能 | 内容要点 |
|------|------|----------|
| 1 | Source + Summary | 干预前后的对比 + 总体变化 |
| 2 | Highlighted data | 关键指标的前后数值差异 |
| 3 | Interpretation | 变化与干预的因果关系 |
| 4 | Comment | 其他因素或政策建议 |

**模板句**:

1. "Figure X compares _____ before and after _____ was _____ in _____."
2. "A noticeable _____ can be observed across _____."
3. "Before _____, _____ stood at _____. After _____, this figure _____ to _____."
4. "Similarly, _____ _____ from _____ to _____."
5. "This change is likely attributable to _____."
6. "While the immediate _____ appears encouraging, _____ should also be considered."

**完整示例** (~180 words):

Figure 9 compares the ambient PM2.5 concentration levels in Beijing before and after the implementation of the "Clean Air Action Plan" from 2013 to 2017. A noticeable improvement can be observed across all monitoring stations during this period. Before the policy took effect, the annual average PM2.5 concentration stood at 89.5 µg/m³ in 2013. After the implementation, this figure dropped to 58.0 µg/m³ by 2017 — a reduction of roughly 35%. Similarly, the number of severely polluted days (PM2.5 > 250 µg/m³) fell from 58 days in 2013 to 23 days in 2017, representing a 60% decrease. This change is likely attributable to a combination of measures, including the replacement of coal-fired boilers with natural gas, stricter vehicle emission standards, and the relocation of heavy industries outside the city. While the immediate improvement appears encouraging, the 58 µg/m³ level still exceeds the World Health Organization's recommended annual guideline of 10 µg/m³ by a substantial margin. Long-term structural changes in the regional energy system should therefore be pursued to sustain and deepen these gains. (183 words)

---

## Flow / Block Diagram（流程图/框图）

---

### 模板 1: System block diagram（系统框图 — 滤波器设计）

> 来源: D4-para3 — "The filter consists of three coupled-line sections..."（微带带通滤波器真实描述）
> 对应题目: Discussion 4 — 微带滤波器系统框图说明

![微带滤波器系统框图](_attachments/_chart_filter_diagram.png)
> *（纯模拟图，基于 Discussion 4 描述绘制）*
> 适用场景: 描述系统架构、信号流或模块间的连接关系

**段落结构**:

| 段落 | 功能 | 内容要点 |
|------|------|----------|
| 1 | Source + Summary | 图表位置 + 系统整体功能 |
| 2 | Highlighted data | 关键模块名称及其作用 |
| 3 | Interpretation | 模块间如何协作实现功能 |
| 4 | Comment | 设计选择的意义或创新点 |

**模板句**:

1. "Figure X presents the block diagram of a _____ designed for _____."
2. "As shown in the diagram, the system consists of _____ main _____."
3. "The _____ is responsible for _____, while the _____ handles _____."
4. "Signal flows from _____ through _____ to _____, where _____."
5. "The _____ between _____ enables _____."
6. "This architecture was chosen because _____."

**完整示例** (~180 words):

Figure 10 presents the block diagram of a microstrip bandpass filter designed for 5G NR n78 band (3.3–3.8 GHz) applications, as described in Discussion 4. As shown in the diagram, the filter consists of three main coupled-line sections fabricated on a Rogers RO4003C substrate with a dielectric constant of 3.55 and a thickness of 0.813 mm. The input port is responsible for receiving the RF signal from the antenna, while the output port delivers the filtered signal to the subsequent low-noise amplifier stage. Signal flows from the input through the first coupled-line resonator to the second, and then to the third resonator, where the desired passband is shaped through electromagnetic coupling. The precise gap spacing between adjacent microstrip lines determines the coupling coefficient, which in turn controls the bandwidth of the filter. This architecture was chosen because it provides a favorable balance between insertion loss and out-of-band rejection without requiring complex fabrication processes. The measured results confirm a center frequency of 3.55 GHz, a 3-dB bandwidth of 500 MHz, and an insertion loss of less than 1.5 dB. (185 words)

---

### 模板 2: Process workflow（工艺流程 — 天线制作）

> 来源: A5-Text A：微带贴片天线制作六步流程（光刻 → 蚀刻 → 焊接 → 测试）
> 对应题目: 类似样题 VII 变体 — 制造工艺流程图数据报告

![天线制作工艺流程图](_attachments/_chart_flow_antenna.png)
> *（纯模拟图，基于 Assignment 5 流程描述绘制）*
> 适用场景: 描述实验步骤或制造工艺中前后衔接的操作序列

**段落结构**:

| 段落 | 功能 | 内容要点 |
|------|------|----------|
| 1 | Source + Summary | 流程图标题 + 流程总体目的 |
| 2 | Highlighted data | 关键步骤的名称和顺序 |
| 3 | Interpretation | 关键步骤的技术原理 |
| 4 | Comment | 流程的特殊考虑或优化方向 |

**模板句**:

1. "Figure X illustrates the step-by-step procedure for _____."
2. "The workflow comprises _____ main stages: _____."
3. "First, _____ is _____. Next, _____."
4. "In the _____ step, _____, which is critical because _____."
5. "Finally, _____."
6. "The entire process takes approximately _____, and the final _____ is _____."

**完整示例** (~180 words):

Figure 11 illustrates the step-by-step procedure for fabricating and testing a microstrip patch antenna operating at 2.4 GHz, as described in Assignment 5. The workflow comprises six main stages: substrate preparation, patch design, photolithographic printing, wet etching, SMA connector soldering, and performance testing. First, the FR4 substrate is cut to 60 mm × 60 mm with a dielectric constant of 4.4 and a thickness of 1.6 mm. Next, the patch dimensions are calculated using the transmission line model — approximately 28.6 mm × 37.5 mm for 2.4 GHz operation. In the photolithography step, the copper-clad board is printed with the patch pattern, which is critical because the precision of this step directly determines the resonance frequency accuracy. The board is then etched in ferric chloride solution for 15–20 minutes until the unwanted copper dissolves. Finally, an SMA connector is soldered to the feed point and the return loss (S11) is measured using a vector network analyzer. The entire process takes approximately two hours, and the final antenna typically achieves a resonance frequency close to 2.4 GHz with a return loss better than −25 dB, confirming successful fabrication. (195 words)

---

> **时态提示** (SN-6.3.1):
> - 引用图表/流程图使用一般现在时："Figure X shows/illustrates/presents"
> - 描述系统设计特征使用一般现在时："the filter consists of... / the antenna operates at..."
> - 描述过去的实验步骤使用一般过去时："the board was etched... / the resonance frequency was measured..."
>
> **委婉策略** (SN-6.3.2):
> - 因果推理时用 `likely`, `may be attributed to`, `appears to`, `suggests that`
> - 比较时用 `slightly`, `somewhat`, `marginally` 弱化绝对判断
> - 概括时用 `tends to`, `typically`, `in most cases`
>
> **引用方式参考** (SN-6.1.2): 引用他人数据时简短（来源+关键数字）；描述自己数据时使用 Swales & Feak 四要素结构。
