# Hi, I'm Finn
My goal is to turn AI research into reliable, practical software, building on my background in medical imaging and deep learning. As Head of AI at [FUSE-AI](https://fuse-ai.de/ueber-uns), I lead the technical development of AI software for radiology. I consider clinical evidence and regulatory requirements throughout development, from designing the first experiments to deploying software in clinical settings.

Previously, as a Data Scientist in [HUK-COBURG’s Data Analytics program](https://www.huk.de/da), I trained fraud detection models for long-term care claims and built SQL pipelines for large claims datasets. Furthermore, I implemented and evaluated vision-language models to read medical and insurance documents and extract structured information in a local, privacy-aware setup.

During my PhD at [MTEC (TUHH)](https://mtec.et8.tuhh.de), I worked with an industry partner, [jung diagnostics](https://jung-diagnostics.com/index.html), and developed diffusion models to detect anomalies in brain MRI without training on annotated lesions. Furthermore, I developed solutions for computer vision problems such as object detection, segmentation, classification or regression in medical imaging modalities. 

I'm also interested in language and vision-language models, retrieval systems, and building agents for recurring tasks in my own workflows, relying on local models or cloud APIs.

[LinkedIn](https://www.linkedin.com/in/finntobe) · [Google Scholar](https://scholar.google.com/citations?user=cTxtesYAAAAJ&hl=en) · [PhD thesis](https://doi.org/10.15480/882.16421)

## Projects and open source

- **[ChatCV](https://github.com/FinnBehrendt/ChatCV):** A résumé assistant for Q&A and job-fit analysis using retrieval-augmented generation (RAG). I use it to experiment with retrieval, evaluation, and running the same application with local or hosted models.
- **[MONAI](https://github.com/Project-MONAI/MONAI):** I added optional conditioning inputs to the patch, slice, and sliding-window inferers. The change shipped in [MONAI 1.5.1](https://github.com/Project-MONAI/MONAI/releases/tag/1.5.1). [Pull request](https://github.com/Project-MONAI/MONAI/pull/8400)

### Local LLM Lab

I run a small (but growing) local AI infrastructure to experiment with LLM inference, agentic workflows, and model evaluation across different hardware and serving backends.

| Hardware | Inference stack |
| --- | --- |
| MacBook M2 · 32 GB unified memory | MLX, llama.cpp, Ollama, vLLM-Metal |
| Local server · NVIDIA RTX 3090 Ti · 24 GB VRAM | CUDA, Basalt, llama.cpp, Ollama, vLLM |

I'm particularly interested in:
- Inference performance across NVIDIA GPUs and Apple Silicon
- Quantization, KV caching, and concurrent/batched inference
- Integrating locally hosted models into agentic and RAG systems
- Evaluating local models against commercial frontier models

I'm currently working on reproducible benchmarks comparing inference performance and model behavior across local and hosted setups.

## Selected publications

- **[A Review of Deep Learning-Based Unsupervised Anomaly Detection in Brain MRI](https://doi.org/10.1016/j.media.2026.104076)** · *Medical Image Analysis*, 2026 · [Companion repository](https://github.com/FinnBehrendt/Unsupervised-Anomaly-Detection-in-Brain-MRI)
- **[Guided Reconstruction with Conditioned Diffusion Models for Unsupervised Anomaly Detection in Brain MRIs](https://doi.org/10.1016/j.compbiomed.2025.109660)** · *Computers in Biology and Medicine*, 2025 · [Code](https://github.com/FinnBehrendt/Conditioned-Diffusion-Models-UAD)
- **[Leveraging the Mahalanobis Distance to Enhance Unsupervised Brain MRI Anomaly Detection](https://papers.miccai.org/miccai-2024/458-Paper1502.html)** · MICCAI 2024 · [Code](https://github.com/FinnBehrendt/Mahalanobis-Unsupervised-Anomaly-Detection)
- **[Combining Reconstruction-Based Unsupervised Anomaly Detection with Supervised Segmentation for Brain MRIs](https://proceedings.mlr.press/v250/behrendt24a.html)** · MIDL 2024 · [Code](https://github.com/FinnBehrendt/Supervised-Anomaly-Detection-with-Diffusion-Models) · [Oral presentation video](https://www.youtube.com/watch?v=27FOGfwgCL8&t=29589s)
- **[Diffusion Models with Ensembled Structure-Based Anomaly Scoring for Unsupervised Anomaly Detection](https://arxiv.org/abs/2403.14262)** · IEEE ISBI 2024 · [Code](https://github.com/FinnBehrendt/Ensembled-SSIM-for-Unsupervised-Anomaly-Detection) 
- **[Patched Diffusion Models for Unsupervised Anomaly Detection in Brain MRI](https://proceedings.mlr.press/v227/behrendt24a.html)** · MIDL 2023 · [Code](https://github.com/FinnBehrendt/patched-Diffusion-Models-UAD)

## Awards and challenges

- **MICCAI 2024:** [Outstanding Reviewer Award](https://miccai.org/conference-awards/miccai-outstanding-reviewer-award/).
- **MOOD 2024:** Won the **5-Year GOAT Prize** in the pixel-level task and placed **2nd** in the 2024 anomaly localization track. [Challenge](https://zenodo.org/records/10991107)
- **MIDRC mRALE Mastermind (2023):** **3rd place** in COVID severity prediction from chest X-rays. Cash prize: **$7,000**. [Challenge repository](https://github.com/MIDRC/MIDRC_Grand_Challenges/tree/main/Challenge_2023_mRALE%20Mastermind) · [Submission description](https://github.com/MIDRC/MIDRC_Grand_Challenges/blob/main/Challenge_2023_mRALE%20Mastermind/Winning%20Challenge%20Submissions/third_place_algorithm_description.md) · [Webinar presentation](https://www.youtube.com/watch?v=uuR4q38Qhdo&t=1108s)
- **NODE21:** **1st place** in the lung nodule detection track. Prize: **$5,000 in AWS credits**. [Winning submission](https://github.com/FinnBehrendt/node21-submit) · [Challenge repository](https://github.com/DIAGNijmegen/node21) · [Method paper (Scientific Reports, 2023)](https://www.nature.com/articles/s41598-023-37270-2) · [Challenge paper (IEEE TMI, 2024)](https://doi.org/10.1109/TMI.2024.3382042)
- **MIDRC ThoraxAI / COVIDx (2022):** **3rd place** in COVID classification from chest X-rays. Cash prize: **$1,500**. [Challenge repository](https://github.com/MIDRC/MIDRC_Grand_Challenges/tree/main/Challenge_2022_COVIDx) · [Submission description](https://github.com/MIDRC/MIDRC_Grand_Challenges/blob/main/Challenge_2022_COVIDx/Winning%20Challenge%20Submissions/third_place_algorithm_description.md)
