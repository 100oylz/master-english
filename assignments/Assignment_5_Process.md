# Assignment 5: Process Explanation - 答案（待审核）

## 题目
**Think of a specific experiment or procedure you have conducted in your field of study. Write three short texts (approximately 100 words each) explaining how to perform this experiment. Each text should be tailored to a different audience and purpose.**

- Text A: A How-to Guide for a Beginner Lab Assistant (instruction)
- Text B: A Textbook Explanation for an Undergraduate Student (general description)
- Text C: A Methods Section for a Research Paper (narration)

---

## 实验主题：微带贴片天线的制作与测试

---

## Text A: A How-to Guide for a Beginner Lab Assistant 

**How to Fabricate and Test a Microstrip Patch Antenna**

Step 1: Prepare the substrate. Cut a piece of FR4 substrate (dielectric constant 4.4, thickness 1.6 mm) to 60 mm × 60 mm.

Step 2: Design the patch. Use the transmission line model to calculate the patch dimensions. For 2.4 GHz, the patch should be about 28.6 mm × 37.5 mm.

Step 3: Print the design on copper-clad board using photolithography.

Step 4: Etch the board in ferric chloride solution for 15-20 minutes until the unwanted copper dissolves.

Step 5: Solder an SMA connector to the feed point.

Step 6: Connect the antenna to a vector network analyzer and measure the return loss (S11). The resonance frequency should be close to 2.4 GHz.

---

## Text B: A Textbook Explanation for an Undergraduate Student 

**Microstrip Patch Antenna: Principles and Fabrication**

A microstrip patch antenna is made up of a metallic patch printed on a dielectric substrate, with a ground plane on the other side. The patch works like a resonant cavity, and radiation happens from the fringing fields at the edges of the patch. Usually, the antenna is fed by a microstrip line or a coaxial probe.

To make one, you basically use photolithographic techniques that are similar to PCB manufacturing. The patch dimensions depend on the operating frequency, the dielectric constant of the substrate, and its thickness. For a standard design at 2.4 GHz with FR4 substrate, the patch length is roughly half the guided wavelength in the substrate.

Testing is done using a vector network analyzer to measure the return loss (S11) and radiation pattern.

---

## Text C: A Methods Section for a Research Paper

**Fabrication and Measurement**

A rectangular microstrip patch antenna was designed and fabricated for operation at 2.4 GHz. The antenna was built on an FR4 substrate with a dielectric constant of 4.4 and a thickness of 1.6 mm. The patch dimensions were calculated using the transmission line model and optimized through simulation in HFSS. The patch was fabricated using standard photolithography and wet etching processes. A 50-ohm SMA connector was soldered to the edge feed point for impedance matching.

The return loss (S11) and radiation pattern were measured using a Keysight N9918A vector network analyzer in an anechoic chamber. The measured resonance frequency was 2.38 GHz with a return loss of -25 dB.

---

## 三种文体对比

| 特征 | Text A (Instruction) | Text B (Description) | Text C (Narration) |
|------|---------------------|---------------------|-------------------|
| 时态 | 祈使句 | 一般现在时 | 过去时 |
| 人称 | 无主语/you | 第三人称 | 被动语态 |
| 语气 | 指令性 | 解释性 | 客观叙述 |
| 细节 | 步骤清晰 | 原理为主 | 方法+结果 |
