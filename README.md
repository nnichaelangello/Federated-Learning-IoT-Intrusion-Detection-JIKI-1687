# Federated Learning for Privacy-Preserving IoT Intrusion Detection under Extreme Non-IID Conditions

[![DOI](https://img.shields.io/badge/DOI-10.21609%2Fjiki.v19i1.1687-blue)](https://doi.org/10.21609/jiki.v19i1.1687)
[![Journal](https://img.shields.io/badge/Journal-JIKI%202026-green)](http://dx.doi.org/10.21609/jiki.v19i1.1687)
[![Dataset](https://img.shields.io/badge/Dataset-RT--IoT2022-orange)](https://archive.ics.uci.edu/dataset/942/rt-iot2022)

> **Published in:** *Jurnal Ilmu Komputer dan Informasi (Journal of Computer Science and Information)*, Vol. 19 No. 1 (2026), pp. 107–120

---

## Authors

**Michael Angello Qadosy Riyadi**<sup>1*</sup>, **Adinda Mariasti Dewi**<sup>2</sup>

<sup>1,2</sup> Department of Information Technology, Directorate of Surabaya Campus, Telkom University (Surabaya Campus), Surabaya 60231, Indonesia

---

## Abstract

The rapid growth of IoT devices has expanded attack surfaces, making intrusion detection critical. Traditional centralized IDS compromise privacy and strain bandwidth by requiring raw data transfer. Federated learning (FL) offers a privacy-by-design solution, enabling collaborative training across IoT clients while sharing only model updates. However, FL is highly sensitive to non-IID data. Extreme heterogeneity, prevalent in real-world IoT IDS datasets due to device-specific traffic patterns and severe class imbalances, causes significant convergence challenges and accuracy degradation.

This study benchmarks four advanced FL algorithms (**FedAvg**, **SCAFFOLD**, **FedYogi**, and **AdaFedAdam**) on the RT-IoT2022 dataset (123,117 samples, 12 attack classes) under extreme non-IID conditions (Dirichlet α = 0.01, average JSD = 0.5677, three heterogeneous clients). Using a multilayer neural network with 10-fold cross-validation nested in the FL loop, **SCAFFOLD achieves the most stable performance** (Round 100: accuracy 0.7981, F1-score 0.7451, ROC-AUC 0.9396), while FedAvg converges slowly (accuracy 0.6959). FedYogi and AdaFedAdam fail due to gradient starvation and second-moment explosion. Compared to centralized baselines (accuracy up to 1.000), FL incurs a ~20% accuracy trade-off, an acceptable cost for enhanced privacy in edge-IoT environments.

**Keywords:** Federated Learning; Privacy-Preserving; Edge-IoT; Dirichlet; Non-IID; Neural Networks

---

## Research Motivation

IoT-based botnet-driven DDoS attacks have increased more than five-fold within 12 months in some mobile networks, and global IoT endpoints may reach ~29 billion by 2030. Traditional centralized IDS require raw data aggregation at cloud servers, conflicting with GDPR and CCPA mandates, and are technically infeasible in bandwidth-constrained IoT networks (100–500 kbps in LPWAN). Existing literature suffers from a fourfold methodological gap:

1. Comparative benchmarks of advanced FL algorithms on contemporary, extreme non-IID IoT IDS datasets are scarce
2. Failure modes of adaptive optimizers (gradient starvation, second-moment explosion) under authentic IoT constraints are underexplored
3. Reproducible protocols with embedded cross-validation are rarely reported
4. Privacy-utility trade-offs in IDS contexts are seldom quantified

---

## Dataset

The RT-IoT2022 dataset is a public benchmark for IoT intrusion detection encompassing realistic network attack types.

| Property | Detail |
|---|---|
| **Total Instances** | 123,117 |
| **Features** | 83 |
| **Classes** | 12 attack types + Normal |
| **Source** | [UCI ML Repository](https://archive.ics.uci.edu/dataset/942/rt-iot2022) |

### Global Class Distribution

| Class | Count | Proportion (%) |
|---|---|---|
| ARP_poisioning | 7,750 | 6.29 |
| DDOS_Slowloris | 534 | 0.43 |
| **DOS_SYN_Hping** | **94,659** | **76.89** |
| MQTT_Publish | 4,146 | 3.37 |
| Metasploit_Brute_Force_SSH | 37 | 0.03 |
| NMAP_FIN_SCAN | 28 | 0.02 |
| NMAP_OS_DETECTION | 2,000 | 1.62 |
| NMAP_TCP_scan | 1,002 | 0.81 |
| NMAP_UDP_SCAN | 2,590 | 2.10 |
| NMAP_XMAS_TREE_SCAN | 2,010 | 1.63 |
| Thing_Speak | 8,108 | 6.59 |
| Wipro_bulb | 253 | 0.21 |

### Non-IID Partitioning via Dirichlet Distribution

Data were partitioned across **3 heterogeneous clients** using a Dirichlet distribution with concentration parameter **α = 0.01** — representing extreme heterogeneity. Statistical validation confirmed highly significant distributional differences (Chi-Square χ² = 240,827.93, df = 22, *p* = 0.00e+00; average JSD = 0.5677 > 0.5).

| Client | Samples | Proportion | Dominant Class |
|---|---|---|---|
| Client 1 | 104,160 | 84.6% | DOS_SYN_Hping (90.86%) |
| Client 2 | 3,054 | 2.5% | NMAP_OS_DETECTION (65.00%) |
| Client 3 | 15,903 | 12.9% | Thing_Speak (50.82%) + ARP_poisioning (48.64%) |

---

## Methods

### Federated Learning Algorithms

| Algorithm | Core Mechanism |
|---|---|
| **FedAvg** | Weighted average of local model parameters proportional to client dataset size |
| **SCAFFOLD** | Control variates (local *c*<sub>k</sub> and global *c*) to correct local update direction and reduce gradient variance |
| **FedYogi** | Adaptive server-side Yogi optimizer adjusting global updates based on gradient magnitude with regularization parameter τ |
| **AdaFedAdam** | Server-side Adam optimizer using first moment (*m*) and second moment (*v*) for adaptive weight updates |

### Local Model: Multilayer Neural Network Architecture

Each client trains a four-layer neural network with dropout regularization and softmax output for 12-class classification.

| Layer | Layer Type | Output Shape | Parameters |
|---|---|---|---|
| Dense (ReLU) | Dense Layer (ReLU Activation) | (None, 128) | 10,752 |
| Dropout | Dropout Layer | (None, 128) | 0 |
| Dense (ReLU) | Dense Layer (ReLU Activation) | (None, 64) | 8,256 |
| Dropout | Dropout Layer | (None, 64) | 0 |
| Dense (ReLU) | Dense Layer (ReLU Activation) | (None, 32) | 2,080 |
| Dense (Softmax) | Output Layer (Softmax Activation) | (None, 12) | 396 |

### Experimental Protocol

| Aspect | Detail |
|---|---|
| Dataset | RT-IoT2022 |
| Clients (*K*) | 3 |
| Dirichlet Parameter (α) | 0.01 |
| Communication Rounds (*T*) | 100 |
| Cross-Validation Folds (*F*) | 10 (nested in FL loop) |
| Evaluation Metrics | Accuracy, Precision, Recall, F1-Score, ROC-AUC, Log-Loss |
| Threat Model | Honest-but-curious (semi-honest) clients and aggregator |

---

## Results

### Average Performance at Rounds 1, 50, and 100 (10-Fold CV)

| Round | Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC | Log-Loss |
|---|---|---|---|---|---|---|---|
| **1** | Local | 0.3301 | 0.2988 | 0.3301 | 0.2849 | 0.6641 | 2.6621 |
| | FedAvg | 0.4030 | 0.5700 | 0.4030 | 0.4060 | 0.7453 | 2.2577 |
| | **SCAFFOLD** | **0.8040** | **0.7409** | **0.8040** | **0.7571** | **0.9440** | **0.5838** |
| | FedYogi | 0.1214 | 0.2112 | 0.1214 | 0.1332 | 0.4437 | 2.5790 |
| | AdaFedAdam | 0.0609 | 0.0672 | 0.0609 | 0.0571 | 0.4425 | 2.5941 |
| **50** | Local | 0.3364 | 0.3194 | 0.3364 | 0.2894 | 0.6552 | 2.6228 |
| | FedAvg | 0.5660 | 0.6877 | 0.5660 | 0.5845 | 0.7082 | 2.2201 |
| | **SCAFFOLD** | **0.7946** | **0.7206** | **0.7946** | **0.7372** | **0.9450** | **0.5774** |
| | FedYogi | 0.0657 | 0.3685 | 0.0657 | 0.0893 | 0.4762 | 14.7965 |
| | AdaFedAdam | 0.2729 | 0.2019 | 0.2729 | 0.2193 | 0.5329 | 2.4659 |
| **100** | Local | 0.3432 | 0.3449 | 0.3432 | 0.3021 | 0.6503 | 2.5871 |
| | FedAvg | 0.6959 | 0.6933 | 0.6959 | 0.6643 | 0.7086 | 2.1772 |
| | **SCAFFOLD** | **0.7981** | **0.7345** | **0.7981** | **0.7451** | **0.9396** | **0.5882** |
| | FedYogi | 0.0639 | 0.2838 | 0.0639 | 0.0841 | 0.4901 | 14.9096 |
| | AdaFedAdam | 0.2069 | 0.1295 | 0.2069 | 0.1465 | 0.4770 | 2.4656 |

> **Note:** FedYogi exhibits explosive log-loss divergence (14.97 at Round 100) due to second-moment explosion in β₂ estimation, particularly on sporadic gradients from rare attack classes. AdaFedAdam plateaus at suboptimal performance (<0.21 accuracy) due to failure in normalizing global updates against inter-client variance.

---

## Key Findings

- **SCAFFOLD** is the most robust algorithm, maintaining stable performance from early rounds through effective control-variate-based mitigation of client drift. Its high ROC-AUC (≥ 0.9396) confirms strong discriminative ability suitable for edge-IoT deployment.
- **FedAvg** demonstrates slow but reliable convergence, with substantial improvement after Round 50 — confirming practicality in bandwidth-constrained systems where convergence latency is tolerable.
- **FedYogi and AdaFedAdam systematically fail** under extreme non-IID IoT conditions: FedYogi suffers gradient starvation and second-moment explosion from rare-class sparse gradients; AdaFedAdam becomes trapped in suboptimal plateaus due to failure in normalizing inter-client variance.
- **Local models fail to surpass basic generalization thresholds**, remaining confined to local distribution bias (e.g., over-reliance on DOS_SYN_Hping), confirming that cross-client knowledge aggregation via FL is essential.
- **FL incurs a ~20% accuracy gap** compared to centralized baselines (up to 1.000 accuracy), an acceptable trade-off for strict privacy-by-design, GDPR compliance, and bandwidth reduction in edge-IoT environments.

---

## Comparison with Centralized State-of-the-Art on RT-IoT2022

| Study | Year | Approach | Accuracy | Privacy-Preserving |
|---|---|---|---|---|
| [QAE-based lightweight IDS] | 2023 | Quantized Autoencoder + Zeek flow | 0.9840 | No |
| [Feature-selection + ML] | 2024 | Feature-selection pipeline + classifiers | 0.9640 | No |
| [SVM/KNN/NB/DT] | 2024 | Statistical ML (KNN best) | 0.9974 | No |
| [Semi-supervised + entropy filtering] | 2025 | Semi-supervised DT | 1.0000 | No |
| [RegNet hybrid DL] | 2025 | Cosine similarity + RegNet | 0.9836 | No |
| **This Study (SCAFFOLD)** | **2026** | **Federated Learning** | **0.7981** | **Yes** |

---

## Limitations and Future Work

This study acknowledges the following limitations:

1. **Client scale:** Only 3 clients were used; large-scale IoT networks may involve heterogeneous dropout, latency, and energy constraints not captured here.
2. **Single dataset:** Reliance on RT-IoT2022 may introduce bias toward specific attack patterns and limits generalization to zero-day or evolving threats.
3. **Synchronous communication assumption:** Real-world effects of stragglers, packet loss, and low-power device energy consumption are not modeled.
4. **Absence of formal privacy mechanisms:** Vanilla FL transmits model weights without differential privacy, secure multi-party computation, or homomorphic encryption, leaving residual vulnerability to inference attacks on gradients.

Recommended directions for future research include: evaluating SCAFFOLD on 50–100 clients with simulated random dropout and network latency; integrating personalization techniques (FedPer, client clustering) and synthetic data augmentation (CTGAN, SMOTE-FL) for minority clients; developing hybrid FedAvg–SCAFFOLD strategies with dynamic drift-based switching; cross-dataset validation on CIC-IDS2018, UNSW-NB15, and Edge-IIoTset; and robustness testing against adversarial attacks (model poisoning, backdoors) and concept drift in real-time data streams.

---

## Citation

If you use this work, please cite the paper and/or this repository:

### Paper (APA)

> Riyadi, M. A. Q., & Dewi, A. M. (2026). Federated Learning for Privacy-Preserving IoT Intrusion Detection under Extreme Non-IID Conditions. *Jurnal Ilmu Komputer dan Informasi (Journal of Computer Science and Information)*, *19*(1), 107–120. https://doi.org/10.21609/jiki.v19i1.1687

### Paper (BibTeX)

```bibtex
@article{riyadi2026iotids,
  title     = {Federated Learning for Privacy-Preserving IoT Intrusion Detection under Extreme Non-IID Conditions},
  author    = {Riyadi, Michael Angello Qadosy and Dewi, Adinda Mariasti},
  journal   = {Jurnal Ilmu Komputer dan Informasi (Journal of Computer Science and Information)},
  volume    = {19},
  number    = {1},
  pages     = {107--120},
  year      = {2026},
  doi       = {10.21609/jiki.v19i1.1687},
  url       = {https://doi.org/10.21609/jiki.v19i1.1687}
}
```

### Repository (BibTeX)

```bibtex
@misc{nnichaelangello2026iotids,
  author       = {Riyadi, Michael Angello Qadosy and Dewi, Adinda Mariasti},
  title        = {Federated Learning IoT Intrusion Detection {JIKI}-1687},
  year         = {2026},
  publisher    = {GitHub},
  howpublished = {\url{https://github.com/nnichaelangello/Federated-Learning-IoT-Intrusion-Detection-JIKI-1687}},
  note         = {Source code for: Federated Learning for Privacy-Preserving IoT Intrusion Detection under Extreme Non-IID Conditions. DOI: 10.21609/jiki.v19i1.1687}
}
```

---

## License

This repository is associated with a published academic work. Please refer to the journal's licensing terms at [https://jiki.cs.ui.ac.id](https://jiki.cs.ui.ac.id) and cite appropriately when using any materials from this work.
