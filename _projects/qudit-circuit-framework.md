---
last_modified_at: "2026-12-16"
description: "A collaborative qudit simulation project with dimension-aware gates, generalized quantum circuits, quantum-system metrics, and benchmarking."
seo_title: "Qudit Quantum Circuit Simulator | Abhyuday Mishra"
author_list:
  - Manav Seksaria
  - Abhyuday Mishra
  - Anil Prabhakar
math: true
short_title: "Qudit simulator"
category: "Quantum computing"
cover: "/assets/images/quantum.svg"
card_summary: "At IIT Madras, I helped build a PyTorch simulator for circuits with more than two levels per quantum system."
featured: true
title: "Qudit Quantum Circuit Framework"
permalink: /projects/qudit-circuit-framework/
summary: "A group project on high-performance simulation for qudit systems, developed with Manav Seksaria and Anil Prabhakar."
status: "Group project"
timeline: "2025-2026"
image: "https://scx2.b-cdn.net/gfx/news/2023/two-qudits-fully-entan.jpg"
image_alt: "High-dimensional entanglement image for a qudit circuit framework"
topics:
  - Quantum Computing
  - Qudits
  - Circuit Simulation
  - Generalized QFT
order: 3
---
At IIT Madras’s CQuICC Lab, I worked with Manav Seksaria and Anil Prabhakar on a PyTorch-based simulator. We designed gates, circuits and state metrics around a configurable local dimension $d$.

[Read the SCI 2025 publication entry]({{ '/publications/2025-01-01-qudit-high-performance-simulator/' | relative_url }}) · [GitHub](https://github.com/abhyudaymishr/quditt)

## Generalizing quantum gates

A qudit state has $d$ complex amplitudes.

$$
|\psi\rangle = \sum_{k=0}^{d-1} \alpha_k |k\rangle,
\qquad
\sum_{k=0}^{d-1} |\alpha_k|^2 = 1.
$$

The shift gate cycles through all $d$ basis states. The phase gate assigns a different root of unity to each state.

$$
X|k\rangle = |k+1 \bmod d\rangle,
\qquad
Z|k\rangle = \omega^k|k\rangle,
\qquad
\omega = e^{2\pi i / d}.
$$

The generalized Fourier transform maps each basis state to a superposition with equal magnitudes and distinct phase patterns.

$$
\mathrm{QFT}_d |j\rangle =
\frac{1}{\sqrt{d}}
\sum_{k=0}^{d-1} e^{2\pi i jk/d}|k\rangle.
$$

## Memory cost

An $n$-qudit state vector stores $d^n$ amplitudes. For ten systems, moving from two levels to three increases the count from 1,024 to 59,049. A dense gate acting on the entire register would require $d^{2n}$ entries. This makes the choice of gate representation central to simulator performance.

## Related Note

For the shorter research essay version, see [Why Qudits Are Worth Building Tools For]({{ '/blog/2026/03/10/why-qudits-matter/' | relative_url }}).
