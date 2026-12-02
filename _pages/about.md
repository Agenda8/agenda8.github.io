---
permalink: /
title: ""
excerpt: "Renda Jian, master's student at Shanghai Jiao Tong University. Efficient ASIC architecture design and efficient algorithms for embodied artificial intelligence."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<span class="anchor" id="about-me"></span>

I am currently pursuing a Master's degree in Integrated Circuit Science and Engineering at the School of Integrated Circuits (集成电路学院), Shanghai Jiao Tong University (SJTU), Shanghai, China, under the supervision of [Professor Guanghui He](https://icisee.sjtu.edu.cn/jiaoshiml/heguanghui.html). I also work closely with [Professor Chen Zhang](https://chenzhangsjtu.github.io/) and [Professor Zihan Wu](https://icisee.sjtu.edu.cn/jiaoshiml/3373.html).

My current research interests focus on **Efficient ASIC Architecture Design and Efficient Algorithms for Embodied AI**.

- **Efficient Hardware Accelerators for Embodied AI**
  - Robotics diffusion models: sparse accelerator with fine-grained caching (DAC 2026).
  - 3D Gaussian Splatting: hardware acceleration with hierarchical reuse and dynamic partitioning (DAC 2026).
- **Efficient Algorithms for Embodied AI**
  - Vision-Language-Action Models (VLA): depth-guided grasp refinement without retraining (ICLR 2027, under review).
  - World Action Models (WAM): drift-adaptive speculative inference with parallel verification (AAAI 2027).

<span class="anchor" id="news"></span>

# 🔥 News

- *2026.12*: &nbsp;🎉 One co-authored paper **DASH** about training-free speculative inference for world action models is accepted by AAAI'27.
- *2026.03*: &nbsp;🎉 Our paper **SpRDA** about sparse acceleration for robotics diffusion models is accepted by DAC'26. One co-authored paper **PipeGS** about hardware acceleration for 3D Gaussian Splatting is accepted by DAC'26.

<span class="anchor" id="publications"></span>

# 📝 Publications

## Selected Publications

<div class="paper-box">
<div class="paper-box-image"><div><div class="badge">DAC 2026</div><a href="images/sprda.png" target="_blank" rel="noopener"><img src="images/sprda.png" alt="SpRDA accelerator architecture: dynamic sparsity-aware matrix array and graph-based vector array" width="100%"></a></div></div>
<div class="paper-box-text">
<p><a href="https://doi.org/10.1145/3770743.3804269"><strong>SpRDA: An Efficient Sparse Accelerator for Robotics Diffusion Model</strong></a></p>
<p><strong>Renda Jian</strong>, Yuzhou Chen, Pan Zhao, Yitian Chen, Zhican Wang, Xueling Wang, Chen Zhang and Guanghui He</p>
<ul>
<li>Proposed a fine-grained, difference-aware caching method to exploit redundant computation in robotics diffusion models, achieving over <strong>90% sparsity</strong>.</li>
<li>Designed a dynamic sparsity-aware matrix processing array and a graph-based vector unit to accelerate both matrix and non-matrix operators.</li>
<li>Achieved <strong>1.56–2.60× throughput</strong> and <strong>6.45–7.85× energy efficiency</strong> compared with state-of-the-art diffusion accelerators.</li>
<li>2026 63rd ACM/IEEE Design Automation Conference (DAC)</li>
</ul>
</div>
</div>

## Full Pub List

