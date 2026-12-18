<div align="center">
  <img src="assets/logo.png" alt="AURA" width="200"/>

# [NeurIPS 2026] AURA: An Autonomous Retouching Agent with Photographic Visual Thinking

<a href="https://openreview.net/forum?id=xjji3AG4Rb"><img src="https://img.shields.io/badge/Paper-OpenReview-b31b1b" alt="OpenReview"></a>
<a href="https://github.com/PolyU-VCLab/AURA"><img src="https://img.shields.io/badge/Code-GitHub-181717?logo=github" alt="GitHub"></a>
<a href="https://huggingface.co/datasets/VCLab-PolyU/AURA-5K"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Dataset-AURA--5K-yellow" alt="Dataset"></a>

</div>

<div align="center">
  <p>
    Shuaizheng Liu<sup>1,2*</sup> ·
    Fangzhou Han<sup>2*</sup> ·
    Jiarong Liao<sup>2*</sup> ·
    Yujing Sun<sup>1,2</sup> ·
    Lingchen Sun<sup>1,2</sup><br>
    Ruibin Li<sup>1</sup> ·
    Xinyu Wei<sup>1,2</sup> ·
    Jie Liang<sup>2</sup> ·
    Hui Zeng<sup>2</sup> ·
    Xingdong Zhang<sup>2</sup> ·
    Lei Zhang<sup>1,2†</sup>
  </p>
</div>

<div align="center">
  <p>
    <sup>1</sup>The Hong Kong Polytechnic University &nbsp;&nbsp; <sup>2</sup>OPPO Research Institute
  </p>
  <p>
    <sup>*</sup>Equal contribution &nbsp;&nbsp; <sup>†</sup>Corresponding author
  </p>
</div>

---

## 📮 Updates

- **[2026.9]** 🎉 AURA is accepted to NeurIPS 2026.
- **[2026.12]** 🤗 The AURA-5K is available on [Hugging Face](https://huggingface.co/datasets/VCLab-PolyU/AURA-5K).

---

## 🧭 Navigation

- [Overview](#-overview)
- [Getting Started](#-getting-started)
  - [Dataset](./Data/dataset/README.md)
  - [Environment](./envs/README.md)
  - [Tool Server](./tool_server/README.md)
  - [Inference](./test_code/README.md)
  - [Training](./train_code/README.md)
- [Checklist](#-checklist)
- [Contact](#-contact)
- [Citation](#-citation)

---

## 📝 Overview

<div align="center">
  <img src="assets/teaser.png" alt="AURA teaser" width="800"/>
  <br>
  <em>Professional retouching follows a design, not a one-shot filter. AURA analyzes the scene and calls Lightroom step by step, each edit based on the previous observation, keeping color natural with a clear hierarchy of light and shadow.</em>
</div>

AURA is the first photo-retouching agent that autonomously reshapes light and shadow by calling professional editing software. Given a single photograph and no user instruction, it reads the scene and carries out a sequence of Adobe Lightroom edits, from a global grade to mask-guided local adjustments, feeding each rendered result back until it decides to stop. It is trained in two stages on **AURA-5K**, an expert-annotated long-horizon trajectory dataset.

```text
Data/dataset     AURA-5K
envs             environment
tool_server      Lightroom and mask tools
test_code        inference, including the weight download
train_code
├── sft          stage 1, supervised trajectories
└── grpo         stage 2, online rollouts
```

---

## 💻 Getting Started

For the dataset, please follow:
- [AURA-5K](./Data/dataset/README.md)

For environment setup, please follow:
- [Environment](./envs/README.md)

For the tool server, please follow:
- [Tool Server](./tool_server/README.md)

For inference, please follow:
- [Inference](./test_code/README.md)

For training, please follow:
- [Training](./train_code/README.md)

---

## 🎪 Checklist

- ✅ AURA-5K
- ☐ Environment
- ☐ Tool server
- ☐ Inference code and model weights
- ☐ Training code

---

## 🙏 Acknowledgements

We would like to thank [JarvisArt](https://github.com/LYL1015/JarvisArt), [OpenThinkIMG](https://github.com/OpenThinkIMG/OpenThinkIMG), and [slime](https://github.com/THUDM/slime) for their open-source contributions, which provided important technical references for this work.

---

## 📧 Contact

- **Shuaizheng Liu**: shuaizhengliu21@gmail.com
- **Fangzhou Han**: han_fangzhou@outlook.com
- **Jiarong Liao**: jiarong.liao@outlook.com

---

## 📚 Citation

If you find AURA useful in your research, please consider citing:

```bibtex
@inproceedings{liu2026aura,
  title     = {AURA: An Autonomous Retouching Agent with Photographic Visual Thinking},
  author    = {Liu, Shuaizheng and Han, Fangzhou and Liao, Jiarong and Sun, Yujing and Sun, Lingchen and Li, Ruibin and Wei, Xinyu and Liang, Jie and Zeng, Hui and Zhang, Xingdong and Zhang, Lei},
  booktitle = {Advances in Neural Information Processing Systems},
  year      = {2026},
  url       = {https://openreview.net/forum?id=xjji3AG4Rb}
}
```

---

## 📜 License

The code and the AURA-5K dataset are released under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Non-commercial use is allowed with attribution. Commercial use is not permitted without a separate license.
