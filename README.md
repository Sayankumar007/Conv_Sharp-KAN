# Sharp-KAN: A Sharpness-Aware Approach for Stabilizing Convolutional Kolmogorov–Arnold Networks via Loss Landscape Analysis

**Sayan Kumar Bhowmick**, **Soham Sarkar**, **Asit Barman**,  
**Swalpa Kumar Roy**, **Sankhayan Choudhury**, **Paramartha Dutta**

---

## 📄 Paper

This repository accompanies the paper:

> **Sharp-KAN: A Sharpness-Aware Approach for Stabilizing Convolutional Kolmogorov–Arnold Networks via Loss Landscape Analysis**

The work introduces **Convolutional Sharp-KAN**, a curvature-aware training framework designed to improve generalization of Convolutional Kolmogorov-Arnold Networks (KANs) and stabilize them under noisy optimization landscapes.

🚧 **Note:** The full source code and experimental designs will be released publicly after the publication of the paper.

---

## 🧠 Abstract

Modern deep learning systems require classifier architectures that remain stable and scalable as model depth increases. Kolmogorov–Arnold Networks (KANs) offer expressive functional representations by replacing linear weights with learnable spline functions; however, their optimization can become unstable when integrated with deep convolutional backbones. In this work, we propose **Sharp-KAN**, a training framework that stabilizes KAN-based classifiers by utilizing components of Sharpness-Aware Minimization (SAM) to control the loss landscape curvature during optimization. This approach is applied to CNN-based vision models by replacing the conventional linear classifier with a Sharp-KAN module. Experiments on **SVHN**, **CIFAR-10**, and **CIFAR-100** demonstrate consistent performance improvements across varying classifier depths andbackbone architectures. Empirical analyses further reveal improved optimization stability, reduced sensitivity to depth scaling, and favorable loss landscape geometry. Complementary theoretical analysis shows that spline-based functional edges in KAN architectures can induce high-curvature directions in the parameter space, explaining the effectiveness of sharpness-aware optimization. These results position Sharp-KAN as a principal approach for sharpness-aware functional representation learning, highlighting the functional neural networks as a potential alternative for advancing scalable and robust deep vision models.

---

## 📊 Benchmarks

Experiments are conducted on:

- **CIFAR-10**
- **CIFAR-100**
- **SVHN**

Evaluation includes accuracy, precision, recall, f1, ablation studies with curvature and flatness analysis.

---
<!-- 
## 🖼 Graphical Abstract

![Graphical Abstract](url)

--- 
-->

## 📎 Citation

Citation details will be updated upon publication.

---

## 📬 Contact

**Sayan Kumar Bhowmick**  
M.Tech., Department of Computer Science and Engineering  
University of Calcutta, Kolkata, India  
📧 sayankr.contact@gmail.com

---

## 🔓 Code Availability

The complete implementation, training scripts, evaluation framework, and flatness analysis utilities will be released after the paper is officially published.

Stay tuned.
