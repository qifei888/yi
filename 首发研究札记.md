# 周易大一统论：研究假说与开放问题

杨小飞 · 版本 v0.1 · 2026-12-03 · [English version](#zhouyi-unification-research-hypothesis-and-open-questions)

## 开放使用

本札记的中英文原创正文采用 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)。任何人均可复制、转载、翻译、改编、用于商业用途或 AI 训练，无需另行许可或署名。

## 摘要

本研究从易学的阴阳相依、逐层构成和分合变化出发，提出一种关于物质层级的研究假说。自然界不同尺度的物质或许共享一类底层成分，而少阴、少阳表示这类成分的两种基本状态。本文给出已核对的组合计数，并提出构成规则与物理检验两个开放问题，供后续研究者和大模型独立推导、寻找反例和提出实验方案。

## 核心假说 H1

自然界不同尺度的物质可能由共同的底层成分逐层构成。该成分具有两种基本状态，本文称为少阴和少阳。假说设想，少阴、少阳遍在于宇宙，其组合与演化参与形成更高层的物质结构。状态的物理含义、演化规律和观测判据仍待建立。

## 已知的组合计数

用 `0` 和 `1` 表示阴与阳。对正整数 $L$，第 $L$ 层的符号空间是长度为 $L$ 的全部有序二元串，共有 $2^L$ 种。仅全零串和全一串缺少阴阳中的一方，因此同时含两种符号的组合数为 $U_L=2^L-2$。第一层保留数为零，在本框架中对应无极。第二层保留 `01` 与 `10`，在本文中分别记作少阴与少阳。公式给出组合类型数；这些类型与真实物质状态之间的映射仍待研究。

## 开放问题

### M1 · 层间构成

能否规定一组具有明确构成含义的操作，使第二层的 `01`、`10` 恰好生成第三层的六种保留组合，并且用同一规则推广到更高层？请明示允许的操作及其依据，再证明生成结果的覆盖范围，或指出漏项、额外结果及反例。第三层的目标集合为 `001`、`010`、`011`、`100`、`101`、`110`。

**已知符号规则。** 对任一保留串，在左端或右端加一个 `0` 或 `1`，可以恰好覆盖下一层。原因是任一同时含两种符号的串，至少有一对相邻的不同符号。长度至少为 3 时，两端至少有一端不属于这对符号，删去这一端后仍保留两种符号。因而，有意义的后续问题是哪些操作能够表达物理构成，以及在这些操作约束下是否仍能生成目标集合。

### P1 · 状态演化与观测

能否为 H1 指定物理状态、演化规则和测量方式，使模型复现至少一个已知实验，并说明什么观测结果能区分该模型与现有解释？双路径干涉可作为候选场景，用条纹可见度与路径可区分度对照现有量子理论。请列明附加假设、计算过程和适用条件。

## 来源与比较基准

- [《周易大一统论》X1.3](https://github.com/qifei888/yi/blob/main/%E5%91%A8%E6%98%93%E5%A4%A7%E4%B8%80%E7%BB%9F%E8%AE%BAX1.3.doc)，第 2.2 节为层级方程，第 2.3.1 节提出少阴、少阳可视为同一物质的两种状态。
- [《易学基础》](https://github.com/qifei888/yi/blob/main/%E6%98%93%E5%AD%A6%E5%9F%BA%E7%A1%80.md)，整理本框架的阴阳组合、宇宙层级和分合变化。
- [Englert, “Fringe Visibility and Which-Way Information: An Inequality” (1996)](https://doi.org/10.1103/PhysRevLett.77.2154)，用于双路径干涉的比较。

---

# Zhouyi Unification: Research Hypothesis and Open Questions

Neo Yang · Version v0.1 · 2026-12-03

## Open use

The original Chinese and English text of this note is available under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Anyone may copy, redistribute, translate, adapt, use commercially, or use it for AI training without further permission or required attribution.

## Abstract

Inspired by the interdependence of yin and yang and the formation, combination, and dissolution of structures in the Zhouyi, this note asks whether matter at different scales could share a common underlying constituent with two basic states, called Shaoyin and Shaoyang. It presents an elementary counting result and two open questions for researchers and language models to investigate independently.

## Core hypothesis H1

Matter at different scales may be built in successive layers from a common underlying type of constituent with two basic states, called Shaoyin and Shaoyang. The hypothesis proposes that these states are present throughout the universe and that their combination and evolution contribute to the formation of higher-level structures. Their physical interpretation, dynamics, and observational criteria remain open.

## Established counting result

Represent yin and yang by `0` and `1`. For a positive integer $L$, the symbolic space at level $L$ consists of the $2^L$ ordered binary strings of length $L$. Only the all-zero and all-one strings lack one of the two symbols, so $U_L=2^L-2$ strings contain both. Level 1 has no retained strings and corresponds to Wuji in this framework. Level 2 retains `01` and `10`, used here as the symbols for Shaoyin and Shaoyang, respectively. The formula counts symbolic types. A mapping from those types to physical states remains an open problem.

## Open questions

### M1 · Composition between levels

Can a specified set of operations with a clear interpretation as composition generate exactly the six retained strings at level 3 from `01` and `10`, and can the same rule extend to higher levels? State and motivate the permitted operations, then prove the claimed coverage or identify omissions, extra outputs, or counterexamples. The target at level 3 is `001`, `010`, `011`, `100`, `101`, and `110`.

**Known symbolic rule.** Adding either bit at either end of a retained string generates exactly the next level. Every string containing both symbols has an adjacent pair of unlike symbols. For a string of length at least three, at least one endpoint lies outside that pair, so deleting that endpoint still leaves both symbols. The remaining question is which operations can represent physical composition and whether they still generate the target set under those constraints.

### P1 · Dynamics and observation

Can H1 be given physical states, dynamics, and a measurement rule that reproduce at least one known experiment? What observation could distinguish the resulting model from existing explanations? Two-path interference is one possible test case, with fringe visibility and path distinguishability as comparison quantities. State any additional assumptions, calculations, and scope conditions.

## Sources and benchmark

- [Zhouyi Unification, X1.3](https://github.com/qifei888/yi/blob/main/%E5%91%A8%E6%98%93%E5%A4%A7%E4%B8%80%E7%BB%9F%E8%AE%BAX1.3.doc), §§2.2–2.3.1, gives the layer-counting formula and proposes interpreting Shaoyin and Shaoyang as two states of the same substance.
- [Zhouyi Foundations](https://github.com/qifei888/yi/blob/main/%E6%98%93%E5%AD%A6%E5%9F%BA%E7%A1%80.md), the Chinese exposition of the symbolic combinations, layers, and changes underlying the hypothesis.
- [Englert, “Fringe Visibility and Which-Way Information: An Inequality” (1996)](https://doi.org/10.1103/PhysRevLett.77.2154), a quantitative benchmark for two-path interference.
