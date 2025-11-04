

<h1 align="center">Awesome-Affordance-Dataset</h1>
<p align="center">
    <b> A Curated List of Datasets and Resources for Affordance Learning and Beyond</b>
</p>


<p align="center">
  <a href="https://github.com/wulin97/Awesome-Affordance-Dataset" target='_blank'>
    <img src="https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg">
  </a>
  <a href="https://opensource.org/licenses/MIT" target='_blank'>
    <img src="https://img.shields.io/badge/License-MIT-green.svg">
  </a>
</p>

---

## 🔥 News

> 📢 This list is **actively maintained**, and community contributions are always appreciated!  
> Feel free to [open a pull request](https://github.com/wulin97/Awesome-Affordance-Dataset/pulls) if you find any relevant papers.
---
## 🌟 Introduction
This repository offers a **comprehensive and up-to-date collection** of research papers on **Affordance Learning**.

> As robots(Embodied Agents) are increasingly integrated into real-world applications, their ability to manipulate objects is increasingly in demand, and affordance describes where and how to interact with objects.
---
## 📕 Dataset
### 🤖 3D Affordance Dataset
* **3D AffordanceNet**: A Benchmark for Visual Object Affordance Understanding (CVPR2021) </br>
[[Paper](https://openaccess.thecvf.com/content/CVPR2021/papers/Deng_3D_AffordanceNet_A_Benchmark_for_Visual_Object_Affordance_Understanding_CVPR_2021_paper.pdf)][[Homepage](https://andlollipopde.github.io/3D-AffordanceNet/)]</br>
*a benchmark of 23k shapes from 23 semantic object categories, annotated with 18 affordance categories. There are three benchmarking tasks for evaluating visual affordance understanding, including full-shape, partial-view and rotation-invariant affordance estimations.*

* **PIAD**: Grounding 3D Object Affordance from 2D Interactions in Images (ICCV23) </br>
[[Paper](https://openaccess.thecvf.com/content/ICCV2023/papers/Yang_Grounding_3D_Object_Affordance_from_2D_Interactions_in_Images_ICCV_2023_paper.pdf)][[Homepage](https://github.com/yyvhang/IAGNet?tab=readme-ov-file#4)]</br>
*a point-image affordance dataset for grounding 3D object affordance from 2D interactions in images*

* **LASO**: Language-guided Affordance Segmentation on 3D Object (CVPR2024) </br>
[[Paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Li_LASO_Language-guided_Affordance_Segmentation_on_3D_Object_CVPR_2024_paper.pdf)][[Homepage](https://github.com/yl3800/laso)]</br>
*a dataset comprising 19,751 point-question pairs, covering 8434 object shapes and 870 expert-crafted questions.*

* **OpenAD**: Open-Vocabulary Affordance Detection in 3D Point Clouds (IROS 2023, Best Overall and Best Student Paper Awards Finalist) </br>
[[Paper](https://openreview.net/pdf/f98e0268b6036abddd0ec396e25a7b9f37dc1617.pdf)][[Homepage](https://openad2023.github.io/)]</br>
*Built upon 3D AffordanceNet, the dataset extends the label space with 18 additional affordance classes and a background category, resulting in 37 affordance labels for evaluating zero-shot generalization.*

### 🤖 2D Affordance Dataset

* **AGD20K**: Grounded Affordance from Exocentric View (CVPR 2022 & IJCV 2023) </br>
[[Paper](https://openaccess.thecvf.com/content/CVPR2022/papers/Luo_Learning_Affordance_Grounding_From_Exocentric_Images_CVPR_2022_paper.pdf)][[Homepage](https://github.com/lhc1224/Cross-View-AG?tab=readme-ov-file#4)]</br>
*an affordance grounding dataset constructed by collecting and labeling over 20K images from affordance categories*

### 🤖 2D Affordance Dataset

### Part segmentation Dataset

* **PartNet**: A Large-scale Benchmark for Fine-grained and Hierarchical Part-level 3D Object Understanding (CVPR 2019) </br>
[[Paper](https://openaccess.thecvf.com/content_CVPR_2019/papers/Mo_PartNet_A_Large-Scale_Benchmark_for_Fine-Grained_and_Hierarchical_Part-Level_3D_CVPR_2019_paper.pdf)][[Homepage](cs.stanford.edu/~kaichun/partnet/)]</br>
*a consistent, large-scale dataset of 3D objects annotated with fine-grained, instance-level, and hierarchical 3D part information*

* **PartNeXt**: A Next-Generation Dataset for Fine-Grained and Hierarchical 3D Part Understanding (NeurIPS 2025 DB Track) </br>
[[Paper](https://authoritywang.github.io/partnext/static/assets/NeuripsDB25_PartNeXt_PenghaoWang.pdf)][[Homepage](https://authoritywang.github.io/partnext/)]</br>
*a next-generation dataset addressing these gaps with over 23,000 high-quality, textured 3D models annotated with fine-grained, hierarchical part labels across 50 categories*

## Emerging Works

### with Visual Foundation Model
* **GEAL**: Generalizable 3D Affordance Learning with Cross-Modal Consistency (CVPR 2024) </br>
[[Paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Lu_GEAL_Generalizable_3D_Affordance_Learning_with_Cross-Modal_Consistency_CVPR_2025_paper.pdf)][[Homepage](https://dylanorange.github.io/projects/geal/)]</br>
*a novel framework designed to enhance the generalization and robustness of 3D affordance learning by leveraging large-scale pre-trained 2D models and Gaussian splatting*

* Unlocking 3D Affordance Segmentation with 2D Semantic Knowledge (arXiv 2025) </br>
[[Paper](https://arxiv.org/pdf/2510.08316)][[Homepage](https://arxiv.org/abs/2510.08316)]</br>

### with Generative Model
* **DAG**: Unleash the Potential of Diffusion Model for Open-Vocabulary 3D Affordance Grounding (arXiv 2025) </br>
[[Paper](https://arxiv.org/pdf/2508.01651)][[Homepage](https://zhangzhh.cn/DAG_page/)]</br>

### with Large Language Model
* **Affordance-R1**:Reinforcement Learning for Generalizable Affordance Reasoning in Multimodal Large Language Model (arXiv 2025) </br>
[[Paper](https://arxiv.org/pdf/2508.06206)][[Homepage](https://arxiv.org/abs/2508.06206)]</br>
*a novel framework designed to enhance the generalization and robustness of 3D affordance learning by leveraging large-scale pre-trained 2D models and Gaussian splatting*

* **3D-AffordanceLLM**: Harnessing Large Language Models for Open-Vocabulary Affordance Detection in 3D Worlds (ICLR 2025) </br>
[[Paper](https://arxiv.org/pdf/2502.20041)][[Homepage](https://arxiv.org/abs/2502.20041)]</br>


---

## 🎉 Contributing
⭐ Help us grow this repository! If you know any valuable works we’ve missed, don’t hesitate to contribute — every suggestion makes a difference!

We welcome and appreciate all contributions! Here’s how you can help:

- 📄 **Add or Update a Paper**  
  Contribute by adding a new work or improving details of an existing one. Please consider the most appropriate category for the work.

- ✍️ **Use Consistent Formatting**  
  Follow the format of the existing entries to maintain clarity and consistency across the list.

- 💡 **Explain Your Edit (Optional)**  
  A short note on why you think the work deserves to be added or updated is appreciated and helps maintainers process your PR faster.

> **✅ Don't worry about getting everything perfect!**  
> Minor mistakes are totally fine — we’ll help fix them. What matters most is your contribution. Let's highlight your awesome work together!

---
## Acknowledgement
Thanks for the wonderful projects: [Awesome-Video-Datasets](https://github.com/xiaobai1217/Awesome-Video-Datasets) and [Awesome-Affordance-Learning](https://github.com/hq-King/Awesome-Affordance-Learning). This project is built upon them.

## 📄 License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).
