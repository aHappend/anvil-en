<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/logo-dark.svg">
    <img src="brand/logo.svg" width="420" alt="Vulcan">
  </picture>
  <h1>Anvil-EN · Hybrid Local/Global Attention & Per-Layer Embedding Silicon</h1>
  <p><strong>Gemma-4 5:1 Sliding/Global KV-Sharing, Proportional RoPE & PLE Accelerators · Intel Arria 10 GX Platform</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Target_FPGA-Intel_Arria_10_GX_(10AX115N3F40E2SG)-0f766e?style=flat-square" alt="FPGA">
    <img src="https://img.shields.io/badge/Full--Shell_STA-4--Corner_100_MHz%2B_Closed-0f766e?style=flat-square" alt="STA">
    <img src="https://img.shields.io/badge/Physical_Board_HIL-PCIe_Gen3x8_%2B_DDR4-1d4ed8?style=flat-square" alt="HIL">
    <img src="https://img.shields.io/badge/Benchmarks-Matched_EPYC_CPU_%26_V100_GPU-334155?style=flat-square" alt="Benchmarks">
    <img src="https://img.shields.io/badge/License-MIT-64748b?style=flat-square" alt="License">
  </p>
  <p>
    <a href="https://github.com/aHappend/vulcan-showcase"><strong>Vulcan Showcase</strong></a> · <a href="https://github.com/aHappend/anvil-q">Anvil-Q (LLM)</a> · <a href="https://github.com/aHappend/anvil-e">Anvil-E (Embed)</a> · <a href="https://github.com/aHappend/anvil-en">Anvil-EN (Gemma)</a> · <a href="https://github.com/aHappend/anvil-d">Anvil-D (MLA/MoE)</a> · <a href="https://github.com/aHappend/anvil-qn">Anvil-QN (Qwen3)</a> · <a href="https://github.com/aHappend/bellows-l">Bellows-L</a> · <a href="https://github.com/aHappend/bellows-n">Bellows-N</a> · <a href="https://github.com/aHappend/billet-f">Billet-F</a> · <a href="https://github.com/aHappend/billet-t">Billet-T</a> · <a href="https://github.com/aHappend/crucible-g">Crucible-G</a> · <a href="https://github.com/aHappend/furnace-x">Furnace-X</a> · <a href="https://github.com/aHappend/hammer-v">Hammer-V</a> · <a href="https://github.com/aHappend/rivet-a">Rivet-A</a> · <a href="https://github.com/aHappend/rivet-h">Rivet-H</a> · <a href="https://github.com/aHappend/swage-s">Swage-S</a> · <a href="https://github.com/aHappend/sable">SABLE</a> · <a href="README.zh-CN.md"><strong>简体中文</strong></a>
  </p>
</div>

---

**Anvil-EN** targets frontier Gemma-family hybrid attention architectures (`5:1` local sliding-window + global KV-sharing, proportional RoPE, Per-Layer Embeddings [PLE], and 26B-A4B sparse MoE).

## Active High-Parallelism Silicon Pipeline (`512-MAC` & `266.67 MHz ddr_clk` Wave)

Following our strict physical signoff policy, designs below are actively executing full-model Verilator / 4-corner Quartus 17.1 STA / physical PCIe Gen3x8 HIL qualification and will be added to `chips/` immediately upon physical board signoff:

| Chip | Tier & Clock Domain | Microarchitectural Squeeze Scope |
| :--- | :--- | :--- |
| **`ANVIL-EN1-HT`** | Gemma-4 Hybrid PLE (`512 MACs @ 100 MHz`) | 5:1 local/global KV-sharing + PLE engine with 512-MAC DSP array, 8-burst DDR4 & `T=32..64` Prefill Tiling |
| **`ANVIL-SE2-HT`** | Gemma-4 26B-A4B MoE (`256 MACs @ 100 MHz`) | DDR4-resident sliding-window KV + PCIe Gen3x8 active-expert DMA paging |
| **`ANVIL-SE2-HT2`** | Gemma-4 26B-A4B Extreme (`512 MACs @ 266.67 MHz`) | Native `ddr_clk` `273 GOPS` compute + coalesced active-expert tiling & overlapped PCIe Gen3x8 DMA |

## Repository Structure

```text
anvil-en/
├── README.md               # Formal English documentation
├── README.zh-CN.md         # Formal Simplified Chinese documentation
├── brand/                  # Light/dark vector identity assets
├── archive-v2/             # Pre-3.0 historical design snapshots
└── LICENSE                 # MIT License
```

---
<p align="center"><sub>Author: <strong>Sufeng Guo</strong> · <a href="https://github.com/aHappend/vulcan-showcase">Vulcan Silicon Showcase</a> · <a href="LICENSE">MIT License</a></sub></p>
