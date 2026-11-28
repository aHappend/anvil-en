<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/logo-dark.svg">
    <img src="brand/logo.svg" width="420" alt="Vulcan">
  </picture>
  <h1>Anvil-EN · 混合局部/全局注意力与逐层嵌入加速芯片家族</h1>
  <p><strong>Gemma-4 5:1 滑动窗口/全局 KV 共享、比例 RoPE 与逐层嵌入（PLE）硬件加速 · Intel Arria 10 GX 平台</strong></p>
  <p>
    <img src="https://img.shields.io/badge/目标器件-Intel_Arria_10_GX_(10AX115N3F40E2SG)-0f766e?style=flat-square" alt="FPGA">
    <img src="https://img.shields.io/badge/全壳时序签核-四温度角_100_MHz%2B_闭合-0f766e?style=flat-square" alt="STA">
    <img src="https://img.shields.io/badge/物理板卡_HIL-PCIe_Gen3x8_%2B_DDR4-1d4ed8?style=flat-square" alt="HIL">
    <img src="https://img.shields.io/badge/异构对标-同口径_EPYC_CPU_与_V100_GPU-334155?style=flat-square" alt="Benchmarks">
    <img src="https://img.shields.io/badge/开源协议-MIT-64748b?style=flat-square" alt="License">
  </p>
  <p>
    <a href="https://github.com/aHappend/vulcan-showcase"><strong>Vulcan 总览</strong></a> · <a href="https://github.com/aHappend/anvil-q">Anvil-Q (LLM)</a> · <a href="https://github.com/aHappend/anvil-e">Anvil-E (编码器)</a> · <a href="https://github.com/aHappend/anvil-en">Anvil-EN (Gemma)</a> · <a href="https://github.com/aHappend/anvil-d">Anvil-D (MLA/MoE)</a> · <a href="https://github.com/aHappend/anvil-qn">Anvil-QN (Qwen3)</a> · <a href="https://github.com/aHappend/bellows-l">Bellows-L</a> · <a href="https://github.com/aHappend/bellows-n">Bellows-N</a> · <a href="https://github.com/aHappend/billet-f">Billet-F</a> · <a href="https://github.com/aHappend/billet-t">Billet-T</a> · <a href="https://github.com/aHappend/crucible-g">Crucible-G</a> · <a href="https://github.com/aHappend/furnace-x">Furnace-X</a> · <a href="https://github.com/aHappend/hammer-v">Hammer-V</a> · <a href="https://github.com/aHappend/rivet-a">Rivet-A</a> · <a href="https://github.com/aHappend/rivet-h">Rivet-H</a> · <a href="https://github.com/aHappend/swage-s">Swage-S</a> · <a href="https://github.com/aHappend/sable">SABLE</a> · <a href="README.md"><strong>English</strong></a>
  </p>
</div>

---

**Anvil-EN** 面向前沿 Gemma 系列混合注意力架构（`5:1` 局部滑动窗口与全局 KV 共享、比例旋转位置编码、逐层嵌入 PLE 以及 `26B-A4B` 稀疏混合专家模型）。

## 在研高并行硅片流水线（`512-MAC` 与原生 `266.67 MHz ddr_clk` 极限压榨批次）

严格遵循真机签核发布准则，以下高并行芯片正处于全模型仿真、Quartus 17.1 全壳四角静态时序收敛或物理上板阶段，完成真机签核后将第一时间入列 `chips/`：

| 芯片代号 | 代际与时钟域 | 硬件极限压榨规格 |
| :--- | :--- | :--- |
| **`ANVIL-EN1-HT`** | Gemma-4 混合注意力版（`512 MACs @ 100 MHz`） | 5:1 局部/全局 KV 共享与 PLE 引擎，配备 512-MAC 阵列、8 笔 DDR4 预取与 `T=32..64` 分块 |
| **`ANVIL-SE2-HT`** | Gemma-4 26B-A4B 稀疏专家版（`256 MACs @ 100 MHz`） | DDR4 常驻滑动窗口 KV + PCIe Gen3x8 激活专家流式换页 |
| **`ANVIL-SE2-HT2`** | Gemma-4 26B-A4B 极限版（`512 MACs @ 266.67 MHz`） | 原生 `ddr_clk` `273 GOPS` 算力 + 激活专家聚合分块复用与重叠式 PCIe DMA |

## 仓库目录结构

```text
anvil-en/
├── README.md               # 正式英文技术文档
├── README.zh-CN.md         # 正式简体中文技术文档
├── brand/                  # 浅色/深色自适应矢量品牌标识
├── archive-v2/             # 3.0 之前历史探索版本归档
└── LICENSE                 # MIT 开源协议
```

---
<p align="center"><sub>作者：<strong>郭苏峰（Sufeng Guo）</strong> · <a href="https://github.com/aHappend/vulcan-showcase">Vulcan 硅片成果总览</a> · <a href="LICENSE">MIT 开源协议</a></sub></p>
