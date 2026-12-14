### Hi, I'm Felix Köster (Koester) 👋

**Theoretical physicist working on machine learning.** I treat learning machines as physical systems: how much can a fixed, untrained dynamical system compute (reservoir computing, up to reservoir language models), what governs how LLMs learn (training dynamics, optimizers, data), and how agents plan inside learned world models.

📍 Tokyo · 🌐 [fekoester.github.io](https://fekoester.github.io) · 📝 [a long-form write-up with the math for every project](https://fekoester.github.io/projects/) · 🆔 [ORCID 0000-0002-3577-3690](https://orcid.org/0000-0002-3577-3690)

---

#### 🔬 Research code

| | project | what it is |
|---|---|---|
| 🍄 | [**EchoMario**](https://github.com/fekoester/EchoMario) | A Super Mario World player that imagines the future with a transformer world model, plans 4 s ahead every 0.13 s, and gets better on unseen levels by learning from its own attempts ([write-up](https://fekoester.github.io/projects/echomario/)) |
| 🧠 | [**Shakespeare_Res**](https://github.com/fekoester/Shakespeare_Res) | Reservoir computing as a language model: reservoirs vs attention-enhanced reservoirs vs transformers ([Phys. Rev. Applied 2026](https://doi.org/10.1103/sd11-x3ny)) |
| 🌀 | [**AERes**](https://github.com/fekoester/AERes) | PyTorch library for attention-enhanced reservoir computing and chaotic-system forecasting ([Phys. Rev. Applied 2024](https://doi.org/10.1103/PhysRevApplied.22.014039)) |
| 📚 | [**LAERC**](https://github.com/fekoester/LAERC) | Layered attention-enhanced reservoir language model on OpenWebText (GPT-2 tokens) |
| 🌊 | [**ASAERC**](https://github.com/fekoester/ASAERC) | A 2D PDE reservoir whose readout learns *where* to look |
| ⏱️ | [**MMF**](https://github.com/fekoester/MMF) · [**MC_calc**](https://github.com/fekoester/MC_calc) | Memory capacity of delay-based reservoirs ([IEEE TNNLS 2024](https://doi.org/10.1109/TNNLS.2022.3220532)) and nonlinear information-processing capacity |
| 🎮 | [**mario-reservoir**](https://github.com/fekoester/mario-reservoir) | Reservoir agents playing Super Mario World in the stable-retro emulator |
| 🔤 | [**latent-class-priors-lm**](https://github.com/fekoester/latent-class-priors-lm) | Do word-class priors help LM embeddings? Toy worlds → TinyStories → FineWeb, negative results included |
| 🧩 | [**Causal-Convolution-Transformer-CCT**](https://github.com/fekoester/Causal-Convolution-Transformer-CCT) · [**ctm-cifar-bench**](https://github.com/fekoester/ctm-cifar-bench) | Transformer with a causal-convolution path; continuous thought machines on CIFAR |
| ⚡ | [**FHN_MNIST**](https://github.com/fekoester/FHN_MNIST) | FitzHugh–Nagumo neuron networks learning MNIST, with backprop or three-factor plasticity |

#### 🛠️ Tools

- [**gfx1010-tuned-rocblas**](https://github.com/fekoester/gfx1010-tuned-rocblas): tuned rocBLAS kernels that make PyTorch training on RX 5700-series GPUs 50–70 % faster
- [**PowerForecastMLOps**](https://github.com/fekoester/PowerForecastMLOps): live electricity-demand forecasting pipeline with an auto-updated [dashboard](https://fekoester.github.io/PowerForecastMLOps/)

#### 🧪 Simulations & artificial life (C++17)

[World-Simulation](https://github.com/fekoester/World-Simulation) · [PPS](https://github.com/fekoester/PPS) · [Ant-Simulation](https://github.com/fekoester/Ant-Simulation) · [PWG](https://github.com/fekoester/PWG) · [NEAT-Implementation](https://github.com/fekoester/NEAT-Implementation) · [Oscillator-Network-Simulation](https://github.com/fekoester/Oscillator-Network-Simulation) · [Multiplexed-Neural-Networks](https://github.com/fekoester/Multiplexed-Neural-Networks)

---

#### 📄 Selected publications

- F. Köster, A. Uchida, *Reservoir computing as a language model*, Phys. Rev. Applied **26**, 024051 (2026). [DOI](https://doi.org/10.1103/sd11-x3ny) · [arXiv](https://arxiv.org/abs/2507.15779)
- F. Köster, K. Kanno, J. Ohkubo, A. Uchida, *Attention-enhanced reservoir computing*, Phys. Rev. Applied **22**, 014039 (2024). [DOI](https://doi.org/10.1103/PhysRevApplied.22.014039) · [arXiv](https://arxiv.org/abs/2312.16503)
- F. Köster, S. Yanchuk, K. Lüdge, *Master memory function for delay-based reservoir computers with single-variable dynamics*, IEEE TNNLS **35**, 7712 (2024). [DOI](https://doi.org/10.1109/TNNLS.2022.3220532) · [arXiv](https://arxiv.org/abs/2108.12643)

Full list on [my website](https://fekoester.github.io/research/).
