# MIA-Prompt# MIA-Prompt
Modality-Missing-Aware Instance-Adaptive Prompt Learning for Multimodal Remote Sensing Semantic Segmentation

## Abstract
Missing modalities caused by sensor limitations, adverse weather, and asynchronous acquisition remain a major challenge for multimodal remote sensing semantic segmentation. To address this issue, we propose Modality-missing-aware Instance-Adaptive Prompt learning (MIA-Prompt), a parameter-efficient framework for robust multimodal semantic segmentation in the presence of modality absence. Specifically, we design modality-missing-aware prompts to accommodate different modality-availability patterns during both training and inference. Moreover, a lightweight adapter module is integrated into the early stage of the backbone to generate input-adaptive prompts from internal feature maps, thereby avoiding purely random prompt initialization and enhancing sample-specific adaptation. To further strengthen the interaction between prompts and visual features under incomplete observations, we develop a Fourier-guided prompt-to-image interaction module, which exploits frequency-domain cues to facilitate robust cross-modal feature compensation. Experiments on three multimodal remote sensing datasets demonstrate that MIA-Prompt outperforms competitive methods under different missing-modality settings. On the Hunan dataset, MIA-Prompt introduces fewer than 0.2M tunable parameters, accounting for less than 1\% of the backbone parameters, while achieving favorable segmentation performance. These results indicate the effectiveness and parameter efficiency of the proposed method.

## Data Link
https://drive.google.com/drive/folders/1PnuCwc9236JQmZn7Se4pIJgXeA4GX2do?usp=sharing

## How to Use

1. Download the dataset from the provided link.
2. The dataset is structured with separate directories for optical, and SAR images, along with corresponding labels for each modality.
3. Use the images for training and evaluating multimodal semantic segmentation algorithms.

---
We hope this dataset supports further research in multimodal remote sensing and contributes to the development of robust semantic segmentation models in inconsistent resolution settings!
