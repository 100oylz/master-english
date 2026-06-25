# 原理描述模板 Description Templates

> 来源: Assignment 5 Text B (undergraduate textbook), Discussion 5, SN-5.2, YT-Unit 5
> 核心特征: 一般现在时 (present tense) | 被动语态 (passive voice) | 无生命主语 (inanimate subject) | 技术术语

---

## Template 1: Textbook Explanation Style — 教材解释型

**来源**: A5 Text B (微带贴片天线原理) + SN-5.2 (barometer example) + D5
> 对应题目: Unit 5 Test Q1/Q2/Q5 原理描述文体+Assignment 5 Text B

### 结构: What → Why → How (general present tense, no personal pronouns)

### 完整范例 (≈150 words)

**Microstrip Patch Antenna: Principles and Operation**

A microstrip patch antenna consists of a metallic patch printed on a dielectric substrate with a ground plane on the opposite side. It is one of the most widely used antenna types in modern wireless communication systems due to its low profile, light weight, and ease of fabrication.

The patch operates as a resonant cavity. When the antenna is fed by a microstrip transmission line or a coaxial probe, electromagnetic energy is coupled into the patch, and radiation occurs from the fringing fields that form at the edges of the patch structure. The resonance frequency is determined primarily by the patch dimensions, the dielectric constant of the substrate, and the substrate thickness.

In a typical design for 2.4 GHz operation using FR4 substrate (εr = 4.4, thickness = 1.6 mm), the patch length is approximately half the guided wavelength. The impedance match is achieved by optimizing the feed point location along the patch edge.

### 语言特征对照

| 特征 | 说明 | 模板中例句 |
|------|------|-----------|
| 一般现在时 | 描述通用原理，非特指某次操作 | "consists of", "operates", "is determined" |
| 被动语态 | 动作主体消失，过程成为焦点 | "is fed", "is coupled", "is determined" |
| 无生命主语 | 事物做主语，而非人 | "The patch operates…" "Radiation occurs…" |
| 技术术语 | 领域精确术语 | "dielectric substrate", "fringing fields", "resonant cavity" |
| 无个人代词 | 不出现 I/we/you | 全篇无第一/第二人称 |

**典型题型**: YT-Unit 5 Q1/Q7 — 一般现在时被动 → General description (B) / Course book (D)

---

## Template 2: System Principle Explanation — 系统原理解释型

**来源**: D5 (IMRaD + 5 language features) + SN-5.2
> 对应题目: Unit 5 Test Q5 — 解释性原理描述

### 结构: Problem → Principle → Mechanism → Outcome

### 完整范例 (≈150 words)

**How a Vector Network Analyzer Measures Antenna Performance**

Accurate measurement of antenna return loss is essential for verifying antenna performance in wireless communication systems. The vector network analyzer (VNA) provides a reliable solution for this task.

The working principle is based on swept-frequency measurement. A VNA generates an incident signal across a specified frequency range and compares it with the reflected signal from the device under test. The ratio of the reflected power to the incident power is expressed as the scattering parameter S11, also known as the return loss.

During measurement, the antenna is connected to one port of the VNA through a calibrated coaxial cable. The VNA sweeps across the frequency band of interest, and the S11 magnitude is recorded at each frequency point. The frequency at which S11 reaches its minimum value indicates the antenna's resonance frequency.

A well-designed antenna typically exhibits an S11 below −10 dB at the target frequency, meaning more than 90% of the input power is radiated rather than reflected.

### 结构说明

| 结构块 | 作用 | 语言要点 |
|--------|------|----------|
| Problem | 说明背景问题或需求 | present tense, "is essential for…" |
| Principle | 解释工作原理 | passive voice, technical terms |
| Mechanism | 描述具体工作流程 | sequential connectors (during, at which) |
| Outcome | 给出结果标准或预期值 | numerical specifications, comparison |

### D5 五种语言特征对照

| # | 特征 (from D5) | 说明 | 本模板示例 |
|---|----------------|------|-----------|
| 1 | Past tense + passive voice | 客观叙述，焦点在过程 | (描述型用现在时；叙述型见 narration 模板) |
| 2 | Sequential connectors | 引导读者按顺序理解 | "During measurement…" "at each frequency point" |
| 3 | Precise technical vocabulary | 精确术语保证准确性 | "vector network analyzer", "S11", "scattering parameter" |
| 4 | Numerical specifications | 具体数据替代模糊描述 | "below −10 dB", "more than 90%" |
| 5 | Justification statements | 解释方法选择的理由 | "is essential for verifying…" "provides a reliable solution" |
