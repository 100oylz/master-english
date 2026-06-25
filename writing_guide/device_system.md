# 复杂系统描述 — System & Device Description

> **适用场景**：学术设备描述、复杂系统报告、工程文档写作
>
> **来源**：D4, SN-4.2

---

## Template 1: 技术设备/系统（滤波器型）

> 来源：D4 (Microstrip Bandpass Filter)
> 对应题目: Discussion 4 — 微带滤波器系统描述

### 核心框架：四部分结构

| 部分 | 内容 | 范例问题 |
|------|------|----------|
| **Purpose** | 系统用途 + 应用场景 | 这个系统/设备用于什么？在什么场景下使用？ |
| **Structure** | 整体结构 + 主要部件 + 材料 | 由什么构成？部件如何连接？使用什么材料？ |
| **Operating Principle** | 工作原理 + 物理/化学机制 | 各部件如何协同工作？基于什么原理？ |
| **Performance Evaluation** | 性能数据 + 指标 + 评价 | 测得什么结果？是否达到设计目标？ |

### 语言特征

| 特征 | 说明 | 范例 |
|------|------|------|
| **被动语态** (Passive voice) | 强调动作的承受者而非执行者 | "The filter is designed for..." |
| **一般现在时** (Present tense) | 描述固有属性和一般规律 | "The filter operates on..." |
| **精确术语** (Precise terminology) | 使用行业标准术语 | "quarter-wave impedance transformers" |
| **数值规格** (Numerical specs) | 提供具体量化的性能指标 | "insertion loss of less than 1.5 dB" |
| **客观语气** (Objective tone) | 避免主观评价，让数据说话 | "The measured results show..." |

### 完整范文：Microstrip Bandpass Filter（约 230 词）

**A Microstrip Bandpass Filter for 5G Applications**

**Purpose.** The proposed microstrip bandpass filter is designed for 5G NR n78 band applications, covering a frequency range of 3.3 to 3.8 GHz. Its primary function is to selectively pass signals within this frequency band while attenuating signals outside the band, thereby reducing interference in wireless communication systems.

**Structure.** The filter consists of three coupled-line sections fabricated on a Rogers RO4003C substrate with a dielectric constant of 3.55 and a thickness of 0.813 mm. The input and output ports are matched to 50 ohms through quarter-wave impedance transformers. The overall dimensions of the filter are approximately 25 mm by 15 mm, making it suitable for compact 5G devices. The conductive traces are made of copper with a thickness of 35 μm, deposited using standard photolithography techniques.

**Operating Principle.** The filter operates on the principle of electromagnetic coupling between adjacent microstrip lines. When a radio-frequency signal is applied to the input port, the energy is coupled across the gaps between the line sections. The coupling coefficient is controlled by the gap spacing between the lines, while the resonant frequency is determined by the physical length of each microstrip section. Only signals within the designed passband are transmitted to the output port; out-of-band signals are reflected.

**Performance Evaluation.** The measured results show a center frequency of 3.55 GHz, a 3-dB bandwidth of 500 MHz, and an insertion loss of less than 1.5 dB within the passband. The return loss is better than 15 dB across the operating band, indicating good impedance matching. These results demonstrate that the filter meets the design specifications for 5G NR n78 band applications.

> **句型模板**：
>
> - The proposed _______ is designed for _______ applications.
> - _______ consists of _______ fabricated on _______.
> - _______ operates on the principle of _______.
> - The measured results show _______ of _______.

---

## Template 2: 抽象系统（工作流程型）

> 来源：SN-4.2 (Roller Coaster Restaurant)
> 对应题目: study_notes Unit 4.2 — Roller Coaster Restaurant 系统描述

### 核心框架：四部分结构

| 部分 | 内容 | 说明 |
|------|------|------|
| **System Overview** | 系统定义 + 整体目标 | 用一个正式定义开头，说明系统是干什么的 |
| **Component Breakdown** | 子系统分解 + 各自描述 | 把系统拆成若干子系统（软件/硬件/流程），逐个描述 |
| **Interaction** | 子系统间的协作流程 | 各子系统如何连接、数据/物品如何流转 |
| **Evaluation** | 整体评价 + 优缺点 | 系统有效性评估 |

### 关键技巧：语气切换

> 宣传视频中："You order via a brand-new tablet..."（促销语气）
>
> 技术报告中："The ordering system is a computer network that connects the tables and the kitchen..."（客观语气）

**切换方法**：
- ❌ 避免 "you"、"we" 等人称代词
- ✅ 用事物做主语："The system enables..." / "Orders are sent..."
- ✅ 描述过程而不是指令

### 完整范文：Roller Coaster Restaurant（约 230 词）

**The Roller Coaster Restaurant: A System Description**

**System Overview.** A Roller Coaster Restaurant is a dining establishment where food is delivered from the kitchen to the customers' tables by way of roller coaster-style tracks. The system is designed to replace traditional waitstaff with an automated delivery mechanism, creating an entertaining and efficient dining experience.

**Component Breakdown.** The restaurant system consists of two main subsystems: the ordering system and the food delivery system. The ordering system is a computer network that connects tablets at each table to the kitchen display screens. Customers browse a digital menu and place orders directly through the tablet interface. The orders are then transmitted electronically to the kitchen, where chefs prepare the dishes.

The food delivery system is a network of physical metal tracks installed across the ceiling and along the walls of the dining area. The tracks are arranged in a continuous loop that passes through the kitchen and over every table. Each track section is made of polished stainless steel with carefully calculated curves and spirals.

**Interaction.** When a dish is ready, the kitchen staff places it inside a specially designed pot with wheels. The pot is loaded onto the track and released. Gravity propels the pot along the track, and the metal tracks are curved into spirals so that the pot with the dish can slide down at a reasonable speed and come to a slow stop at the designated table. A sensor system ensures that each pot reaches the correct table.

**Evaluation.** The Roller Coaster Restaurant effectively combines entertainment with efficiency. The automated delivery system reduces labor costs and wait times, while the visual spectacle of food traveling along tracks enhances the dining experience. However, the system is limited to dishes that can be securely transported in pots, and the initial installation cost is significantly higher than that of a conventional restaurant.

> **句型模板**：
>
> - A _______ is a _______ where _______.
> - The system consists of two main subsystems: _______ and _______.
> - _______ is a _______ that connects _______ to _______.
> - When _______, the _______ is _______ and _______.
> - The system effectively combines _______ with _______.

---

## 两模板对比

| 维度 | 技术设备 (Filter) | 抽象系统 (Restaurant) |
|------|------------------|----------------------|
| 描述对象 | 电子/机械硬件 | 软件+硬件+流程组合 |
| 核心方法 | 物理原理驱动 | 子系统分解 + 流程描述 |
| 数据表现 | 数值指标 (频率、损耗、带宽) | 定性评价 (效率、体验、成本) |
| 典型学科 | 电子工程、机械、材料 | 信息系统、管理、服务设计 |
| 语言风格 | 被动语态、精确数据 | 客观描述、流程动词 |
