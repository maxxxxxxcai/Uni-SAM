# Uni-SAM: Adapting Segment Anything Model for Domain Generalization in Medical Image Segmentation (Submitted to TMI)

This work is developed by:

- **Zhuotong Cai** (Institute of Artificial Intelligence and Robotics, Xi'an Jiaotong University )
- **Jingmin Xin** (Institute of Artificial Intelligence and Robotics, Xi'an Jiaotong University)
- **Jiayi Wu** (Institute of Artificial Intelligence and Robotics, Xi'an Jiaotong University)
- **Nanning Zheng** (Institute of Artificial Intelligence and Robotics, Xi'an Jiaotong University)
- **Chenyu You** ( Department of Applied Mathematics & Statistics and Department of Computer Science, Stony Brook University)


# Abstract
Domain generalization is essential for medical image segmentation under distribution shifts, enabling models trained on limited source domains to perform robustly in unseen clinical environments. Although foundation models such as the Segment Anything Model (SAM) show strong generalization ability in computer vision, their direct adaptation to medical imaging remains challenging due to modality gaps, anatomical complexity, and the reliance on manual prompts, leading to degraded and inconsistent performance across diverse clinical settings.
Here, we present \textsc{Uni-SAM}, a SAM-based framework for unified domain generalization in medical image segmentation that supports both single-source and multi-source scenarios. We introduce {Spectral-Aware Adapter} that adaptively enriches appearance diversity across modalities while injecting structure-aware high-frequency information to enhance anatomical boundary delineation. In parallel, an adaptive scaling mechanism further dynamically modulates the adapter’s contribution across varying target distributions. To eliminate the dependence on manual prompts, we propose Self-Distilled Confident Prompting, which utilizes a teacher–student mask decoder to automatically generate reliable prompts and applies an uncertainty-aware distillation loss to enforce consistency within high-confidence regions, thereby improving robustness and reliability.
Extensive experiments on two public cross-domain medical segmentation benchmarks demonstrate that Uni-SAM achieves consistent and substantial improvements over state-of-the-art domain generalization methods in both single-source and multi-source settings.
