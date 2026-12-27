# 6G Radio AI Wireless Algorithms for RAN Operations: Research Reference

**Scope:** Investigation notes on AI in the 6G (IMT-2030) Radio Access Network: algorithms, evidence, standardization, compute, and a plan for independent research.

**Main source document:** Mårten Sundberg, Ericsson Research, *"6G – The first generation with an AI air interface?"*, SweWIN, 2025-10-13 ([PDF in this repository](<Will 6G be the first generation with an AI air interface (SweWIN, 2025-10-13).pdf>)).

**Last updated:** 2026-12-27

### How to read the evidence tags

| Tag | Meaning | How far to trust it |
|---|---|---|
| **[PDF p.N]** | Stated on page N of the Ericsson talk | One vendor's view, October 2025 |
| **[READ p.N]** | Value read by eye from a chart on page N | Approximate; do not cite as exact |
| **[S1]–[S9]** | External source, listed in [Section 10](#10-references) | See the note beside each source |
| **[GEN]** | General engineering knowledge | Confirm before citing |
| **[BASE]** | Claim from the original version of this file, no source attached | Hypothesis until sourced |

### Contents

1. [Summary and 6G targets](#1-summary-and-6g-targets)
2. [Core concepts](#2-core-concepts)
3. [Layer-by-layer AI algorithms](#3-layer-by-layer-ai-wireless-algorithms)
4. [Evidence by use case](#4-evidence-by-use-case)
5. [3GPP standardization roadmap](#5-3gpp-standardization-roadmap-release-19-release-20--toward-release-21)
6. [Hardware and compute](#6-ai-ran-hardware--compute-architecture)
7. [Challenges and mitigations](#7-key-engineering-challenges--mitigations)
8. [Independent research plan](#8-independent-research-plan) (with workflow diagram)
9. [Glossary](#9-glossary)
10. [References](#10-references)

---

## 1. Summary and 6G Targets

### 1.1 Key findings

1. **AI will be part of the 6G air interface, but as an addition to it.** The 3GPP study description says the 6G system must also be able to operate without AI/ML, and the talk expects AI features to be optional add-ons [PDF p.7, p.18].
2. **Gains so far are evolutionary, with exceptions.** Positioning in cluttered indoor spaces is the clearest exception, at more than 100x better accuracy than legacy methods [PDF p.5, p.18].
3. **The choice of baseline decides the conclusion.** AI beam management gained 5–10% over a 3GPP benchmark but little over Ericsson's own advanced product algorithms [PDF p.6].
4. **One-sided models are the practical starting point.** Models split between UE and base station are much harder to standardize [PDF p.4, p.18].
5. **Real data matters more than simulated data.** An SRS model trained on synthetic data lost most of its advantage when tested on real measurements [PDF p.14].
6. **The formal 6G minimums are far below the popular "1 Tbps" figures** (next section).

Commercial deployment is generally expected around **2030**. The Release 21 specifications are scheduled for completion in **March 2029** [S4].

### 1.2 What 6G is required to do: KPI minimums

Three kinds of number are often mixed up in 6G literature. This table keeps them apart:

- **3GPP minimum:** what the technology must meet, from TR 38.914 V20.1.0, September 2026 [S2].
- **ITU-R research target:** the capability ranges in Recommendation M.2160 [S1]. The document itself could not be opened for this update, so check these values before citing them.
- **Aspirational:** the "6G target" column from the original version of this file [BASE].

| KPI | 5G (IMT-2020) minimum [GEN] | 6G 3GPP minimum [S2] | ITU-R research target [S1] | Aspirational [BASE] |
|---|---|---|---|---|
| Peak data rate (DL / UL) | 20 / 10 Gbit/s | **36 / 18 Gbit/s** | 50, 100 or 200 Gbit/s by scenario | 1 Tbps |
| Peak spectral efficiency (DL / UL) | 30 / 15 bit/s/Hz | **60 / 30 bit/s/Hz** | Not given as a peak; average 1.5x or 3x of 5G | 100 bit/s/Hz |
| User data rate, 5th percentile, dense urban (DL / UL) | 100 / 50 Mbit/s | **300 / 50 Mbit/s** | 300 or 500 Mbit/s | 10 Gbit/s |
| User-plane latency | 4 ms (eMBB), 1 ms (URLLC) | **4 ms (immersive), 1 ms (HRLLC)** | 0.1–1 ms | 0.1 ms |
| Control-plane latency | 20 ms | **20 ms** | – | – |
| Connection density | 10⁶ /km² | **10⁶ /km²** | 10⁶–10⁸ /km² | 10⁸ /km² |
| Reliability | 1−10⁻⁵ | **1−10⁻⁵** (32 bytes in 1 ms) | 1−10⁻⁵ to 1−10⁻⁷ | 1−10⁻⁷ |
| Mobility | 500 km/h | **500 km/h**; aircraft class to 1,000/1,200 km/h is a 3GPP-internal KPI | 500–1,000 km/h | 1,000 km/h |
| Horizontal positioning (90%) | Not an IMT-2020 minimum | **0.75 m** indoor factory, **6 m** urban macro | 1–10 cm | 10 cm |
| Bandwidth | 100 MHz | **At least 400 MHz** | – | – |
| Area traffic capacity, indoor DL | 10 Mbit/s/m² | **40 Mbit/s/m²** | 30 or 50 Mbit/s/m² | – |
| Energy efficiency | Qualitative | **Low relative energy use** at zero load and at one load up to 30%; no numeric floor | – | 100x bits/J |
| Sensing (new in 6G) | None | **95% detection, 5% false alarm**; 2 m indoor and 5 m urban horizontal accuracy | – | – |
| AI (new in 6G) | None | **Support for AI functions and an LCM framework**; no numeric floor | – | – |

**AI techniques proposed for each KPI** [BASE]

| KPI | Proposed role of AI |
|---|---|
| Peak data rate | Learned waveforms, FR3 and sub-THz Giga-MIMO beamforming |
| User data rate | Two-sided CSI compression, MU-MIMO pairing with 64+ layers |
| Latency | Fast neural receivers, proactive beam prediction |
| Spectral efficiency | Receivers needing few or no pilots, constellation shaping |
| Energy efficiency | Reinforcement-learning micro-sleep, SSB period up to 160 ms |
| Connection density | Graph-neural-network grant-free access and collision resolution |
| Positioning and sensing | ISAC multipath fusion |
| Reliability | Predictive handover, model-drift fallback |
| Mobility | Channel-aging prediction, satellite tracking |

**What this means for research**

- Latency, connection density and reliability minimums are the **same as 5G**. The formal increases are in spectral efficiency, data rate, bandwidth and positioning, plus the new sensing and AI capabilities.
- The 36 Gbit/s peak is simply 60 bit/s/Hz over an assumed 600 MHz [S2].
- AI has no numeric target, so each AI feature must justify itself through gains in another KPI.
- 3GPP aims to reuse the existing 3.5 GHz site grid at around 7 GHz with the same initial-access coverage [S2]. That makes uplink coverage a central problem, and one where AI receivers may help ([Section 4.4](#44-digital-post-distortion-dpod)).

---

## 2. Core Concepts

### 2.1 Why "AI air interface" would mark a generation

Each generation has been associated with a new physical-layer capability [PDF p.3]:

| Generation | Physical-layer driver |
|---|---|
| GPRS | First packet-switched data service |
| HSPA | First true high-speed experience |
| LTE | OFDM, MIMO, wider bandwidths |
| 5G NR | Advanced MIMO, new frequency ranges |
| 5G-Advanced | Start of the journey towards an AI air interface |
| 6G | Joint communication and sensing, new frequency ranges, and possibly an AI air interface |

### 2.2 One-sided and two-sided models

This distinction largely determines how hard a use case is to deploy.

| | One-sided | Two-sided |
|---|---|---|
| **Where the AI runs** | Entirely in the UE **or** in the network | Split: one part in the UE, a matching part in the base station |
| **Examples** | Beam prediction, positioning, CSI prediction, DPoD, SRS estimation, sparse-pilot receivers | CSI compression (UE encodes, base station decodes) |
| **Vendor coordination** | Low, though the other node's behavior can still matter [PDF p.12] | High: both parts must work together across vendors |
| **3GPP status** | Specified in Release 19 | Release 20 work, targeted for the end of 2026 [PDF p.4] |

### 2.3 Training a two-sided model

3GPP studied three approaches [S5]:

| Type | How it works | Strength | Weakness |
|---|---|---|---|
| **1. Joint, one side** | One party trains both parts and transfers one | Best potential performance | Exposes proprietary details; complex to manage |
| **2. Joint, both sides** | Each party trains its part in a shared loop, exchanging activations and gradients | Models stay private | Heavy coordination and signaling |
| **3. Separate** | One side trains first, then shares a dataset with the other | Private; a new UE type need not trigger retraining for everyone | Needs a dataset exchange method |

The authors of [S5] consider Type 3 the most practical.

### 2.4 Life-cycle management (LCM)

LCM covers what happens to a model after training: data collection, activation, monitoring, switching, updating and fallback. 3GPP studied two forms [S5]:

- **Functionality-based:** the network controls an AI *feature* and may not know which model is behind it.
- **Model-ID-based:** the network and UE refer to a specific model by its identifier.

There are three ways to handle changing conditions: **generalize** (one model for all), **switch** (choose among specialized models) or **update** (fine-tune). In each case performance should be no worse than the non-AI method, which makes monitoring mandatory [S5].

---

## 3. Layer-by-Layer AI Wireless Algorithms

> **Evidence status: [BASE].** The figures in this section come from the original version of this file and have no source attached. Treat them as hypotheses to check, not as results to cite.
> Section 4 gives sourced evidence for several of the same topics, and Section 4.7 compares the two.

The AI-RAN Alliance Working Group 1 (WG1) defines a three-stage evolution toward the AI-native air interface:
* **Stage 1 (AI-Assisted):** Parameter optimization enhancing existing transceiver blocks.
* **Stage 2 (AI-Replaced):** Neural networks replacing discrete functional blocks (e.g., channel estimation, equalization, demapping).
* **Stage 3 (AI-Native End-to-End):** Jointly trained transmitter-receiver autoencoders optimizing modulation, coding, and waveform design without explicit traditional signal processing blocks.

### 3.1 Physical Layer (Layer 1) — Sub-Millisecond Control Loops (< 1 ms)
Operating on upper mid-band **FR3 (7.1–24 GHz, specifically 6–8.4 GHz and 7–15 GHz cm-wave)** with channel bandwidths up to **400 MHz** and **Giga-MIMO arrays (up to 1,024 antenna elements)**:

1. **Neural Receivers & Joint Demappers**
   * **Architectures:** Deep Convolutional Neural Networks (CNNs), ResNets, and Graph Neural Networks (GNNs).
   * **Mechanism:** Replaces sequential Discrete Fourier Transform (DFT), channel estimation, MIMO equalization, and soft-bit Log-Likelihood Ratio (LLR) demapping with a single unified neural network operating directly on raw frequency-domain I/Q samples.
   * **Quantitative Impact:** Eliminates up to **100% of Demodulation Reference Signals (DMRS)** in high-SNR/moderate-mobility regimes, boosting net spectral efficiency by **10–20%** and improving Signal-to-Interference-plus-Noise Ratio (SINR) by up to **25%** under non-linear power amplifier distortion.

2. **Two-Sided CSI Compression & Temporal Prediction**
   * **Architectures:** Split Autoencoders (Encoder at User Equipment [UE], Decoder at gNB) paired with Attention/Transformer or Recurrent (GRU/LSTM) predictors.
   * **Mechanism:** Compresses high-dimensional spatial-frequency Channel State Information (CSI) matrices (spanning hundreds of antenna ports and subcarriers) into compact latent vectors over the uplink control channel, while predicting channel states multiple slots ahead to counter high-speed Doppler "channel aging."
   * **Quantitative Impact:** Reduces CSI feedback overhead by **70–85%** while maintaining >90% cosine similarity, preventing throughput collapse at vehicular/high-speed rail velocities (350–1,000 km/h).

3. **Learned Waveforms & Geometric/Probabilistic Constellation Shaping**
   * **Architectures:** End-to-End Autoencoders (e.g., DeepSig/NVIDIA learned air interface implementations) trained with differentiable channel models and online fine-tuning.
   * **Mechanism:** Replaces standard rectangular Quadrature Amplitude Modulation (QAM) and fixed CP-OFDM/OTFS parameters with custom, hardware-aware constellations tailored to site-specific phase noise, clipping, and FR3/sub-THz propagation physics.
   * **Quantitative Impact:** Gains **0.5 to 1.5 dB** in link budget efficiency and enables adaptive peak-to-average power ratio (PAPR) reduction without explicit clipping filters.

4. **AI-Enhanced Positioning & ISAC (Integrated Sensing and Communication)**
   * **Architectures:** Multimodal Deep Neural Networks (fusing RF Channel Impulse Response [CIR] delay-Doppler profiles with radar reflections).
   * **Mechanism:** Uses the RAN base station as a monostatic/bistatic radar sensor. Neural networks distinguish Non-Line-of-Sight (NLOS) multipath reflections from physical obstacles.
   * **Quantitative Impact:** Achieves **10 cm to sub-meter localization accuracy** in dense indoor/urban NLOS environments and triggers proactive blockage mitigation before high-frequency beams drop.

---

### 3.2 Radio Resource Management & MAC Layer (Layer 2) — Millisecond Loops (1 ms – 10 ms)

1. **Spatial-Temporal Beam Management & Blockage Prediction**
   * **Architectures:** Transformer/Self-Attention models and Spatio-Temporal Graph Convolutional Networks (ST-GCNs).
   * **Mechanism:** Ingests historical Reference Signal Received Power (RSRP) trajectories, UE inertial/location telemetry, and ISAC environmental maps to predict the optimal narrow pencil beam without exhaustive beam sweeping.
   * **Quantitative Impact:** Cuts beam-sweeping overhead and initial access latency by up to **70%** (achieving ~8.9 bps/Hz average spectral efficiency in multi-cell evaluations) and reduces beam failure recovery time from tens of milliseconds to sub-millisecond proactive switching.

2. **Massive MU-MIMO User Pairing & QoE-Aware Scheduling**
   * **Architectures:** Deep Reinforcement Learning (PPO, SAC) and GNNs.
   * **Mechanism:** Evaluates spatial orthogonality across **64+ spatial MIMO layers** in real time, grouping compatible UEs onto identical time-frequency Resource Blocks (RBs) while balancing heterogeneous 6G traffic SLAs (e.g., 0.1–1 ms URLLC/XR streams vs. best-effort eMBB).
   * **Quantitative Impact:** Decreases URLLC/XR air-interface latency by **35%** (down to **0.9–1.4 ms** end-to-end RAN loop) and increases cell-edge user throughput by **20–30%**.

3. **Reconfigurable Intelligent Surface (RIS) & Distributed MIMO (D-MIMO) Control**
   * **Architectures:** Physics-Informed Neural Networks (PINNs), Unsupervised Deep Unfolding networks, and Multi-Agent Reinforcement Learning (MARL).
   * **Mechanism:** Computes near-instantaneous phase-shift matrices for passive/active RIS metamaterial panels and coordinates coherent joint transmission across cell-free Distributed MIMO Transmission Reception Points (TRPs).
   * **Quantitative Impact:** Eliminates cell-edge dead zones, improving coverage uniformity from **70% to >99%** and boosting NLOS spectral efficiency by **2x–3x** without adding active RF power amplifiers.

4. **Multi-RAT Spectrum Sharing (MRSS) & Dynamic Interference Coordination**
   * **Architectures:** Multi-Agent Deep Q-Networks (MADQN) and Contextual Bandits.
   * **Mechanism:** Dynamically allocates spectrum resources between legacy 5G NR and 6G carriers within the same band while adapting per-RB transmit power to suppress inter-cell interference.

---

### 3.3 RAN Control, Orchestration & Lifecycle (Layer 3 / RIC / SMO) — Near-RT (10 ms – 1 s) & Non-RT (> 1 s)

1. **Predictive Mobility & NTN/Terrestrial Handover**
   * **Architectures:** Spatio-Temporal Transformers and Graph Attention Networks (GATs) deployed as Near-RT RIC xApps.
   * **Mechanism:** Forecasts UE trajectories across terrestrial dense cells and Low Earth Orbit (LEO) Non-Terrestrial Network (NTN) satellites (accounting for predictable satellite ephemeris + dynamic UE motion) to execute Conditional Handovers (CHO).
   * **Quantitative Impact:** Reduces handover failure rates and ping-pong signaling by **>50%** at velocities up to **1,000 km/h**.

2. **Zero-Touch Energy-Saving & Micro-Sleep Orchestration**
   * **Architectures:** Multi-Objective DRL and Time-Series Foundation Models deployed as Non-RT RIC rApps.
   * **Mechanism:** Predicts traffic lulls at millisecond-to-minute granularity to deactivate individual MIMO antenna elements, RF chains, carriers, or entire Radio Units (RUs), and extends Synchronization Signal Block (SSB) periodicity up to **160 ms**.
   * **Quantitative Impact:** Delivers **27% average energy savings** in active heterogeneous networks and up to **~80% node energy reduction** during low-load periods while strictly honoring latency SLAs.

3. **Federated Learning (FL) & Model Lifecycle Management (LCM)**
   * **Architectures:** Decentralized Federated Averaging (FedAvg/FedProx) paired with Statistical Drift Detectors (KL-divergence / Wasserstein distance monitors).
   * **Mechanism:** Trains global RAN models across distributed gNBs without transmitting raw user I/Q or privacy-sensitive telemetry over capacity-constrained fronthaul links. LCM algorithms continuously monitor inference confidence and trigger deterministic fallback to classical non-AI algorithms if distribution drift occurs.

---

## 4. Evidence by Use Case

This section covers the use cases in the Ericsson talk. Chart values marked [READ] are approximate.

### 4.1 Overview

| Use case | AI location | Reported result | Main caveat |
|---|---|---|---|
| Positioning | UE, LMF or base station | More than 100x better accuracy in hard indoor conditions [PDF p.5] | Accuracy drops in a layout the model was not trained on [S5] |
| Beam management | UE or base station | +5–10% DL throughput [PDF p.6] | Limited gain over advanced product algorithms |
| Sparse pilots | UE or base station | Pilot overhead from about 10% to about 1% [PDF p.9] | Going fully pilotless adds little more |
| Digital post-distortion | Base station | +85% UL throughput at high SNR [PDF p.12] | Compared with no compensation; depends on UE hardware |
| SRS estimation / prediction | Base station | Best practical scheme when trained on real data [PDF p.14] | Little gain when trained on synthetic data |

### 4.2 Positioning

- **Method:** the UE sends SRS, several receivers measure it, and a model estimates the position. *Direct* AI outputs the position; *AI-assisted* outputs an intermediate value such as time of arrival [S5].
- **Result:** indoor factory with 40% clutter. At the 90th percentile the error is about 0.06 m with AI and about 9 m with the conventional line-of-sight, time-of-arrival method [READ p.5].
- **Why AI helps:** geometric methods need line-of-sight paths. A model can learn from reflections instead.
- **Caveat:** testing on a different random factory layout with the same clutter settings gave notably worse accuracy. Fine-tuning with 1,000–2,000 samples, against 16,000 for the original training, was studied as a remedy [S5].

### 4.3 Sparse orthogonal pilots (AI receiver)

- **Problem:** demodulation pilots (DMRS) use about 10% of resources for up to 2 layers, and up to about 30% with more layers [PDF p.9].
- **Method:** the receiver uses both pilots and data symbols to estimate the channel, so far fewer pilots are needed.
- **Result:** peak throughput of about 25.1 Mbit/s with sparse pilots and AI, against about 23.6 Mbit/s with normal NR pilots, or roughly +6%. An ideal receiver with no pilots at all reaches about 25.4 Mbit/s [READ p.10].
- **Conclusion:** most of the benefit comes from *sparse* pilots. Superimposed or pilotless designs affect the system more for limited extra gain [PDF p.10].

### 4.4 Digital post-distortion (DPoD)

- **Problem:** uplink is usually the limiting link because UE output power is low. Driving the UE amplifier harder adds distortion [PDF p.11].
- **Method:** let the UE transmit with more power and have the base station correct the distortion. In-band limits could be relaxed, but regulatory emission limits still apply [PDF p.11].
- **Result** (FR2 uplink, DFT-s-OFDM, about 15 dB SNR):

| Receiver | Throughput [READ p.12] | Gain over no compensation |
|---|---|---|
| No compensation | ~275 Mbit/s | – |
| Non-AI DPoD | ~325 Mbit/s | ~+18% |
| AI DPoD, per resource element | ~425 Mbit/s | ~+55% |
| AI DPoD, full resource grid | ~508 Mbit/s | **+85%** (stated on slide) |

- **Reading it fairly:** against *non-AI DPoD* the gain is about 55%, not 85%. The gain appears mainly with 256-QAM; at low SNR all the curves are close together.
- **Status in 2026:** RAN4 is studying network-side AI DPoD. Its agreements include evaluating against a non-AI DPoD benchmark, time-domain input as the baseline, and CP-OFDM as the baseline waveform [S6]. The talk used DFT-s-OFDM, so its numbers do not carry over directly.

### 4.5 SRS channel estimation and prediction

- **Method:** the base station estimates the channel from uplink SRS using a model trained on the actual channel distribution, then uses it for downlink precoding. The expected benefits are better denoising and prediction [PDF p.13].
- **Data:** 120,000 SRS samples from a 64-port base station, with line-of-sight and non-line-of-sight areas [PDF p.14].
- **Result:** the model trained on **real** data was consistently the best practical scheme. The model trained on **synthetic** data performed about the same as the non-AI SRS benchmark [READ p.14].
- **Remaining gap:** even the best scheme stayed well below the ideal-channel curve.

### 4.6 Beam management

- **Method:** predict the best beam in space or time from a small number of measurements.
- **Result:** +5–10% downlink throughput over the 3GPP exhaustive-search benchmark, but limited gain over Ericsson's advanced product algorithms [PDF p.6].
- **Lesson:** a weak baseline can make an ordinary result look strong.

### 4.7 Where this evidence differs from Section 3

| Topic | Section 3 claim [BASE] | Evidence here | Suggested position |
|---|---|---|---|
| Pilot removal | Removes up to 100% of DMRS for 10–20% better spectral efficiency | Sparse pilots capture most of the gain, about 6% peak throughput in one low-layer case | Expect larger gains only with many layers, and test it |
| Beam management | Up to 70% less sweeping overhead | +5–10% throughput, little over strong baselines | Report overhead **and** throughput |
| End-to-end learned air interface (Stage 3) | Presented as the end state | Non-AI operation must always be possible | Treat as long-term research |
| Positioning | 10 cm to sub-meter | Under 10 cm in simulation; formal minimum is 0.75 m indoors | Consistent, but generalization is unproven |

### 4.8 Use cases proposed for 6G

More than 30 new use cases were proposed. These are the 13 most popular from the RAN1 #122 input, each supported by at least 3 of roughly 50 active companies [PDF p.8]:

| Group | Use cases |
|---|---|
| **CSI acquisition** | CSI-RS overhead reduction (most supported, 23 companies) · joint source and channel coding · joint source, channel coding and modulation · beam management for initial access · SRS channel estimation/prediction · fusing CSI reports with SRS · downloadable codebook |
| **AI receiver** | Sparse orthogonal pilots · superimposed pilots · pilotless transmission · AI-based constellation |
| **Close to hardware** | Digital post-distortion · UE-predicted panel/port turn-off |

The talk describes the industry as "scattered" in both ambition and preferred functions, so this list shows interest rather than decisions.

---

## 5. 3GPP Standardization Roadmap (Release 19, Release 20 & Toward Release 21)

3GPP standardizes wireless AI across two paradigms: **"AI for Network"** (optimizing RAN/Core operations) and **"Network for AI"** (optimizing transport/compute for distributed AI workloads).

### 5.1 Release 19 (5G-Advanced — Frozen/Completed Stage 2–3 in 2025–2026)
* **`NR_AIML_air` (WI 1020093 / RP-240774):** Standardizes normative signaling and Lifecycle Management (LCM) frameworks for **one-sided AI/ML models** (residing exclusively at either the UE or gNB) across three primary L1 use cases:
  1. Spatial-domain and temporal-domain beam management.
  2. AI-assisted positioning accuracy enhancements.
  3. Temporal CSI prediction.
* **`NR_AIML_NGRAN_enh` (WI 1050124 / RP-240323):** Specifies RAN3 signaling over Xn and F1 interfaces for:
  * AI/ML-assisted **Network Slicing** (predicted slice-level load and per-slice UE performance feedback).
  * **Coverage and Capacity Optimization (CCO)** (exchanging predicted future CCO states across gNB-DU and gNB-CU).
  * **Split Architecture & NR-DC Mobility** (continuous Minimization of Drive Tests [MDT] collection across RRC states).
* **`AIML_MT_Ph2` (1000030):** Enhances direct device-to-device (D2D) and network model transfer (supporting up to **1.5 Gbps** throughput and **10 ms** latency for distributed learning/inference).

### 5.2 Release 20 (5G-Advanced Completion & 6G Study Phase — 2025–2027)
* **`RP-251870` (AI/ML for NR Air Interface Enhancements):** Moves from one-sided to **two-sided AI/ML models** (matched encoder-decoder neural networks split across UE and gNB) for spatial/frequency CSI compression, including model ID pairing, activation, deactivation, switching, and fallback signaling.
* **`RP-251868` (Study on AI/ML for NG-RAN Phase 3):** Extends RAN3/E2/O1 interfaces for multi-vendor AI model interoperability and agentic RAN coordination.
* **Foundational 6G Study Items (Active 2025–2026):**
  * **`FS_6G_RAN_Scen_Req` (RP-243327):** Master RAN study defining 6G deployment scenarios (dense urban FR3, extreme rural NTN) and KPIs aligned with IMT-2030.
  * **`TR 38.914`:** *Study on 6G Scenarios and Requirements*, the output of the study item above. It holds the deployment scenarios and the KPI minimums listed in [Section 1.2](#12-what-6g-is-required-to-do-kpi-minimums) [S2]. *(Corrected: an earlier version of this file described it as a channel-model report.)*
  * **`TR 38.901`:** The channel-model report. Its Release 19 update validated and extended the models for **7–24 GHz**, adding for example a suburban macro scenario [S3].
  * **`FS_6G_Radio` (RP-251881 / WG RAN1):** Evaluates 6G waveforms (OTFS, filtered OFDM), full-duplex operation, and AI-native air interface primitives.

### 5.3 Release 21 (First Normative 6G Specifications — 2027–Early 2029)
* Translates Release 20 6G Study Items into normative Stage 1–3 specifications, embedding AI-native physical/MAC procedures and ISAC natively into the 6G protocol stack.

### 5.4 Timeline

| Date | Milestone | Source |
|---|---|---|
| Mid 2022 | 3GPP starts the AI/ML air-interface study: beam management, positioning, CSI feedback, LCM | [PDF p.4] |
| 2024–2025 | Specification of the one-sided use cases (Release 19) | [PDF p.4] |
| 2025–2026 | Specification of two-sided CSI compression (Release 20), targeted for the end of 2026 | [PDF p.4] |
| August 2025 | 6G air-interface work begins | [PDF p.7] |
| June 2026 | Release 21 schedule and the TR 38.914 study approved | [S4] |
| March 2027 | Release 21 package approval and Stage 1 freeze | [S4] |
| June 2028 | Stage 2 freeze | [S4] |
| December 2028 | Stage 3 (functional) freeze | [S4] |
| March 2029 | ASN.1/OpenAPI freeze: specifications ready to implement | [S4] |

Dates after December 2026 are plans.

### 5.5 Status notes from 2026

- **CSI compression:** at RAN1 #125 (May 2026), agreements covered quantization, data collection and inter-vendor training collaboration. Some details, including latent message formats, were proposed for completion at RAN1 #126 [S7].
- **Sparse DMRS:** several companies submitted proposals to RAN1 #125 supporting it for 6G [S7]. No final decision was found.
- **One-sided models:** RAN4 has identified no general interoperability issue so far, and handles interoperability and monitoring per use case [S6].
- **Not found:** a confirmed final list of 6G AI use cases. Check the latest RAN1 and RAN plenary reports.

---

## 6. AI-RAN Hardware & Compute Architecture

> **Evidence status: [BASE].** The figures in this section come from the original version of this file and have no source attached. Treat them as hypotheses to check, not as results to cite.

Running deterministic sub-millisecond L1 neural receivers alongside L2/L3 AI models requires converging traditional telco baseband processing with accelerated computing (as defined by the **AI-RAN Alliance WG2 & WG3** and validated on platforms such as NVIDIA Aerial / Grace Hopper GH200).

### 6.1 Compute Workload & Latency Profiles
| RAN / AI Workload | Execution Loop / Timing Constraint | Target Hardware Accelerator | Architectural & Offload Characteristics |
|---|---|---|---|
| **L1 PHY Signal Processing & Neural Receivers** | Deterministic, hard real-time (< 500 µs per slot) | High-throughput GPUs (e.g., NVIDIA A100/H100/GH200) or inline ASIC/FPGA tensor cores | Inline acceleration via GPU-Direct RDMA from NIC/DPU (e.g., BlueField-3); avoids CPU PCIe bottlenecks. |
| **L2 MAC Scheduling & MU-MIMO Pairing** | Soft real-time (1 ms – 10 ms) | Low-latency multi-core CPUs + GPU/NPU inference engines | Executes user pairing GNNs/DRL policies concurrently with L1 slot preparation. |
| **L3 PDCP/RLC & Near-RT RIC xApps** | Near real-time (10 ms – 1 s) | Cloud-native CPUs + shared edge GPUs | Runs containerized xApps over E2 interface for traffic steering and mobility prediction. |
| **Non-RT RIC rApps & Foundation Model Training** | Non real-time (> 1 s to hours) | Edge/Regional Data Center GPU clusters | Distributed Federated Learning, digital twin simulation, and offline policy training. |

### 6.2 Dynamic Multi-Tenancy & Resource Sharing (AI-and-RAN)
* **Addressing RAN Underutilization:** Traditional macro RAN sites operate at an average utilization of only **20–30%** over a 24-hour cycle, leaving significant peak compute capacity idle during off-peak hours.
* **Hardware Partitioning (MIG):** Technologies like **Multi-Instance GPU (MIG)** partition a single physical GPU (such as GH200) into hardware-isolated slices with guaranteed memory bandwidth and compute cores.
* **Policy-Driven Orchestration:** An AI-RAN Platform & Infrastructure (P&I) Orchestrator dynamically shifts GPU slices between deterministic L1/L2 RAN processing and external generative AI / LLM inference workloads. Validated field implementations have demonstrated **36 Gbps throughput at sub-10 ms latency across 20 component carriers (FR2)** running concurrently with LLM inference, automatically reclaiming GPU slices within milliseconds during sudden RAN traffic surges.

### 6.3 Product readiness

- **UE side:** Qualcomm has had dedicated support for AI physical-layer workloads since 2022 [PDF p.16].
- **Network side:** Ericsson's RAN Processor 6655/72 is shown against the 6651 with **3x** dynamic storage (more inference) and **20x** persistent storage (more preloaded models), plus processors sized for both RAN and AI workloads [PDF p.16].
- **Digital twins** can supply varied, realistic training data and test models in conditions they have not seen [PDF p.15].
- **Two hardware paths:** Section 6.1 focuses on GPUs, while the Ericsson example runs inference on purpose-built silicon and CPU vector instructions. State which one you assume, because it changes the latency and energy results.

---

## 7. Key Engineering Challenges & Mitigations

> **Evidence status: [BASE].** The figures in this section come from the original version of this file and have no source attached. Treat them as hypotheses to check, not as results to cite.

1. **Generalization & Out-of-Distribution (OOD) Drift:** Wireless channels vary wildly across weather, urban geometry, and user mobility. *Mitigation:* Online continual learning on edge hardware paired with real-time LLR/BLER (Block Error Rate) confidence monitors that trigger deterministic fallback to classical MMSE/LDPC receivers.
2. **Multi-Vendor Interoperability (Two-Sided Models):** When a UE from Vendor A communicates with a gNB from Vendor B, split autoencoders must share compatible latent representations. *Mitigation:* 3GPP Release 20 standardized model ID signaling, capability reporting, and joint reference dataset/over-the-air (OTA) calibration protocols.
3. **Inference Energy Overhead:** Complex transformers can consume more power than the RF energy they save. *Mitigation:* Model quantization (INT8/FP8), structured pruning, knowledge distillation into lightweight student CNNs, and hardware-aware Neural Architecture Search (NAS).
4. **Adversarial & Jamming Resilience:** Neural receivers and DRL schedulers can be vulnerable to adversarial RF perturbations or pilot spoofing. *Mitigation:* Adversarial training with synthetic jamming profiles and cryptographic physical-layer authentication.

### 7.1 Lessons from the Ericsson talk

From the concluding remarks [PDF p.18]:

- **Know your baseline.** Compare against the best non-AI method, not the simplest.
- **Trust simulated data, but "real data is king".**
- **Understand the full radio link**, not only your own node.
- **Distributed models are complex.** Prioritize one-sided use cases.
- **The pain must be justified by the gain.** Weigh complexity against benefit.

### 7.2 Open problems

The talk lists these for the road ahead [PDF p.17]:

- Moving from supervised to reinforcement learning, and from offline to continuous learning
- Moving from proprietary models to model transfer between nodes
- Making several AI models work together
- Scalable architectures and radio foundation models
- Balancing generalization and specialization
- Data ownership
- Industry agreement on where AI in the physical layer is useful

---

## 8. Independent Research Plan

### 8.1 Workflow

```mermaid
flowchart TD
    A["1. Learn the basics<br/>Sections 1, 2 and 5"] --> B["2. Check the evidence<br/>Find sources for BASE claims"]
    B --> C{"3. Choose one use case"}

    C -->|"Receiver"| D1["Sparse pilots<br/>or DPoD"]
    C -->|"Channel knowledge"| D2["SRS prediction<br/>or CSI compression"]
    C -->|"RAN operations"| D3["Beams, energy saving<br/>or mobility"]
    C -->|"Location"| D4["AI positioning"]

    D1 --> E["4. Write a testable question<br/>One KPI, one scenario"]
    D2 --> E
    D3 --> E
    D4 --> E

    E --> F["5. Build a strong non-AI baseline"]
    F --> G{"Matches published<br/>results?"}
    G -->|"No"| F
    G -->|"Yes"| H["6. Create or collect data<br/>Keep unseen test sites apart"]

    H --> I["7. Train a simple model first"]
    I --> J{"Beats the baseline?"}
    J -->|"No"| K["Find out why<br/>Data, model or question"]
    K -->|"Fix it"| H
    K -->|"Change the question"| E
    J -->|"Yes"| L["8. Stress test<br/>New sites, speeds, hardware"]

    L --> M{"Still works?"}
    M -->|"No"| N["Generalize, switch or fine-tune<br/>Define fallback"]
    N --> I
    M -->|"Yes"| O["9. Measure the cost<br/>Latency, energy, signaling"]

    O --> P{"Gain worth the cost?"}
    P -->|"No"| Q["Record the negative result"]
    P -->|"Yes"| R["10. Validate on real data<br/>or a testbed"]
    Q --> T["11. Publish results<br/>and update this file"]
    R --> T
    T -->|"Next question"| C

    classDef gate fill:#fff3cd,stroke:#b8860b,color:#222
    classDef done fill:#d4edda,stroke:#2e7d32,color:#222
    class C,G,J,M,P gate
    class T done
```

Yellow diamonds are decision points. A negative result still counts: it goes to step 11 like any other.

### 8.2 Candidate research questions

| # | Question | Main KPI | Baseline to beat | Difficulty alone |
|---|---|---|---|---|
| 1 | How does the gain from sparse pilots change with layers and UE speed? | Throughput, BLER | LMMSE receiver with NR DMRS | Low–medium |
| 2 | How much real data must be added to synthetic data to recover the SRS gain? | DL throughput | Non-AI SRS estimation | Medium; needs real data |
| 3 | How well does AI DPoD handle an amplifier it was not trained on? | UL throughput, EVM | **Non-AI DPoD** | Medium |
| 4 | How few fine-tuning samples restore positioning accuracy in a new layout? | 90% error | Time-of-arrival positioning | Medium |
| 5 | Which monitoring signal best triggers fallback to the non-AI method? | Detection delay, false alarms | Fixed BLER threshold | Medium |
| 6 | When does AI energy saving use more energy than it saves? | Net energy at 0% and up to 30% load | Rule-based sleep | Medium |

**Suggested start: question 1.** It is one-sided, needs only simulation, has a clear baseline, and the talk gives a reference result. Question 5 is the best fit if your main interest is RAN operations, since every AI feature needs monitoring.

### 8.3 Experiment checklist

- [ ] The question names one KPI, one scenario and one baseline
- [ ] The baseline is the best practical non-AI method, plus an ideal upper bound
- [ ] Training and test data come from different sites or random drops
- [ ] Results cover a range of SNR, speed and channel type, not one point
- [ ] Results from several random seeds are reported with their spread
- [ ] Model size, operations and inference time are reported
- [ ] Fallback behavior is defined
- [ ] Code, seeds and settings are saved so the result can be repeated

### 8.4 Tools to consider [GEN]

| Need | Options |
|---|---|
| Link-level simulation with trainable components | Sionna, MATLAB 5G Toolbox |
| Channel data | 3GPP TR 38.901 models, DeepMIMO, QuaDRiGa |
| Network-level simulation | ns-3 with 5G-LENA |
| Software radio stack / testbed | OpenAirInterface, srsRAN |
| RAN control (xApps and rApps) | O-RAN Software Community RIC |

Check licenses and current versions before committing to one.

### 8.5 What still needs verification

1. All [BASE] figures in Sections 3, 6 and 7, starting with those you plan to use.
2. ITU-R values in Section 1.2, against M.2160 and the newer minimum-requirements report, M.2576, which a search summary lists as approved in November 2026.
3. The work-item numbers and descriptions in Sections 5.1 and 5.2, against the 3GPP portal.
4. The current 6G AI use-case list, against the latest RAN1 reports.

---

## 9. Glossary

| Term | Meaning |
|---|---|
| **BLER** | Block error rate |
| **CSI / CSI-RS** | Channel state information / the downlink reference signal used to measure it |
| **DFT-s-OFDM** | Uplink waveform with lower power peaks than CP-OFDM |
| **DMRS** | Demodulation reference signal: pilots used to decode data |
| **DPD / DPoD** | Digital pre-distortion (at the transmitter) / post-distortion (at the receiver) |
| **EVM** | Error vector magnitude: a measure of transmit signal quality |
| **FR1 / FR2 / FR3** | Below 7.125 GHz / 24.25–71 GHz / informal name for about 7–24 GHz |
| **gNB** | 5G base station |
| **HRLLC** | Hyper-reliable low-latency communication |
| **ISAC** | Integrated sensing and communication |
| **LCM** | Life-cycle management of AI models |
| **LMF** | Location management function |
| **LMMSE** | Linear minimum mean square error: a standard non-AI estimator |
| **MRSS** | Multi-RAT spectrum sharing between 5G and 6G |
| **OOD** | Out of distribution: conditions unlike the training data |
| **RAN1 / RAN2 / RAN3 / RAN4** | 3GPP groups for physical layer / radio protocols / network interfaces / performance requirements |
| **RIC, xApp, rApp** | RAN intelligent controller, with its near-real-time and non-real-time applications |
| **SRS** | Sounding reference signal: uplink pilots |
| **UE** | User equipment, such as a phone |

---

## 10. References

### External sources used in this file

| Tag | Source | Note |
|---|---|---|
| **[S1]** | [ITU-R M.2160-0, IMT-2030 framework](https://www.itu.int/dms_pubrec/itu-r/rec/m/R-REC-M.2160-0-202311-I!!PDF-E.pdf), November 2023 | Could not be opened; values come from search summaries and general knowledge |
| **[S2]** | [3GPP TR 38.914 V20.1.0](https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-20/38_series/38914-k10.pdf), September 2026 | Read directly; a study report, not a final specification |
| **[S3]** | [Overview of the Release 19 channel-modeling study](https://arxiv.org/abs/2507.19266) | Search summary only |
| **[S4]** | [6G Futures: 3GPP Release 21 dates](https://6gfutures.substack.com/p/3gpp-puts-an-official-release-date), June 2026 | Newsletter; dates agree with several other sites |
| **[S5]** | [Overview of the 3GPP Study on AI for 5G NR](https://arxiv.org/abs/2308.05315), 2023 | Read directly; covers Release 18 |
| **[S6]** | [3GPP R4-2612210, 6G AI topic summary, RAN4 #120](https://www.3gpp.org/ftp/tsg_ran/WG4_Radio/TSGR4_120/Inbox/Chair_Notes/Main_Session_Notes/2.TUE/1.R4-2612210_Topic%20Summary%20for%20%5B120%5D%5B107-A%5D%206G%20AI_v06_OPPO_FL_clean.docx), August 2026 | Working document; only its recorded agreements are used |
| **[S7]** | [WhatTheSpec summary of RAN1 #125](https://whatthespec.net/summarizemeetings/m/TSGR1_125), May 2026 | AI-generated summary; confirm in the official report |
| **[S8]** | [Nokia: 6G standardization and AI/ML on the physical layer](https://inatel.br/xgmobile/documents/work-internacional-2025/26-11/03-dick-melgarejo-insights-on-3gpp-standardization-on-6g-how-aiml-is-shaping-the-radio-interface.pdf), 2025 | Further reading: a second vendor's view |
| **[S9]** | [Industrial Viewpoints on RAN Technologies for 6G](https://arxiv.org/abs/2508.08225), 2025 | Further reading |

### References listed in the Ericsson talk [PDF p.20]

1. [RAN Compute](https://www.ericsson.com/en/portfolio/networks/ericsson-radio-system/ran-compute), Ericsson portfolio.
2. [AI in RAN to enhance network performance of CSPs](https://www.ericsson.com/en/reports-and-papers/further-insights/ai-in-ran), Ericsson report.
3. RP-221348, *Study on AI/ML for NR Air Interface*, 3GPP RAN #96, June 2022.
4. R1-2302335, *Evaluation of AI/ML for Positioning Accuracy Enhancement*, Ericsson, RAN1 #112b, April 2023.
5. R1-2304749, *Evaluation of AIML for beam management*, Ericsson, RAN1 #113, May 2023.
6. RP-234039, *New WID on AI/ML for NR Air Interface*, RAN #102, December 2023.
7. RP-243245, *Study on AI/ML for NR air interface Phase 2*, RAN #106, December 2024.
8. RP-251870, *AI/ML for NR air interface enhancements*, RAN #108, June 2025.
9. RP-251881, *Study on 6G Radio*, RAN #108, June 2025.
10. 3GPP TR 38.843, *Study on AI/ML for NR air interface (Release 19)*, V19.0, September 2025.
11. Snapdragon 8 Gen 5 product brief, Qualcomm.
