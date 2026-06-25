# 硕士生英语 - 科技交流英语 (English for Science and Technology Communication)

> 课程来源：雨课堂 AI学习空间
> 下载日期：2026-06-01
> 答案订正：2026-06-19（人工逐题复核，15 处修正）

---

## 📁 项目结构

```
硕士生英语/
├── README.md                  # 本文件
├── answers_ground_truth.json          # 🎯 单元测试答案 ground truth（131 题，唯一标准）
├── Unit-Tests-Answers.md              # 📋 完整答案+解析（131 题，按 Unit 分节）
├── Final_Exam_Answers.md              # 📝 期末考试答案
├── videos/                            # 📹 原始课程视频（37 个 MP4，~1.1 GB）
├── transcripts/                       # 📝 音频转录（37 段 × 3 格式：.md/.json/.txt）
├── ppt/                               # 📄 原始课件（42 个 PDF/PPT，~19 MB）
├── assignments/                       # 📝 课程作业 + Assignment 答案（7 个 MD + 原始 PDF + 配图）
├── discussions/                       # 💬 课程讨论答案（8 个 Discussion）
├── yuketang-answers/           # 🎯 单元测试答案（每 Unit 独立，含题目+选项+答案+解析）
│   └── Unit-X-Test.md               # 8 个文件，与 answers_ground_truth.json 答案一致
├── writing_guide/                     # ✍️ 写作备考指南（22 个文件）
│   ├── README.md                      # 总索引 + 使用顺序
│   ├── exam_strategy.md               # 考试策略（时间分配+答题顺序）
│   ├── mcq_formal_style.md            # 正式度单选 4 步排除法 (YT-U1 Q8-Q17 真题)
│   ├── ieee_plagiarism_card.md         # IEEE 抄袭速查卡 (5 级+真题陷阱)
│   ├── matching_strategy.md           # 匹配题 3 步法 (EXAM-III 逐句解析)
│   ├── paraphrase_elimination.md      # 改述选择 3 步排除法 (EXAM-V 真题)
│   ├── vocab_l1_basics.md             # 基础词汇 (~130词，CET-4)
│   ├── vocab_l2_intermediate.md       # 进阶词汇 (~150词/短语，CET-6)
│   ├── vocab_l3_academic.md           # 学术专业词汇 (~110词，含中英互译)
│   ├── phrase_bank.md                 # 写作短语搭配库 (10大类，~90条)
│   ├── charts_line_bar_pie.md         # 折线图/柱状图/饼图写作模板 (6例)
│   ├── charts_table_compare_flow.md   # 表格/对比图/流程图模板 (6例)
│   ├── device_simple.md               # 简单设备描述 (2例)
│   ├── device_system.md               # 复杂系统描述 (2例)
│   ├── definition_extended.md         # 学术定义 (3例)
│   ├── personal_bio.md                # 个人简介 (2例)
│   ├── process_instruction.md         # 操作指令 (2例)
│   ├── process_description.md         # 原理描述 (2例)
│   ├── process_narration.md           # 实验叙述 (2例)
│   ├── summary_evaluation.md          # Summary 评判 (5条标准)
│   ├── style_rewriting.md             # 语体改写 (2例)
│   └── sentence_templates.md          # 句式模板速查 (7大类 ~100句)
├── study_notes/                       # ⭐ 中英双语学习笔记 + 考题精华（46 份）
│   ├── README.md                      # 学习笔记总目录
│   ├── Unit-X-Guide.md                # 单元导学（8 份）
│   ├── Unit-X.X-Topic.md              # 知识点笔记（29 份，EN/CN 双语）
│   └── Unit-X-Key-Points.md           # 🎯 考题精华（8 份，含易错点+速查表）
├── .scripts/                          # 🔧 工具脚本
│   ├── transcribe_gpu.py              # GPU 视频转录（whisper.cpp）
│   ├── download_ppts.sh               # 课件下载
│   └── download_videos.sh             # 视频下载
└── 英语复习资料_2026-06-19.tar.gz     # 📦 复习资料打包（不含视频，~19 MB）
```

---

## 🎯 单元测试答案说明

**答案以 `answers_ground_truth.json` 为唯一标准**，经人工逐题复核。派生文件：

| 文件 | 说明 |
|------|------|
| `answers_ground_truth.json` | 唯一答案标准，含题目+选项+答案，无解析 |
| `Unit-Tests-Answers.md` | 完整答案+中文解析，末尾附每单元速查表 |
| `yuketang-answers/Unit-X-Test.md` | 按单元拆分，每文件含题目+选项+答案+解析 |

三个文件的答案完全一致。

---

## ⭐ 核心产出：study_notes/

### 中英双语学习笔记（37 份）

每份笔记包含五大板块：
- **📌 核心概念 Core Concepts** — 中英对照术语表
- **📝 要点精讲 Key Points** — EN/CN 双语并列讲解
- **💡 重要例句 Example Sentences** — 经典例句+翻译
- **🔑 关键词汇 Key Vocabulary** — 重点单词表（含词性）
- **📋 总结 Summary** — 2-3 句话中英文总结

### 考题精华（8 份）

从 yuketang-answers/ 单元测试答案提取：
- **🔥 必背核心** — 本单元最重要的考点
- **⚠️ 易错点** — 常见陷阱分析
- **📋 答案速查表** — 快速对照

---

## 📊 内容统计

| 类型 | 数量 | 大小 |
|------|------|------|
| 📹 视频 (MP4) | 37 | ~1.1 GB |
| 📄 课件 (PDF/PPT) | 42 | ~19 MB |
| 📝 转录文本 (MD/JSON/TXT) | 111 | ~1.1 MB |
| ⭐ 学习笔记 (MD) | 46 | ~240 KB |
| 🎯 测试答案 (MD+JSON) | 10 | ~164 KB |
| ✍️ 写作指南 (MD) | 22 | ~160 KB |

---

## 🛠️ 生成信息

| 项目 | 详情 |
|------|------|
| 转录工具 | whisper.cpp v1.8.6 (CUDA GPU 加速) |
| 转录模型 | OpenAI Whisper Small |
| 答案来源 | yuketang-answers 原始做题记录 |
| 答案订正 | 人工逐题复核，修正 15 处 |
| 生成时间 | 2026-06-19 |

---

## 📹 视频下载

> ⚠️ **本资料包不含视频文件**，视频请从以下网盘下载：

| 项目 | 链接 |
|------|------|
| **百度网盘** | https://pan.baidu.com/s/1YFa_BTSErMRfk4H1ir9HPA |
| **提取码** | `9a35` |
| **有效期** | ⏰ **30天**（至 2026-07-03 左右） |

下载后将视频放入 `videos/` 目录即可与笔记配套使用。

---

## 🚀 快速开始

```bash
# 查看写作备考指南
cat writing_guide/README.md

# 查看单元测试答案速查
cat Unit-Tests-Answers.md

# 查看 Unit 1 答案+解析
cat yuketang-answers/Unit-1-Test.md

# 查看学习笔记目录
cat study_notes/README.md

# 查看 Unit 1 考题精华
cat study_notes/Unit-1-Key-Points.md
```
