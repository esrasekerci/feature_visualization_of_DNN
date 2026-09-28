# Feature Visualization of Deep Neural Networks

## Overview

Deep neural network interpretability framework for visualizing the features learned by image-classification models. Uses gradient-based activation maximization to synthesize input images that strongly activate selected network units and compares the internal representations learned by convolutional and transformer-based architectures.

## Methodology

**Phase 1: Feature Visualization Foundations**
- Investigated activation maximization as a method for interpreting learned representations
- Generated synthetic inputs by optimizing image pixels through gradient ascent
- Examined how features evolve from low-level visual patterns to higher-level semantic representations across network depth

**Phase 2: CNN and Vision Transformer Visualization**
- Applied feature visualization to ImageNet-trained ResNet and Vision Transformer models
- Optimized class-specific activation objectives for selected ImageNet categories
- Compared representations learned by convolution-based and attention-based architectures

**Phase 3: Visualization Regularization**
- Applied random image transformations during optimization to improve robustness
- Used L2 regularization to suppress extreme pixel values and reduce optimization artifacts
- Extended the pipeline to multiple class indices with early stopping

**Phase 4: Cross-Model Evaluation**
- Evaluated activation-maximized images across different neural-network architectures
- Compared visualizations generated with and without augmentation
- Investigated whether synthesized features remain meaningful when transferred between ResNet and ViT models

## Files

| File / Directory | Purpose |
|------|---------|
| `phase1/` | Initial feature-visualization and activation-maximization experiments |
| `phase2/` | Extended model and visualization experiments |
| `phase3/` | Multi-class visualization and regularized optimization experiments |
| `phase4/` | Cross-model evaluation and comparative analysis |
| `MMI727_Term_Project.pdf` | Complete project report, methodology, experiments, and discussion |

## Results

- **Core Method:** Activation maximization exposes visual patterns associated with selected network outputs
- **Architecture Comparison:** ResNet and Vision Transformer models develop different internal visual representations
- **Regularization:** Random transformations and L2 regularization improve the interpretability and robustness of synthesized images
- **Cross-Evaluation:** Testing generated images on another architecture provides insight into the transferability of learned features
- **Interpretability Insight:** Representations become increasingly complex and class-specific at deeper network stages

## Technical Stack

**Language:** Python  
**Frameworks/Libraries:** PyTorch, torchvision, NumPy, Matplotlib, PIL  
**Models:** ResNet, Vision Transformer (ViT-B/16)  
**Dataset:** ImageNet classes and generated activation-maximization images

## Limitations

Activation maximization reveals inputs that strongly excite selected network outputs but does not provide a complete explanation of individual predictions. Generated visualizations are sensitive to initialization, optimization settings, regularization, augmentation strategy, and the selected model layer. Comparisons between CNNs and Vision Transformers are also affected by their fundamentally different architectures and internal representations.
