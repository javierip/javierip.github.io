---
hide:
  - navigation
---

# Research

Javier Iparraguirre's research with the **[BHI-Research](https://bhi-research.github.io/){:target="_blank"}** group targets a practical question: how can advanced AI understand video well **without** huge models and data centers? The group works on three connected themes:

* **Small, efficient world models (JEPA):** Joint-Embedding Predictive Architectures such as [nano-JEPA](https://github.com/BHI-Research/nano-jepa){:target="_blank"} and [pico-JEPA](https://github.com/BHI-Research/pico-JEPA){:target="_blank"} learn by predicting in a compact representation space instead of reconstructing pixels, which keeps compute low.
* **Video and multimodal understanding:** Video classification and summarization, and ongoing work that combines motion and audio cues to guide self-supervised video models.
* **Training on everyday hardware:** Methods and tools that make training stable and practical on a single consumer GPU with 6–8 GB of memory.

His research also covers **optimization and high-performance computing**, from multi-core processing to accelerated Particle Swarm Optimization ([PSO-JAX](https://github.com/BHI-Research/PSO-JAX){:target="_blank"}), along with open material for teaching parallel computing (see [Open-Source Projects](#open-source-projects)).

Selected work is below, most recent first. Jump to [Publications](#publications) or [Open-Source Projects](#open-source-projects). The full list is on [Google Scholar](https://scholar.google.com/citations?user=PNNFrAQAAAAJ&hl=en&view_op=list_works&sortby=pubdate){:target="_blank"} and [alphaXiv](https://www.alphaxiv.org/@javier-iparraguirre){:target="_blank"}. Most of it was done with his colleagues at BHI-Research.

## Publications

### 2026

**pico-JEPA v2: When Do Many Small Models Beat One Big Model?**  
A. Rostagno, J. Iparraguirre, R. Briatore, A. González, S. Aggio  
*CACIC 2026*, XXXII Congreso Argentino de Ciencias de la Computación, Concepción del Uruguay, Argentina  
[Project page](https://bhi-research.github.io/pico-jepa-v2/){:target="_blank"} · [Paper (ES)](https://github.com/BHI-Research/pico-jepa-v2/blob/main/paper/paper_pico-JEPA-v2.pdf){:target="_blank"} · [Slides (EN)](https://github.com/BHI-Research/pico-jepa-v2/blob/main/slides/pico-JEPA-v2_CACIC-2026-presentation_EN.pdf){:target="_blank"} · [Slides (ES)](https://github.com/BHI-Research/pico-jepa-v2/blob/main/slides/pico-JEPA-v2_CACIC-2026-presentation_ES.pdf){:target="_blank"} · [Code](https://github.com/BHI-Research/pico-jepa-v2){:target="_blank"}

### 2025

**pico-JEPA: Understanding Video with Ultra-Light Models and Collective Wisdom**  
A. Rostagno, J. Iparraguirre, G. Friedrich, S. Aggio, R. Briatore, L. Tobio, D. Coca  
*CACIC 2025*, XXXI Congreso Argentino de Ciencias de la Computación, Viedma, Argentina  
[Paper (ES)](https://github.com/BHI-Research/pico-JEPA/blob/main/publications/pico-JEPA-paper-ES.pdf){:target="_blank"} · [Slides (EN)](https://github.com/BHI-Research/pico-JEPA/blob/main/publications/pico-JEPA-presentation-EN.pdf){:target="_blank"} · [Slides (ES)](https://github.com/BHI-Research/pico-JEPA/blob/main/publications/pico-JEPA-presentation-ES.pdf){:target="_blank"} · [Code](https://github.com/BHI-Research/pico-JEPA){:target="_blank"}

### 2024

**nano-JEPA: Democratizing Video Understanding with Personal Computers**  
A. Rostagno, J. Iparraguirre, J. Ermantraut, L. Tobio, S. Foissac, S. Aggio, G. Friedrich  
*WASI 2024*, XXV Workshop Agentes y Sistemas Inteligentes, CACIC 2024  
[Paper](https://drive.google.com/file/d/11vOMCMP7_4FWqvXLhkEkX-7KgNgwdsij/view){:target="_blank"} · [Code](https://github.com/BHI-Research/nano-jepa){:target="_blank"}

### 2019

**An Open Source Quantitative Evaluation Framework for Automatic Video Summarization Algorithms**  
L. Balmaceda, A. I. Díaz, A. Rostagno, S. L. Aggio, A. Blanco, J. Iparraguirre  
*SAIV 2019*, I Simposio Argentino de Imágenes y Visión, 48 JAIIO, Salta, Argentina  
[Paper](http://sedici.unlp.edu.ar/handle/10915/89188){:target="_blank"} · [Code](https://github.com/BHI-Research/ost-python){:target="_blank"}

**Accelerated Particle Swarm Optimization with Explicit Consideration of Model Constraints**  
L. Damiani, A. I. Díaz, J. Iparraguirre, A. M. Blanco  
*Cluster Computing*, Springer  
[Paper](https://doi.org/10.1007/s10586-019-02933-1){:target="_blank"}

### 2013

**Speeded-Up Video Summarization Based on Local Features**  
J. Iparraguirre, C. A. Delrieux  
*IEEE International Symposium on Multimedia (ISM 2013)*  
[Paper](https://doi.org/10.1109/ISM.2013.70){:target="_blank"} · [Code](https://github.com/javierip/flash-video-summarization){:target="_blank"}

### 2010 · Book

**Making Computing More Efficient Based on New Hardware Architectures: A Multi-core Processing Approach**  
J. Iparraguirre  
VDM Verlag Dr. Müller  
[Amazon](https://www.amazon.com/dp/3639178513){:target="_blank"}

## Open-Source Projects

### Video understanding with small models

- [pico-JEPA v2](https://github.com/BHI-Research/pico-jepa-v2){:target="_blank"}: an ensemble of tiny JEPA models that can beat one larger model
- [pico-JEPA](https://github.com/BHI-Research/pico-JEPA){:target="_blank"}: ultra-light JEPA models combined by voting
- [nano-JEPA](https://github.com/BHI-Research/nano-jepa){:target="_blank"}: a video JEPA you can train on a personal computer
- [nano-datasets](https://github.com/BHI-Research/nano-datasets){:target="_blank"}: builds small custom subsets of large video datasets

### Video summarization

- [Flash Video Summarization](https://github.com/javierip/flash-video-summarization){:target="_blank"}: summarization that runs faster than real time
- Open Summarization Toolbox: evaluation tools in [Python](https://github.com/BHI-Research/ost-python){:target="_blank"} and [C++](https://github.com/BHI-Research/ost){:target="_blank"}
- [OST datasets](https://github.com/BHI-Research/ost-datasets){:target="_blank"}: datasets widely used in video summarization research

### Optimization and parallel computing education

- [PSO-JAX](https://github.com/BHI-Research/PSO-JAX){:target="_blank"}: accelerated Particle Swarm Optimization built on JAX
- [Edu-PSO](https://github.com/BHI-Research/Edu-PSO){:target="_blank"}: PSO for teaching parallel processing, in Python, C++, OpenMP, CUDA, and JavaScript
- [Parallel Processing Teaching Toolkit](https://github.com/javierip/parallel-processing-teaching-toolkit){:target="_blank"}: examples and course material
