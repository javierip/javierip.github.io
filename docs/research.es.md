---
hide:
  - navigation
---

# Investigación

La investigación de Javier Iparraguirre con el grupo **[BHI-Research](https://bhi-research.github.io/){:target="_blank"}** apunta a una pregunta práctica: ¿cómo puede la IA avanzada comprender video **sin** modelos enormes ni centros de datos? El grupo trabaja en tres líneas relacionadas:

* **Modelos de mundo pequeños y eficientes (JEPA):** Las Joint-Embedding Predictive Architectures, como [nano-JEPA](https://github.com/BHI-Research/nano-jepa){:target="_blank"} y [pico-JEPA](https://github.com/BHI-Research/pico-JEPA){:target="_blank"}, aprenden prediciendo en un espacio de representaciones compacto en lugar de reconstruir píxeles, lo que mantiene bajo el costo de cómputo.
* **Comprensión de video y multimodal:** Clasificación y resumen de video, y trabajo en curso que combina señales de movimiento y audio para guiar modelos de video autosupervisados.
* **Entrenamiento en hardware cotidiano:** Métodos y herramientas que hacen que el entrenamiento sea estable y práctico en una sola GPU de consumo de 6–8 GB de memoria.

Su investigación también abarca la **optimización y la computación de alto rendimiento**, desde el procesamiento multinúcleo hasta la optimización por enjambre de partículas acelerada ([PSO-JAX](https://github.com/BHI-Research/PSO-JAX){:target="_blank"}), junto con material abierto para enseñar computación paralela (ver [Proyectos de código abierto](#proyectos-de-codigo-abierto)).

A continuación, trabajos seleccionados, del más reciente al más antiguo. Ir a [Publicaciones](#publicaciones) o a [Proyectos de código abierto](#proyectos-de-codigo-abierto). La lista completa está en [Google Scholar](https://scholar.google.com/citations?user=PNNFrAQAAAAJ&hl=es&view_op=list_works&sortby=pubdate){:target="_blank"} y en [alphaXiv](https://www.alphaxiv.org/@javier-iparraguirre){:target="_blank"}. La mayor parte fue realizada junto a sus colegas de BHI-Research.

## Publicaciones

### 2026

**pico-JEPA v2: ¿Cuándo Superan Muchos Modelos Pequeños a Uno Grande?**  
A. Rostagno, J. Iparraguirre, R. Briatore, A. González, S. Aggio  
*CACIC 2026*, XXXII Congreso Argentino de Ciencias de la Computación, Concepción del Uruguay, Argentina  
[Página del proyecto](https://bhi-research.github.io/pico-jepa-v2/){:target="_blank"} · [Artículo (ES)](https://github.com/BHI-Research/pico-jepa-v2/blob/main/paper/paper_pico-JEPA-v2.pdf){:target="_blank"} · [Presentación (EN)](https://github.com/BHI-Research/pico-jepa-v2/blob/main/slides/pico-JEPA-v2_CACIC-2026-presentation_EN.pdf){:target="_blank"} · [Presentación (ES)](https://github.com/BHI-Research/pico-jepa-v2/blob/main/slides/pico-JEPA-v2_CACIC-2026-presentation_ES.pdf){:target="_blank"} · [Código](https://github.com/BHI-Research/pico-jepa-v2){:target="_blank"}

### 2025

**pico-JEPA: Comprendiendo el Video con Modelos Ultra-Ligeros y la Sabiduría Colectiva**  
A. Rostagno, J. Iparraguirre, G. Friedrich, S. Aggio, R. Briatore, L. Tobio, D. Coca  
*CACIC 2025*, XXXI Congreso Argentino de Ciencias de la Computación, Viedma, Argentina  
[Artículo (ES)](https://github.com/BHI-Research/pico-JEPA/blob/main/publications/pico-JEPA-paper-ES.pdf){:target="_blank"} · [Presentación (EN)](https://github.com/BHI-Research/pico-JEPA/blob/main/publications/pico-JEPA-presentation-EN.pdf){:target="_blank"} · [Presentación (ES)](https://github.com/BHI-Research/pico-JEPA/blob/main/publications/pico-JEPA-presentation-ES.pdf){:target="_blank"} · [Código](https://github.com/BHI-Research/pico-JEPA){:target="_blank"}

### 2024

**nano-JEPA: Democratizing Video Understanding with Personal Computers**  
A. Rostagno, J. Iparraguirre, J. Ermantraut, L. Tobio, S. Foissac, S. Aggio, G. Friedrich  
*WASI 2024*, XXV Workshop Agentes y Sistemas Inteligentes, CACIC 2024  
[Artículo](https://drive.google.com/file/d/11vOMCMP7_4FWqvXLhkEkX-7KgNgwdsij/view){:target="_blank"} · [Código](https://github.com/BHI-Research/nano-jepa){:target="_blank"}

### 2019

**An Open Source Quantitative Evaluation Framework for Automatic Video Summarization Algorithms**  
L. Balmaceda, A. I. Díaz, A. Rostagno, S. L. Aggio, A. Blanco, J. Iparraguirre  
*SAIV 2019*, I Simposio Argentino de Imágenes y Visión, 48 JAIIO, Salta, Argentina  
[Artículo](http://sedici.unlp.edu.ar/handle/10915/89188){:target="_blank"} · [Código](https://github.com/BHI-Research/ost-python){:target="_blank"}

**Accelerated Particle Swarm Optimization with Explicit Consideration of Model Constraints**  
L. Damiani, A. I. Díaz, J. Iparraguirre, A. M. Blanco  
*Cluster Computing*, Springer  
[Artículo](https://doi.org/10.1007/s10586-019-02933-1){:target="_blank"}

### 2013

**Speeded-Up Video Summarization Based on Local Features**  
J. Iparraguirre, C. A. Delrieux  
*IEEE International Symposium on Multimedia (ISM 2013)*  
[Artículo](https://doi.org/10.1109/ISM.2013.70){:target="_blank"} · [Código](https://github.com/javierip/flash-video-summarization){:target="_blank"}

### 2010 · Libro

**Making Computing More Efficient Based on New Hardware Architectures: A Multi-core Processing Approach**  
J. Iparraguirre  
VDM Verlag Dr. Müller  
[Amazon](https://www.amazon.com/dp/3639178513){:target="_blank"}

## Proyectos de código abierto

### Comprensión de video con modelos pequeños

- [pico-JEPA v2](https://github.com/BHI-Research/pico-jepa-v2){:target="_blank"}: un ensamble de modelos JEPA diminutos que puede superar a un modelo más grande
- [pico-JEPA](https://github.com/BHI-Research/pico-JEPA){:target="_blank"}: modelos JEPA ultraligeros combinados por votación
- [nano-JEPA](https://github.com/BHI-Research/nano-jepa){:target="_blank"}: un JEPA de video que se puede entrenar en una computadora personal
- [nano-datasets](https://github.com/BHI-Research/nano-datasets){:target="_blank"}: genera subconjuntos personalizados de grandes conjuntos de datos de video

### Resumen de video

- [Flash Video Summarization](https://github.com/javierip/flash-video-summarization){:target="_blank"}: resumen de video más rápido que el tiempo real
- Open Summarization Toolbox: herramientas de evaluación en [Python](https://github.com/BHI-Research/ost-python){:target="_blank"} y [C++](https://github.com/BHI-Research/ost){:target="_blank"}
- [OST datasets](https://github.com/BHI-Research/ost-datasets){:target="_blank"}: conjuntos de datos muy usados en investigación sobre resumen de video

### Optimización y enseñanza de computación paralela

- [PSO-JAX](https://github.com/BHI-Research/PSO-JAX){:target="_blank"}: optimización por enjambre de partículas (PSO) acelerada con JAX
- [Edu-PSO](https://github.com/BHI-Research/Edu-PSO){:target="_blank"}: PSO como herramienta para enseñar procesamiento paralelo, en Python, C++, OpenMP, CUDA y JavaScript
- [Parallel Processing Teaching Toolkit](https://github.com/javierip/parallel-processing-teaching-toolkit){:target="_blank"}: ejemplos y material de cátedra