- `AAAI 2027` *DASH: A Training-Free Drift-Adaptive Speculative Inference Framework for World Action Models*, Pan Zhao, George Wang, Jingwu Luo, Yuhao Lei, **Renda Jian**, Zihan Wu, Chen Zhang and Guanghui He, *The 41st AAAI Conference on Artificial Intelligence*, 2027.
- `DAC 2026` [SpRDA: An Efficient Sparse Accelerator for Robotics Diffusion Model](https://doi.org/10.1145/3770743.3804269), **Renda Jian**, Yuzhou Chen, Pan Zhao, Yitian Chen, Zhican Wang, Xueling Wang, Chen Zhang and Guanghui He, in *Proceedings of the 63rd ACM/IEEE Design Automation Conference*, 2026.
- `DAC 2026` [PipeGS: Unlocking 3DGS Pipeline Parallelism via Hierarchical Reuse and Dynamic Partitioning](https://doi.org/10.1145/3770743.3804263), Xueling Wang, Yuzhou Chen, Zhican Wang, Pan Zhao, **Renda Jian**, Yitian Chen, Chen Zhang, Yang Hu and Guanghui He, in *Proceedings of the 63rd ACM/IEEE Design Automation Conference*, 2026.

<span class="anchor" id="projects"></span>

# 💻 Projects

## A LoongArch-based FPGA System for Handwritten Digit Recognition (Mar. 2024 – Jun. 2024)

National Undergraduate IC Innovation and Entrepreneurship Competition — Loongson Track

- Built a system-on-chip prototype on a domestic FPGA using a LoongArch processor IP for real-time handwritten digit recognition.
- Responsible for the design and verification of the matrix multiplication accelerator IP.

## A Pipelined CNN Chip (Mar. 2024 – May 2024)

Digital Integrated Circuit Design Course Project

- Designed and implemented a pipelined architecture for a specified CNN workload.
- Performed logic synthesis and physical implementation using Synopsys DC and ICC, with an evaluated throughput of **422K input feature maps per second**.

## A Five-stage RISC-V Processor (Jun. 2024)

Computer Architecture Course Project

- Implemented a five-stage pipelined processor in Verilog supporting the RV32I instruction set.
- Optimized the design to handle pipeline hazards.

<span class="anchor" id="awards"></span>

# 🎖 Honors and Awards

- *2026.12* **National Scholarship for Master's Students (硕士研究生国家奖学金)** from Shanghai Jiao Tong University.
- *2024.12* **Jiang Scholarship (蒋氏奖学金)** from Shanghai Jiao Tong University.
- *2022–2024* **Undergraduate Outstanding Student Scholarship, Class B (本科生B等优秀奖学金)** from Shanghai Jiao Tong University.
- *2023.12* **National Encouragement Scholarship (国家励志奖学金)** from Shanghai Jiao Tong University.
- *2022.10* **Merit Student (三好学生)** from Shanghai Jiao Tong University.

<span class="anchor" id="education"></span>

# 📖 Educations

<table style="width:100%;border:0;border-spacing:0;border-collapse:separate;margin-right:auto;margin-left:auto;"><tbody>
<tr>
<td style="padding:10px;width:15%;vertical-align:middle;"><img src="images/sjtu.png" alt="Shanghai Jiao Tong University emblem" width="150"></td>
<td style="padding:10px;width:85%;vertical-align:middle;">
<h2><a href="https://en.sjtu.edu.cn/" target="_blank" rel="noopener">SHANGHAI JIAO TONG UNIVERSITY</a></h2>
Degree: Bachelor<br>
Period: 2021 – 2025<br>
Major: Microelectronics Science and Engineering<br>
<strong>GPA: 3.99/4.30 (ranked 4th out of 76)</strong>
</td>
</tr>
</tbody></table>

<table style="width:100%;border:0;border-spacing:0;border-collapse:separate;margin-right:auto;margin-left:auto;"><tbody>
<tr>
<td style="padding:10px;width:15%;vertical-align:middle;"><img src="images/sjtu.png" alt="Shanghai Jiao Tong University emblem" width="150"></td>
<td style="padding:10px;width:85%;vertical-align:middle;">
<h2><a href="https://en.sjtu.edu.cn/" target="_blank" rel="noopener">SHANGHAI JIAO TONG UNIVERSITY</a></h2>
Degree: Master (in progress)<br>
Period: 2025 – 2028.03 (expected)<br>
Major: Integrated Circuit Science and Engineering<br>
<strong>GPA: 3.9/4.0</strong>
</td>
</tr>
</tbody></table>
