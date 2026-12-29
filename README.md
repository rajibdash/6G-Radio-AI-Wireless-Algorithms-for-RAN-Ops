# 6G Radio AI Wireless Algorithms for RAN Operations: Research Reference

*Overview of this file. Select the image to open it at full size, or [skip to the table of contents](#table-of-contents).*

[![Poster of this file in five chapters. The network: where AI works, from devices to the cloud. The models: how AI features run, one-sided and two-sided models, and learning methods. The evidence: test results, 6G minimums against 5G, 28 checked claims, energy saving, operations, and 26 papers on radio hardware and waveforms. The road to 6G: timeline, releases, candidate AI uses, hardware, problems and fixes, and security. Your research: steps and ten open questions. Details are in the sections below.](images/6g-ai-ran-overview.svg)](images/6g-ai-ran-overview.svg)

**Scope:** Investigation notes on AI in the 6G (IMT-2030) Radio Access Network: algorithms, evidence, standardization, compute, and a plan for independent research.

**Main source documents:**

1. Mårten Sundberg, Ericsson Research, *"6G – The first generation with an AI air interface?"*, SweWIN, 2025-10-13 ([PDF in this repository](<Will 6G be the first generation with an AI air interface (SweWIN, 2025-10-13).pdf>), [original at KTH](https://www.kth.se/polopoly_fs/1.1431034.1760445658!/Will%206G%20be%20the%20first%20generation%20with%20an%20AI%20air%20interface%20%28SweWIN%2C%202025-10-13%29.pdf)). One vendor's view, with its own results.
2. AI-RAN Alliance, Working Group 1, *"TG#1: State-of-the-Art AI/ML Applications for Improvements in RAN Performance"* ([PDF in this repository](<AI-RAN-WG1-AI-for-RAN-Whitepaper (3).pdf>), file dated January 2026). A survey of published research.
3. Aayush Bhatnagar, Jio Platforms, *"The 3GPP 6G RAN Update"*, December 2026 ([PDF in this repository](<6G RAN Update 2026.pdf>)). One author's summary of the 3GPP study, item by item, with the standing of each.

**Last updated:** 2026-12-29

### Disclaimer

- **Purpose:** These are independent research notes for study and investigation. However, they are not a standard, a product specification, or engineering, legal or investment advice.
- **No endorsement:** This is not an official publication of Ericsson, the AI-RAN Alliance, Jio Platforms, 3GPP, ITU-R or any other organization named here, and none of them has reviewed or endorsed it. It is fully prepared by using AI Tools so responses might be out-of-date.
- **Accuracy:** The content may contain errors or go out of date. Many figures come from simulations, vendor statements or summaries by others, and 6G standardization is still in progress (Not Frozen). Check the original source before citing or relying on any figure or poster. Tags in square brackets, such as [S1] or [UPD p.14], point to the sources in [Section 10](#10-references).
- **Unsourced content:** The [GEN] marks general engineering knowledge to confirm before citing, and [BASE] marks original content with no source found, which should not be cited.
- **Rights:** the source documents, quoted figures, product names and trademarks belong to their respective owners. The MIT license of this repository does not cover the PDF documents in it.

### Table Of Contents

1. [Summary and 6G targets](#1-summary-and-6g-targets)
2. [Core concepts](#2-core-concepts)
3. [Layer-by-layer AI algorithms](#3-layer-by-layer-ai-wireless-algorithms) (with [RF and waveform papers](#311-rf-and-waveform-research-papers-for-6g-radio))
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
6. **RAN operations is a strong area for AI research.** Published work covers traffic steering, fault prediction, slicing and energy saving, but independently built AI apps can conflict with each other and destabilize the network [WP p.44–49, p.57–58].
7. **Most of the original impact figures were too optimistic or could not be traced.** A source check found support for some, narrower results for others, and nothing for the rest ([Section 3.8](#38-source-check-of-the-original-figures)).
8. **The formal 6G minimums are far below the popular "1 Tbps" figures** (next section).

Commercial deployment is generally expected around **2030**. The Release 21 specifications are scheduled for completion in **March 2029** [S4].

### 1.2 What 6G is required to do: KPI minimums

Three kinds of number are often mixed up in 6G literature. This table keeps them apart:

- **3GPP minimum:** what the technology must meet, from TR 38.914 V20.1.0, September 2026 [S2]. The official ITU-R minimums in Report M.2576, November 2026, set the same numeric values [S31]. The aircraft mobility class is 3GPP's own addition.
- **ITU-R research target:** the capability values in Recommendation M.2160 [S1]. ITU-R gives them as possible examples or ranges, not as requirements.
- **Aspirational:** the "6G target" column from the original version of this file. The 1 Tbps, 0.1 ms, 100 bit/s/Hz and 1,000 km/h values trace to early vision papers [S29, S30]. The 10 Gbit/s per user and 100x energy efficiency values appear in a 2023 survey of 6G visions [S40]. None of these is a formal requirement.

| KPI | 5G (IMT-2020) minimum [S44] | 6G minimum, 3GPP and ITU-R [S2, S31] | ITU-R research target [S1] | Aspirational |
|---|---|---|---|---|
| Peak data rate (DL / UL) | 20 / 10 Gbit/s | **36 / 18 Gbit/s** | 50, 100 or 200 Gbit/s by scenario | 1 Tbps |
| Peak spectral efficiency (DL / UL) | 30 / 15 bit/s/Hz | **60 / 30 bit/s/Hz** | Not given as a peak; **average** 1.5x or 3x of 5G | 100 bit/s/Hz |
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

**What does this mean for research?**

- Latency, connection density and reliability minimums are the **same as 5G**. The formal increases are in spectral efficiency, data rate, bandwidth and positioning, plus the new sensing and AI capabilities.
- The 36 Gbit/s peak is simply 60 bit/s/Hz over an assumed 600 MHz [S2].
- AI has no numeric target, so each AI feature must justify itself through gains in another KPI.
- 3GPP aims to reuse the existing 3.5 GHz site grid at around 7 GHz with the same initial-access coverage [S2]. That makes uplink coverage a central problem, and one where AI receivers may help ([Section 4.4](#44-digital-post-distortion-dpod)).

---

## 2. Core Concepts

### 2.1 Why "AI air interface" would mark a generation?

Each generation has been associated with a new physical-layer capability [PDF p.3]:

| Generation | Physical-layer driver |
|---|---|
| GPRS | First packet-switched data service |
| HSPA | First true high-speed experience |
| LTE | OFDM, MIMO, wider bandwidths |
| 5G NR | Advanced MIMO, new frequency ranges |
| 5G-Advanced | Start of the journey towards an AI air interface |
| 6G | Joint communication and sensing, new frequency ranges, and <mark>possibly an AI air interface</mark> |

### 2.2 One-sided and two-sided models

This distinction largely determines how hard a use case is to deploy. For the types of learning model and the RAN layer each is used in, see [Section 3.10](#310-learning-models-for-6g-ran-use-cases).

| | One-sided | Two-sided |
|---|---|---|
| **Where the AI runs** | Entirely in the UE **or** in the network | Split: one part in the UE, a matching part in the base station |
| **Examples** | Beam prediction, positioning, CSI prediction, DPoD, SRS estimation, sparse-pilot receivers | CSI compression (UE encodes, base station decodes) |
| **Vendor coordination** | Low, though the other node's behavior can still matter [PDF p.12] | High: both parts must work together across vendors |
| **3GPP status** | Specified in Release 19 | Release 20 work, core part due March 2027 [S33] |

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

> **Evidence status: checked December 2026.** Each original "Quantitative Impact" line in Sections 3.1–3.3 has been replaced with evidence from a named source. [Section 3.8](#38-source-check-of-the-original-figures) lists every original figure with its verdict. The descriptions of architectures and mechanisms are from the original file; [Section 3.4](#34-what-the-whitepaper-supports) shows which ones the whitepaper supports.

### <mark>3.1 Physical Layer (Layer 1) — Sub-Millisecond Control Loops (< 1 ms)</mark>
Operating on upper mid-band **FR3 (7.1–24 GHz, specifically 6–8.4 GHz and 7–15 GHz cm-wave)** with channel bandwidths up to **400 MHz** and **Giga-MIMO arrays (up to 1,024 antenna elements)**. Nokia describes the same bandwidth and array size as a 6G direction, not a deployed product [S28]:

1. **Neural Receivers & Joint Demappers**
   * **Architectures:** Deep Convolutional Neural Networks (CNNs), ResNets, and Graph Neural Networks (GNNs).
   * **Mechanism:** Replaces sequential Discrete Fourier Transform (DFT), channel estimation, MIMO equalization, and soft-bit Log-Likelihood Ratio (LLR) demapping with a single unified neural network operating directly on raw frequency-domain I/Q samples.
   * **Sourced evidence:** In simulation, removing all orthogonal pilots gave **4–8%** more throughput than a neural receiver that keeps them. Removing the cyclic prefix as well gave **at least 18%** over a conventional pilot-based system [S15, S16]. With a distorting power amplifier, a neural receiver extended link range by **19%** in an example link budget [S17].

2. **Two-Sided CSI Compression & Temporal Prediction**
   * **Architectures:** Split Autoencoders (Encoder at User Equipment [UE], Decoder at gNB) paired with Attention/Transformer or Recurrent (GRU/LSTM) predictors.
   * **Mechanism:** Compresses high-dimensional spatial-frequency Channel State Information (CSI) matrices (spanning hundreds of antenna ports and subcarriers) into compact latent vectors over the uplink control channel, while predicting channel states multiple slots ahead to counter high-speed Doppler "channel aging."
   * **Sourced evidence:** Against the Release 16 Type II codebook, companies reported **8–79%** less CSI feedback across ranks 1, 2 and 4, a very wide range. Mean throughput gains were mostly single-digit at low and medium load [S10]. Samsung reported **34.7%** higher downlink throughput in an over-the-air test at 7 GHz [S20].

3. **Learned Waveforms & Geometric/Probabilistic Constellation Shaping**
   * **Architectures:** End-to-End Autoencoders (e.g., DeepSig/NVIDIA learned air interface implementations) trained with differentiable channel models and online fine-tuning.
   * **Mechanism:** Replaces standard rectangular Quadrature Amplitude Modulation (QAM) and fixed CP-OFDM/OTFS parameters with custom, hardware-aware constellations tailored to site-specific phase noise, clipping, and FR3/sub-THz propagation physics.
   * **Sourced evidence:** For sub-THz links with phase noise, a learned constellation gained **0.3 dB** over 64-QAM, with 0.3 dB lower PAPR [S18]. Also learning the pulse-shaping filter gave **up to 2.5 dB** under strong phase noise [S19]. For 6G, RAN1 reached no consensus on any constellation-shaping scheme [UPD p.15].

4. **AI-Enhanced Positioning & ISAC (Integrated Sensing and Communication)**
   * **Architectures:** Multimodal Deep Neural Networks (fusing RF Channel Impulse Response [CIR] delay-Doppler profiles with radar reflections).
   * **Mechanism:** Uses the RAN base station as a monostatic/bistatic radar sensor. Neural networks distinguish Non-Line-of-Sight (NLOS) multipath reflections from physical obstacles.
   * **Sourced evidence:** In simulated indoor factories, 90% of errors were **below 0.4 m** (40% clutter) and **below 1 m** (60% clutter), against more than 9 m and 15 m for conventional methods [S10]. The model was trained and tested in the same setting; see Section 4.2 for the drop in a new one.

---

### <mark>3.2 Radio Resource Management & MAC Layer (Layer 2) — Millisecond Loops (1 ms – 10 ms)</mark>

1. **Spatial-Temporal Beam Management & Blockage Prediction**
   * **Architectures:** Transformer/Self-Attention models and Spatio-Temporal Graph Convolutional Networks (ST-GCNs).
   * **Mechanism:** Ingests historical Reference Signal Received Power (RSRP) trajectories, UE inertial/location telemetry, and ISAC environmental maps to predict the optimal narrow pencil beam without exhaustive beam sweeping.
   * **Sourced evidence:** Measuring only **1/4** of the beams, most companies reported 70–90% or better accuracy in picking the best beam, against about 25% without AI. With **1/8** of the beams, results ranged from about 50% to over 80% [S10].

2. **Massive MU-MIMO User Pairing & QoE-Aware Scheduling**
   * **Architectures:** Deep Reinforcement Learning (PPO, SAC) and GNNs.
   * **Mechanism:** Evaluates spatial orthogonality across **64+ spatial MIMO layers** in real time, grouping compatible UEs onto identical time-frequency Resource Blocks (RBs) while balancing heterogeneous 6G traffic SLAs (e.g., 0.1–1 ms URLLC/XR streams vs. best-effort eMBB).
   * **Sourced evidence:** In a China Mobile field trial, AI service recognition and scheduling cut average air-interface latency by **25.6%** for short video (43.0 to 32.0 ms), and by up to **33.6%** in poor coverage [S14]. NVIDIA reported **1.3x** cell-edge throughput from AI link adaptation combined with user pairing, as an early engineering result [S27].

3. **Reconfigurable Intelligent Surface (RIS) & Distributed MIMO (D-MIMO) Control**
   * **Architectures:** Physics-Informed Neural Networks (PINNs), Unsupervised Deep Unfolding networks, and Multi-Agent Reinforcement Learning (MARL).
   * **Mechanism:** Computes near-instantaneous phase-shift matrices for passive/active RIS metamaterial panels and coordinates coherent joint transmission across cell-free Distributed MIMO Transmission Reception Points (TRPs).
   * **Sourced evidence:** In simulation, RIS raised cell-edge coverage from **77% to 95%** at 3.5 GHz and from **46% to 95%** at 28 GHz. This took roughly 8–20 surfaces per base station and did not depend on AI [S21].

4. **Multi-RAT Spectrum Sharing (MRSS) & Dynamic Interference Coordination**
   * **Architectures:** Multi-Agent Deep Q-Networks (MADQN) and Contextual Bandits.
   * **Mechanism:** Dynamically allocates spectrum resources between legacy 5G NR and 6G carriers within the same band while adapting per-RB transmit power to suppress inter-cell interference.

---

### <mark>3.3 RAN Control, Orchestration & Lifecycle (Layer 3 / RIC / SMO) — Near-RT (10 ms – 1 s) & Non-RT (> 1 s)</mark>

1. **Predictive Mobility & NTN/Terrestrial Handover**
   * **Architectures:** Spatio-Temporal Transformers and Graph Attention Networks (GATs) deployed as Near-RT RIC xApps.
   * **Mechanism:** Forecasts UE trajectories across terrestrial dense cells and Low Earth Orbit (LEO) Non-Terrestrial Network (NTN) satellites (accounting for predictable satellite ephemeris + dynamic UE motion) to execute Conditional Handovers (CHO).
   * **Sourced evidence:** A 3GPP study found lower handover failure rates in most cases, but company results ranged from large improvements to slightly worse [S12]. Separate simulations reported **13–46%** fewer handovers [S22], and a ping-pong rate falling from **86% to 33%** in one small scenario [S23]. No source covered 1,000 km/h.

2. **Zero-Touch Energy-Saving & Micro-Sleep Orchestration**
   * **Architectures:** Multi-Objective DRL and Time-Series Foundation Models deployed as Non-RT RIC rApps.
   * **Mechanism:** Predicts traffic lulls at millisecond-to-minute granularity to deactivate individual MIMO antenna elements, RF chains, carriers, or entire Radio Units (RUs), and extends Synchronization Signal Block (SSB) periodicity up to **160 ms**.
   * **Sourced evidence:** A China Mobile field trial reported **26.6%** energy saving with AI and **34.2%** with a more advanced version, against no energy saving. Non-AI methods already saved 21.3%, so **AI itself added about 5–13 percentage points** [S14].

3. **Federated Learning (FL) & Model Lifecycle Management (LCM)**
   * **Architectures:** Decentralized Federated Averaging (FedAvg/FedProx) paired with Statistical Drift Detectors (KL-divergence / Wasserstein distance monitors).
   * **Mechanism:** Trains global RAN models across distributed gNBs without transmitting raw user I/Q or privacy-sensitive telemetry over capacity-constrained fronthaul links. LCM algorithms continuously monitor inference confidence and trigger deterministic fallback to classical non-AI algorithms if distribution drift occurs.

### 3.4 What the whitepaper supports

"Figures" here means the original impact figures, now listed in [Section 3.8](#38-source-check-of-the-original-figures).

| Item in Sections 3.1–3.3 | Method in the whitepaper? | Figures in the whitepaper? |
|---|---|---|
| Three-stage evolution | Yes [WP p.7–8]. Stage 3 means AI in *almost all* blocks | – |
| Neural receivers | Yes: DeepRx, hybrid and real-time GPU receivers [WP p.8–9] | No |
| CSI compression and prediction | Yes: autoencoders, transformers, recurrent networks [WP p.15–18] | No |
| Learned waveforms and constellations | Yes [WP p.10–11] | No |
| Positioning and ISAC | Yes [WP p.50–54]. Centimeter accuracy is given as a *requirement*, not a result | No |
| Beam management | Yes [WP p.22–25] | Different ones ([Section 4.9](#49-results-reported-in-the-literature)) |
| MU-MIMO pairing and scheduling | Yes: DQN, DDPG, PPO, SAC [WP p.25–28] | Different ones ([Section 4.9](#49-results-reported-in-the-literature)) |
| RIS and distributed MIMO | Yes [WP p.35–38]. Physics-informed networks are not mentioned | No |
| 5G/6G spectrum sharing | Partly: 4G/5G sharing with DQN [WP p.30] | – |
| Predictive handover | Yes, for terrestrial networks [WP p.33–34]. Satellite handover is not covered | Different ones ([Section 4.9](#49-results-reported-in-the-literature)) |
| Energy saving | Yes [WP p.40–44] | Different ones ([Section 3.6](#36-base-station-sleep-modes)) |
| Federated learning and LCM | Yes, for several uses [WP p.15, p.18, p.46] | – |

### 3.5 RAN operations and network management

This area is only touched on in Section 3.3. All results below were reported by individual papers and summarized in the whitepaper.

| Task | AI approach | Reported result |
|---|---|---|
| **Traffic steering** | Reinforcement learning per user in O-RAN | Up to 50% better throughput and spectral efficiency, in ns-3 simulation [WP p.45] |
| **Service function chaining** | Graph neural network | 20% better resource use, 5% more throughput [WP p.45] |
| **Fault prediction** (FALCON) | Random forest on infrastructure, platform and RAN telemetry | Over 98% accuracy and F1 [WP p.47] |
| **Root-cause analysis** (Simba) | Graph network plus transformer | Outperforms LTE-focused solutions; uses simulated data [WP p.47–48] |
| **DDoS detection** (TenaxDoS) | Federated plus continual learning | Over 98.8% accuracy [WP p.46] |
| **Attack detection** (6G-XSEC) | Unsupervised model plus an LLM for explanation | 100% on five documented attacks [WP p.47] |
| **xApp conflict detection** (GRAPHICA) | Graph neural network | Over 98% F1 [WP p.48] |
| **Slice demand forecasting** | CNN and RNN with hysteresis rules | Up to 91% accuracy [WP p.49] |

**Points to watch**

- **Conflicting xApps and rApps.** Apps from different vendors can set opposing policies and degrade service. The conflicts may be direct, indirect or implicit [WP p.47–48].
- **High accuracy can mislead.** Faults are rare, so report precision, recall and false alarms per day as well as accuracy [GEN].
- **Scaling remains open.** The whitepaper names model overhead, privacy and limited edge resources as barriers to adoption [WP p.48].

### 3.6 Base station sleep modes

About 95% of a mobile radio network product's life-cycle emissions occur during use, so operating energy is the main target [WP p.40]. Deeper sleep saves more but takes longer to leave [WP p.41–42]:

| Mode | What is switched off | Time scale |
|---|---|---|
| Micro sleep | Power amplifier | About one symbol |
| Light sleep | Analog front end (mixer, DAC, synthesizer) | Milliseconds |
| Deep sleep | Digital baseband processing and analog front end | At least tens of milliseconds |
| Carrier shutdown | Power amplifier, transceiver, DPD chips, some baseband | Seconds; minutes with network coordination |
| Hibernate | All radio components | Minutes |

- **AI's role:** predict traffic so the station picks the right mode and wakes in time. One LSTM-based method reported about **15%** lower base station power while keeping queues stable [WP p.42].
- **Antenna muting:** switch off some antennas while still meeting each user's throughput needs [WP p.43–44].
- **Signal timing matters too.** Sending SSB and SIB1 less often saved up to 84.8% in 3GPP simulations, but access delay grows in proportion [S11].

### 3.7 New architectures and emerging topics

| Topic | What AI does | Main difficulty |
|---|---|---|
| **Distributed MIMO** | Power control, access-point selection, user clustering | Supervised models did *worse* than the baseline under shadow fading and mobility [WP p.36] |
| **RIS** | Channel estimation, phase-shift control | The combined channel through the surface is hard to measure in real time [WP p.37–38] |
| **Extremely large MIMO** | Near-field channel estimation and beam training | Beams depend on distance as well as angle, which raises training overhead [WP p.38–39] |
| **Digital twins** | Train and test models safely, including on the Colosseum emulator | The twin must follow real conditions closely [WP p.56–57] |
| **Semantic communication** | Send meaning instead of exact bits | Needs shared background knowledge and large training sets [WP p.54–55] |
| **LLM-designed schedulers** (ALLSTaR) | Generate scheduler code from stated intent | Early stage; 18 algorithms compared on a 5G testbed [WP p.28] |

### 3.8 Source check of the original figures

Every figure that was marked [BASE] in Sections 1, 3, 5 and 6 was searched for in December 2026, and the ones without a source were searched for a second time. "Not found" means the search failed, not that the claim is proven false.

**Verdicts:** ✅ supported · 🟡 partly supported, or true only under narrower conditions · ❌ wrong as written · ⚪ no source found

| Original figure | Verdict | What the sources say |
|---|---|---|
| Up to 100% of DMRS removed | 🟡 | Shown in simulation only [S15] |
| 10–20% better spectral efficiency without pilots | 🟡 | 4–8% from removing pilots; 18% or more only if the cyclic prefix goes too [S15, S16] |
| 25% better SINR with amplifier distortion | ⚪ | Not found in two searches. Different measure found: 19% more link range [S17] |
| 70–85% less CSI feedback | 🟡 | 8–79% across companies; one outlier near 83% [S10] |
| Over 90% cosine similarity | 🟡 | With 75% compression: 0.99 indoor, 0.91 outdoor. With 94%: 0.93 indoor but only 0.79 outdoor. Simulated, and measured against uncompressed CSI, not against today's codebooks [S37] |
| 0.5–1.5 dB from learned waveforms | 🟡 | 0.3 dB to 2.5 dB, depending on phase noise and what is learned [S18, S19] |
| 10 cm to sub-meter positioning | 🟡 | Below 0.4 m and 1 m in 3GPP results [S10]; about 0.06 m read from the Ericsson chart [READ p.5]. All simulated |
| 70% less beam-sweeping overhead | ✅ | 75% fewer beams measured, with some loss of accuracy [S10] |
| 70% less initial access latency | 🟡 | A simulation swept 6–7 of 24 beams (about 70–75% fewer) with near-100% accuracy in line of sight. Sweeping dominates access time, but no total latency figure is given [S38] |
| 8.9 bit/s/Hz multi-cell average | ⚪ | Not found in two searches |
| Sub-millisecond beam recovery | ⚪ | Not found in two searches |
| 35% lower URLLC/XR latency | 🟡 | 25.6% on average, up to 33.6%, but for ordinary apps rather than URLLC [S14] |
| 0.9–1.4 ms RAN loop | ⚪ | Not found in two searches. Different measures found: 14.5–32 ms average air-interface latency in a field trial [S14], and under 0.45 ms for a control loop inside the base station [S41] |
| 20–30% better cell-edge throughput | 🟡 | 1.3x in early vendor results [S27] |
| RIS coverage from 70% to over 99% | 🟡 | 77% to 95%, and 46% to 95%, in simulation [S21] |
| RIS giving 2x–3x spectral efficiency | 🟡 | One field trial raised the throughput of two users to 3.5x and 4.6x. That is throughput with several surfaces, not a network-wide spectral efficiency gain [S39] |
| Over 50% fewer handover failures and ping-pongs | 🟡 | True in some simulations, not in general [S12, S22, S23] |
| The same at 1,000 km/h | ⚪ | Not found in two searches |
| 27% average energy saving | ✅ | 26.6% in a field trial, of which AI added about 5 points [S14] |
| About 80% saving at low load | 🟡 | Up to 84.8%, from sending common signals less often. This is **not** an AI gain [S11] |
| SSB period up to 160 ms | ✅ | Already the maximum in 5G, so not new. Longer periods increase access delay [S11] |
| 1,024 elements, 400 MHz | ✅ | Described as a 6G direction [S28] |
| AI model split at 1.5 Gbit/s, 10 ms | ✅ | A 3GPP requirement for factory robots [S13] |
| RAN sites 20–30% utilized | ✅ | Below 25% [S25] and 30–40% [S26]; mostly vendor sources |
| 36 Gbit/s, under 10 ms, 20 carriers **on FR2** | ❌ | The demo is real, but it used **FR1**: 20 cells of 100 MHz [S24] |
| 1 Tbps peak, 0.1 ms latency | 🟡 | Samsung's 2020 vision [S29], not an IMT-2030 target |
| 100 bit/s/Hz, 1,000 km/h | 🟡 | A 2019 paper that calls its own table speculative [S30] |
| 10 Gbit/s per user, 100x energy efficiency | 🟡 | Listed as 6G expectations in a 2023 survey [S40]; a second survey also cites 1–10 Gbit/s per user as typical [S32]. Not formal requirements |

### <mark>3.9 Algorithms needed for a 6G RAN</mark>

A 6G RAN still needs a complete set of conventional RRM or Scheduler algorithms. The system must work without AI [S43], and every AI method needs a baseline to beat and a fallback. 
3GPP mostly specifies signals, data and procedures. For AI in the RAN, RAN3 states that the design of algorithms and models is left to the implementation [UPD p.39], 
so this is where independent research has the most freedom.

The "conventional" columns below are general engineering knowledge [GEN]. The status columns show the position in December 2026.

#### Radio algorithms (Layer 1)

| Function | Conventional algorithm | AI candidate | 6G status |
|---|---|---|---|
| **Data channel coding** | LDPC with layered min-sum decoding | Learned decoder scaling [GEN] | LDPC agreed, with a third base graph for the highest rates; its structure is open [UPD p.14–15] |
| **Control channel coding** | Polar codes with successive-cancellation list decoding | – | Polar agreed above 11 bits; short codes are open [UPD p.14–15] |
| **Waveform and peak power** | CP-OFDM, DFT-s-OFDM with spectrum shaping | Learned waveform | Both waveforms agreed [UPD p.13–14] |
| **Modulation** | QAM with soft demapping | Learned constellations | Up to 1024QAM downlink. **No consensus on any constellation shaping** [UPD p.14–15] |
| **Channel estimation and detection** | LMMSE estimation; MMSE-IRC or reduced maximum-likelihood detection | Neural receiver with fewer pilots | Under study [UPD p.22] |
| **Amplifier distortion** | Digital pre-distortion; polynomial post-distortion | AI post-distortion at the base station | Under study in RAN4 [UPD p.45] |
| **CSI acquisition** | Codebook search at the UE; SRS with channel reciprocity | CSI compression and prediction | Implicit reports agreed; 128, 256 or 512 ports open [UPD p.18] |
| **MU-MIMO precoding** | Regularized zero-forcing; WMMSE | Unfolded WMMSE [S45] | Multi-user MIMO from one site agreed; 8, 12 or 16 layers per UE open [UPD p.17] |
| **Near-field channel estimation** | Polar-domain sparse recovery [S48] | Learned estimators | Up to 2,304 antenna elements in the study scenarios [UPD p.17] |
| **Beam management** | Beam sweeping, then refinement | Beam prediction | Sweeping agreed; prediction under study [UPD p.17–18] |
| **Multi-site cooperation** | Dynamic clustering with scalable MMSE combining [S50] | Learned clustering and power control | Several schemes under study [UPD p.17] |
| **Initial access** | Correlation-based detection of sync signals and preambles | Beam prediction during access | 4-step access agreed; sync period of 20–160 ms open [UPD p.16] |
| **Sub-band full duplex** | Self-interference cancellation; cross-link interference measurement | – | Semi-static operation agreed at the base station [UPD p.20] |
| **Sensing** | Delay-Doppler periodogram with CFAR detection; MUSIC for finer resolution [S49] | Learned detection and clutter removal | Starts from CP-OFDM; reference signals open [UPD p.22–23] |
| **Satellite links** | Time and Doppler pre-compensation from satellite position data | – | Agreed with GNSS; methods without GNSS are open [UPD p.24] |

#### Resource and network algorithms (Layers 2–3 and RAN operations)

| Function | Conventional algorithm | AI candidate | 6G status |
|---|---|---|---|
| **Link adaptation** | Outer-loop link adaptation (OLLA) | Reinforcement learning [S47] | RAN4 is studying a reference outer loop for tests [UPD p.45] |
| **Scheduling** | Proportional fair, with priority and delay weights | Reinforcement learning [S51] | Dynamic and configured grants agreed; UEs can report expected bursts [UPD p.33] |
| **Retransmission** | HARQ with soft combining | – | Asynchronous and adaptive in both directions [UPD p.19] |
| **Uplink power control** | Fractional path-loss compensation with closed-loop correction | Path-loss prediction | A candidate use case in RAN1 [S35] |
| **5G/6G spectrum sharing** | Joint scheduling on aligned resource blocks | Traffic prediction | Sharing agreed; some control-channel details open [UPD p.11–12] |
| **Handover** | Measurement events with hysteresis and time-to-trigger | Prediction of cell quality, beam quality and events | RAN2 has confirmed four prediction use cases [UPD p.27] |
| **Load balancing** | Threshold-based handover offsets | Load prediction | Outputs agreed: predicted load and handover strategy [UPD p.39] |
| **Energy saving** | Rule-based cell and carrier switch-off | Traffic prediction and learned control | Outputs agreed: cell activation and handover strategy [UPD p.39] |
| **UE energy saving** | Discontinuous reception with a wake-up signal | – | Wake-up signal agreed for paging [UPD p.20–21] |
| **Network slicing** | Priority or quota-based resource shares | Safe reinforcement learning [S52] | Specified for AI in Release 19 (Section 5.1) |
| **AI life cycle** | Threshold monitoring and fallback | Drift detection | Five functions agreed, including monitoring and fallback [UPD p.30] |

#### Security algorithms

Security needs four kinds of algorithm: standard cryptography, AI that detects attacks, protection for the AI itself, and methods that use the radio channel. The first is being standardized. The other three are mostly research. [Section 7.3](#73-security-of-ai-in-the-ran) covers the threats.

**Standard protection of the radio link**

| Function | Algorithm | 6G status |
|---|---|---|
| **Encryption and integrity** | Authenticated encryption, which does both in one operation | Protection applies to control and user data [UPD p.32–33] |
| **256-bit algorithms** | AES, SNOW 5G and ZUC | Interim: AES and SNOW 5G mandatory to support, ZUC optional [S53] |
| **128-bit algorithms** | AES, SNOW 3G and ZUC | Interim: kept for the radio link with the same split; open for core-network signaling [S53] |
| **Integrity code length** (256-bit algorithms) | Fixed length for each traffic type | Interim: 64 bits for signaling, 32 bits for user data [S53] |
| **Layer 2 control messages** | Integrity protection, or recovery without cryptography | Open: no consensus on how serious the risk is [S53] |

**AI that detects attacks**

| Threat | Conventional method | AI method | Reported result |
|---|---|---|---|
| **Jamming, seen in the radio signal** | Energy or correlation threshold | Deep network on the 5G synchronization signal | 96.4% detection of weak jamming [S55] |
| **Jamming, seen in network counters** | Statistical change detection | Classifiers and sequence models | On the hardest test, learned models found 29–47% of jamming; a statistical method found 96%, with more false alarms overall [S54] |
| **False base station, seen by the network** | Rules on cell identity | Anomaly detection on signal-strength reports | 75–95% of false positions found at 0.5% false positives, in LTE simulation [S56] |
| **False base station, seen by the phone** | Heuristic rules | LSTM with attention on signaling traces | 96% accuracy, about 3% false positives [S57] |
| **Signaling attacks** | Rules and rate limits | Cross-layer deep learning | Over 85% accuracy [WP p.57] |
| **Fronthaul timing attacks** | Rule-based checks | Transformer and CNN | Over 97.5% accuracy [WP p.48] |

**Protecting the AI itself**

| Threat | Defense | What is known |
|---|---|---|
| **Changed inputs to an xApp** | Distillation: a second model learns softened outputs of the first | Attacks cut a classifier's accuracy by up to 100%; the defended model reached up to 98.3% [S58]. **A later attack still worked against distillation and adversarial training** [S59] |
| **Interfering signals aimed at a model** | Randomized smoothing: add noise so that small changes cannot flip the result | Gives a provable guarantee for small changes. Adding a spectral filter improved it in simulation [S60]. Attacks that ignored the channel failed [S65] |
| **Poisoned updates in federated learning** | Replace the average of the updates with a median or trimmed mean | Proven error bounds when only a limited share of participants is malicious [S61] |
| **Bad inputs to a learned controller** | Autoencoder that filters inputs | Up to 70% fewer wrong decisions [WP p.57] |
| **Any undetected failure** | Safety layer and fallback (algorithm 6 below) | Limits the damage but does not detect the attack [GEN] |

**Physical-layer security**

| Function | Method | Main limit |
|---|---|---|
| **Transmitter fingerprinting** | Deep network identifies a device from its hardware imperfections | Over 99% accuracy on the same day, but lower on another day, in Wi-Fi tests [S62] |
| **Secure beamforming** | Send artificial noise where the intended receiver cannot hear it | Needs good channel knowledge of the intended receiver [S63] |
| **Keys from the channel** | Both ends derive a key from the same channel | Needs uplink and downlink to match. A neural network can map between bands in FDD, shown numerically [S64] |
| **Secure beamforming with sensing** | Predict the next beam and aim noise at a tracked eavesdropper ([Section 3.10](#310-learning-models-for-6g-ran-use-cases)) | Works only if radar can see the eavesdropper; simulation only [S79, S81] |

These methods add to cryptography and do not replace it [GEN].

**What this means for research?**

- **Test outside the training network.** Detection rates above come from different data and cannot be compared with each other. The jamming study shows how far a learned detector can fall in new conditions [S54].
- **Test against stronger attacks than the defense was designed for.** A black-box attack, made without inside knowledge of the model, still worked against distillation [S59].
- **There is a standards gap.** 3GPP's security study has 11 areas, including UE AI agents, the data framework and sensing. None is dedicated to attacks on AI models in the RAN [S53].

#### Six algorithms worth implementing first

These are good starting points because they are simple to test and widely used as baselines, and several have a published improved version. The steps are standard textbook forms [GEN] unless a source is given.

**1. Outer-loop link adaptation (OLLA).** It corrects the reported SINR so that the block error rate settles at a target.

```text
effective SINR = reported SINR + offset
on ACK:   offset = offset + step_up
on NACK:  offset = offset - step_down
with step_up = step_down x target / (1 - target)
```

- **Weakness:** one fixed step size suits no speed perfectly: small steps react slowly, large steps are unstable.
- **Published improvement:** SALAD infers the SINR from ACK/NACK feedback and gave up to **15%** more throughput than several OLLA versions on a 5G testbed [S46]. A reinforcement-learning policy gave about **10%** more, and about **20%** at high mobility, in 5G benchmarks [S47].

**2. Proportional fair scheduling.** It balances total throughput against fairness.

```text
for each resource block: serve the user with the highest
    achievable rate now / average rate so far
then update every user's average rate
```

- **Weakness:** it ignores delay deadlines and future traffic.
- **Published improvement:** Nokia's learned schedulers beat their rule-based rivals in 5G system simulations, with the clearest gains for cell-edge users under bursty traffic [S51].

**3. WMMSE precoding.** It searches for beams that maximize the weighted sum rate of several users.

```text
start from any beams within the power limit, then repeat:
  1. compute each user's best receive filter
  2. set each user's weight from its remaining error
  3. update all beams for those filters and weights, within the power limit
```

- **Weakness:** the matrix operations in every round are costly, and it finds only a local optimum.
- **Published improvement:** deep unfolding turns a fixed number of rounds into trainable layers. In most simulated settings it matched or beat WMMSE with the same number of rounds, at lower cost [S45].

**4. OFDM sensing.** It turns the communication signal into a radar.

```text
1. divide the received symbols by the known transmitted symbols
2. inverse FFT over subcarriers -> delay  -> distance
3. FFT over OFDM symbols        -> Doppler -> speed
4. CFAR threshold               -> list of detected objects
```

- **Quick check:** distance resolution is c / (2 x bandwidth), so 400 MHz separates objects about **0.4 m** apart. This is resolution, not accuracy. The 6G minimum is 2 m horizontal accuracy indoors, with 95% detection and 5% false alarms [S31].
- **Trade-off:** MUSIC resolves closer objects but needs a good estimate of how many there are [S49].

**5. Near-field channel estimation.** Very large arrays see curved wavefronts, so a beam depends on distance as well as angle.

- **When it matters:** inside the Rayleigh distance, 2 x (array size)² / wavelength. A 1 m array at 7 GHz gives about **47 m**.
- **Method:** build a dictionary over angle *and* distance, then pick the few strongest paths one by one with orthogonal matching pursuit. Angle-only methods lose accuracy here [S48].

**6. Safety layer for learned control.** It lets a learned policy act only within safe limits.

```text
1. the policy proposes an action
2. a cost model predicts whether it breaks a limit (such as delay)
3. if it does, use the nearest safe action
4. if monitoring shows repeated failures, return to the rule-based method
```

- **Published result:** SafeSlice, which uses steps 1–3 for network slicing, reported up to **93%** fewer instantaneous delay violations than its baselines [S52]. Step 4 is an addition based on the 3GPP fallback principle [UPD p.30].

#### Where to focus

- **Safest to build on:** algorithms for agreed items, such as LDPC and polar decoding, CP-OFDM reception, multi-user precoding, link adaptation and scheduling. A late 3GPP decision is unlikely to undo this work.
- **Most open for research:** sparse-pilot receivers, CSI compression, beam prediction and sensing signals. RAN1's choices are due in **March 2027** [UPD p.49–50].
- **Highest risk for 6G Release 21:** learned constellations, since RAN1 found no consensus on shaping.
- **Link to the plan:** algorithms 1, 2 and 6 fit questions 5 and 8 in [Section 8.2](#82-candidate-research-questions).
- **Security:** attack detection that still works in a new network, and defenses for xApp models. Both suit independent work, and question 9 covers the first. Secure beamforming with sensing is a longer-term topic (question 10).

### <mark>3.10 Learning models for 6G RAN use cases</mark>

Sections 3.1–3.9 name many learning models inside single use cases. This section explains the models themselves: how they learn, what they are built from, and **in which RAN layer each one is used**.

> **What "adopted" means here.** 3GPP specifies signaling, data and performance requirements. It does not say "use a transformer". RAN3 leaves algorithm and model design to the implementation [UPD p.39]. So a *use case* can be specified while the *model type* stays a research or vendor choice. Status labels: **Specified** (the use case is in a 3GPP release), **Study** (a 6G candidate), **Vendor choice** (runs inside a product, no standard needed), **Research** (papers only).

#### RAN layers and where the models run

The time limit of each layer decides which models are possible. Time scales are general engineering values [GEN]; the RIC range is confirmed in [S74].

| RAN layer | Runs in | Time limit | Data the model sees | Models mostly used | Status |
|---|---|---|---|---|---|
| **RF and front end** | Radio unit, UE | Below one symbol to one slot | I/Q samples, amplifier output | Small neural networks for distortion | Study (post-distortion); otherwise vendor choice |
| **Layer 1: PHY** | Distributed unit (DU), UE | Within a slot, 1 ms or less | Resource grid, pilots, CSI, beam power | CNN, transformer, autoencoder, recurrent network, deep unfolding | Specified for beams, positioning and CSI prediction; Study for the rest |
| **Layer 2: MAC** | DU | Every slot, about 0.1–1 ms | Channel quality, buffers, ACK/NACK, delay | Deep reinforcement learning, graph network, transformer | Vendor choice |
| **Upper Layer 2: RLC, PDCP, SDAP** | DU (RLC), central unit (PDCP, SDAP) | Milliseconds | Queue length, delay, retransmissions | Few found (see the gap note below) | Research |
| **Layer 3: RRC** | Central unit (CU), UE | Tens of milliseconds and more | Measurement reports, cell load, signaling messages | LSTM, transformer, time-series models | Specified in part; 6G prediction cases confirmed by RAN2 |
| **Near-real-time RIC** (O-RAN) | xApp | 10 ms – 1 s | KPIs per UE, cell and slice | Reinforcement learning, graph network, small classifiers | Research and vendor products |
| **Non-real-time RIC and management** (O-RAN, OAM) | rApp, SMO | Above 1 s | Traffic history, alarms, configuration | Forecasting, federated learning, tree models, LLMs | RAN3 outputs agreed for energy, mobility and load; models are a vendor choice |

The RIC is an O-RAN element beside the 3GPP protocol layers, not a layer itself.

#### How the models learn

| Learning method | How it works | RAN use and layer | Main weakness |
|---|---|---|---|
| **Supervised** | Minimize the error against a known answer, such as the squared error between true and estimated channel | Receivers, channel estimation, beam prediction, positioning (L1); load prediction (L3) | Needs labels. The true channel is hard to know outside simulation |
| **Unsupervised, objective as the loss** | Use the network goal itself, such as negative sum rate, as the loss | Precoding and power control (L1/L2) | Needs a goal that can be differentiated |
| **Self-supervised** | Hide part of the data and predict it, then reuse the learned features | Channel foundation models (L1) | Large, varied datasets and long training |
| **Reinforcement learning (RL)** | An agent sees a state, takes an action and receives a reward; it maximizes long-term reward | Scheduling and link adaptation (L2); steering, slicing and sleep control (RIC) | Trial and error can harm live users |
| **Offline RL** | Learn only from logged data, with no live trial and error | Scheduling (L2); traffic steering (RIC) | Depends critically on which policy produced the logs [S70] |
| **Multi-agent RL** | Many agents, such as cells, learn together | Power control, spectrum sharing (L2/RIC) | Each agent's environment keeps changing |
| **Federated** | Sites train locally and share only model updates | CSI prediction (L1); anomaly detection (management) | Sites have different data; updates can be poisoned (Section 3.9) |
| **Split** | Early layers run at one node, later layers at another | Two-sided CSI (L1); training across both RICs | Frequent transfers of data and gradients are costly [S73] |
| **Transfer and fine-tuning** | Start from a trained model and adapt it with a little local data | Site-specific receivers [S66], positioning (L1) | Needs safe local data collection |
| **Meta-learning** | Train across many tasks so that a new one needs few samples | Demodulation from few pilots [S77]; channel prediction in a new environment [S78] (L1) | Heavy training; shown in simulation |
| **Continual** | Keep learning without forgetting old conditions | Attack detection (management) [WP p.46] | Hard to validate a model that keeps changing |

#### What the models are built from

| Network type | Why it fits radio data | RAN use and layer | Cost or limit |
|---|---|---|---|
| **MLP** (fully connected) | General mapping from inputs to outputs | Power control (L2), xApp classifiers | Scales poorly as users increase [WP p.20] |
| **CNN, ResNet** | The time-frequency grid behaves like an image with local patterns | Neural receivers, channel estimation (L1), spectrum sensing | Sees only a limited area at a time [WP p.18] |
| **RNN, LSTM, GRU** | Keeps a memory of past values | CSI prediction (L1), traffic forecasting (management) | Errors build up over long predictions [WP p.18] |
| **Transformer** | Attention links distant antennas, subcarriers and time steps | CSI feedback, precoding (L1), scheduling (L2) | Cost grows with the square of the sequence length [S72] |
| **State-space (Mamba)** | Selective memory with cost that grows linearly | CSI prediction (L1) | New; simulation results only [S71, S72] |
| **Graph network** | Cells, users and links form a graph of any size | Power control (L2), conflict detection (RIC), root-cause analysis | Needs a correct and current graph [GEN] |
| **Autoencoder** | Encoder compresses, decoder rebuilds | CSI compression (L1), anomaly detection (management) | Two-sided use needs vendor cooperation |
| **Deep unfolding** | Each step of a known algorithm becomes a trainable layer | WMMSE precoding (L1) [S45] | Limited to problems with a good iterative algorithm |
| **Diffusion, GAN** | Learn the distribution of real channels | Channel estimation (L1), synthetic training data | Many steps per estimate make diffusion slow |
| **Wireless foundation model** | One pretrained model serves many tasks | Beam prediction, line-of-sight detection (L1) [S69] | Size, and proof on real networks |
| **LLM** | Reads text, logs and operator intent | Signaling-attack detection (RIC), intent handling and scheduler design (management) | Too slow for Layers 1 and 2 |
| **Trees, clustering, SVM** | Simple, fast and easy to explain | Fault prediction, user grouping, spectrum sensing | Weak on raw radio signals [GEN] |
| **Spiking network** | Neurons act only when the input changes | Low-power receivers (L1) [WP p.9] | Early prototypes |

#### Layer 1 (PHY): estimation and compression

Layer 1 problems have clear inputs and outputs, so supervised learning dominates. The hard limit is time: the result is needed within the slot.

**Neural receiver.** The input is the received resource grid after the FFT, and the output is a log-likelihood ratio for every coded bit, which goes to the normal LDPC decoder. DeepRx does this with a ResNet-style CNN [WP p.8]. Training usually minimizes the cross-entropy between predicted and sent bits [GEN]. One 5G-compliant multi-user design runs in **under 1 ms** on a data-center GPU. Shrinking it to meet that limit cost **less than 0.7 dB** against the larger version, and it handles changing modulation without retraining [S66]. A lighter option replaces only the demapper, at much lower complexity [WP p.9]. *Runs in: DU (uplink) or UE (downlink). Status: Study.*

**Channel estimation.** Two approaches compete:

- *One-pass models.* A CNN treats the pilot estimates as a low-resolution, noisy image and restores the full grid [WP p.14]. It is fast, but tied to its training channels.
- *Generative models.* A diffusion or score-based model learns what real channels look like, then refines an estimate step by step to match the received pilots. One study reported up to **5 dB** gain over supervised models and robust results on channels it was not trained on [S67]. Another halved the pilots, but needed about **4–10 ms** per estimate [S68]. That is still too slow for a slot of 1 ms or less.

*Runs in: DU or UE. Status: AI receivers with fewer pilots are under Study; generative estimators are Research.*

**CSI compression.** The UE's encoder turns the channel matrix into a short codeword, and the base station's decoder rebuilds it. CsiNet used CNNs. Later designs use attention because it links distant antennas and subcarriers. A mixed design keeps a small CNN in the UE and puts the transformer in the base station, which suits the UE's limited power [WP p.16]. *Runs in: UE and DU together (two-sided). Status: Release 20 work, core part due March 2027 [S33].*

**CSI prediction.** Channel reports are out of date by the time they are used. Recurrent networks were the first choice for this time series. Transformers followed, because recurrent networks pass errors forward [WP p.17–18]. State-space models are the newest option: one used about **half the parameters** of its baselines [S71]. A hybrid was **9–12%** more accurate and **2.9x faster** than LLM-based predictors [S72]. *Runs in: UE or DU. Status: Specified in Release 19 for prediction over time.*

**Beam management.** The model measures a small set of beams (Set B) and predicts the best beam in a larger set (Set A), either now (spatial) or later (temporal) [WP p.25]. CNNs suit the spatial case, LSTMs and transformers the temporal case, and RL can follow a route using a radio map [WP p.23–25]. *Runs in: UE or DU; measured in L1 and used by the L2 scheduler. Status: Specified in Release 19; extensions under Study.*

**Precoding.** Transformers work well here because reordering the users simply reorders the beams, and they cope with different numbers of users [WP p.20]. Deep unfolding keeps the WMMSE structure but replaces its costly matrix steps with simpler, trainable ones [S45]. A precoding foundation model came close to WMMSE with **8x less complexity**, without site-specific training [WP p.22]. *Runs in: DU. Status: Vendor choice.*

**Positioning and sensing.** CNNs and transformers map channel responses to a position, or to intermediate values such as arrival time [WP p.53–54]. Sensing work uses CNNs, end-to-end autoencoders and RL for joint beam design [WP p.51–52]. *Runs in: UE, base station or the location function in the core network. Status: positioning Specified in Release 19; AI for sensing is Research.*

#### Secure predictive beamforming for ISAC (Layer 1)

> **Status: Research.** Sensing is part of the 6G study, but AI-based secure beamforming is not a listed 3GPP use case in the sources read here. All results below are simulations.

**The problem.** In ISAC, one signal carries data and also lights up a target, so its echo can be measured. Two security risks follow:

- **The target can be the eavesdropper.** Sensing needs strong power on the target, and that power also carries user data. A drone being tracked could read it.
- **Others can use the echoes.** A hidden receiver can pick up the scattered signal and do its own sensing. 3GPP concludes that this *cannot be prevented* [S85].

**Why predict?** Users and targets move, so a beam based on the last measurement points at the wrong place. Predictive beamforming outputs the beam for the *next* slot directly.

**How a learned design works**

```text
input   = channel estimates (or radar echoes) from the past few slots
model   = network for time series: CNN + LSTM, or transformer
output  = beams for data, sensing and artificial noise in the next slot
goal    = maximize  worst-case secrecy rate - weight x sensing error bound
limits  = total transmit power, minimum sensing accuracy
```

- **Secrecy rate** is the user's data rate minus the rate the eavesdropper could decode. It is the main security measure.
- **Sensing error bound** is usually the Cramér-Rao bound (CRLB): the lowest error any unbiased estimator can reach. A lower bound means better sensing.
- **Training is unsupervised.** The goal itself is the loss, so no "correct beam" labels are needed (see the learning methods above).
- **The weight sets the trade-off.** More sensing power improves tracking but can give the eavesdropper a stronger signal.

**What has been researched**

| Work | Model | What it does | Reported result |
|---|---|---|---|
| **HCL-Net** [S80] | CNN + LSTM, unsupervised | Predicts next-slot beams for vehicles from past channels; no security goal | Sum rate close to a bound with perfect channel knowledge |
| **ECT-Net** [WP p.25] | CNN + transformer | Maps radar echoes straight to beams; no security goal | Better predictive beamforming, with no channel reports needed |
| **ISACformer** [S79] | Transformer, unsupervised | Tracks aerial eavesdroppers by radar and protects several ground users | Close to an upper bound that ignores interference between users |
| **Sensing-guided jamming** [S81] | Radar-aware network | Aims jamming at the likely eavesdropper, without needing its channel | Secrecy rate of about 6.9 against 4.5 and 3.6 nats/s/Hz for two rivals at 20 dB SNR, with perfect angle estimates |
| **Movable antennas** [S82] | Kalman filter + deep RL | Predicts the eavesdropper's path, then sets antennas, beams and noise | Average reward 10–29% above three standard RL methods |
| **Optimization, no AI** [S83, S84] | Iterative solvers | Protects against data *and* sensing eavesdroppers [S83]; uses artificial noise to help sensing too [S84] | The baselines a learned method should beat |

**Where it runs.** Beam prediction belongs in the DU (Layer 1), because the result is needed in every slot. The scheduler in Layer 2 decides how to share power and time between data and sensing. Slower choices, such as the secrecy weight for an area, could sit in the near-real-time RIC. This placement is a suggestion [GEN].

**3GPP position on sensing security**

- **5G study, finished in September 2026.** It covers sensing of aerial objects and includes fake echoes and unauthorized passive sensing. For both, and for sensing privacy, 3GPP agreed that **no solution will be specified**. It suggests that products vary the sensing signal and check results for plausibility, but has not studied how well this works [S85].
- **6G study, still open.** It takes the 5G study as its baseline. So far it covers who may request sensing; the privacy part is still marked "TBD" [S53].

**Limits to keep in mind**

- **Radar must be able to see the eavesdropper.** A drone can be tracked. A silent receiver that looks like any other phone or object cannot be told apart by its echo [GEN].
- **The predictor can be attacked.** Fake echoes could steer the beam to the wrong place. The papers above focus on eavesdropping, not on this.
- **It adds to encryption** and does not replace it (Section 3.9).
- **Simulated channels only.** Test on motion patterns and sites that were not used in training.

#### Layer 2 (MAC): decisions in every slot

Layer 2 chooses *who* gets *which* resources at *what* rate. There is rarely a known right answer, so reinforcement learning dominates.

**Scheduling as an RL problem:**

```text
state   = channel quality, buffer size, delay and past average rate of each user
action  = which user gets each resource block (or which algorithm to apply)
reward  = throughput + fairness - penalty for late packets
policy  = neural network that maps state -> action in one fast pass
```

- **DQN and double DQN** fit discrete choices. The number of user and band combinations explodes, so *action branching* gives each sub-band its own output [WP p.27].
- **DDPG** fits continuous actions and has been used for multi-user pairing and precoder choice [WP p.27].
- **PPO** has been used for uplink traffic with strict deadlines [WP p.26].
- **SAC** with nearest-neighbor search (SMART) came very close to optimal proportional fair, with over **10x less computation** in medium-sized networks [WP p.27].
- **Transformers** let one scheduler handle a changing number of users [WP p.26].
- **Imitation learning** first copies a proportional fair scheduler, which avoids harmful random choices early on [WP p.26].
- **Offline RL** learns from logs. Mixing logs from several poor policies still gave a near-optimal scheduler in simulation [S70].

**Link adaptation** uses RL to correct the reported channel quality from ACK/NACK feedback (Section 3.9) [S47].

**Power control** shows how much the learning method matters. In distributed MIMO, supervised models did *worse* than the baseline under shadow fading and mobility. Unsupervised models trained directly on the network goal matched it without labels [WP p.36]. Graph networks also scale to many links [WP p.33].

*Runs in: DU. Status: Vendor choice. 3GPP does not specify the scheduler, so a new one needs no standard change if it uses existing signaling [GEN].*

> **Research gap: RLC, PDCP and SDAP.** The technical chapters of the whitepaper (p.8–56) never mention these protocols. One O-RAN prototype uses their counters as model *inputs* [S74]. Learned control *inside* them, such as buffer control, packet duplication or reordering timers, looks little studied, but I did not search for it systematically.

#### Layer 3 (RRC): prediction for mobility and load

**Handover prediction.** The input is a history of signal strength for the serving and neighboring cells, sometimes with position. The output is future cell quality, a coming measurement event, or the best target cell and time. This is time-series forecasting, so LSTMs, transformers and similar models are used. One study reported nearly zero handover failures, in simulation [WP p.34]. RAN2 has confirmed four prediction use cases for 6G [UPD p.27], and RAN3 has agreed the outputs: target cell and handover time [UPD p.39]. *Runs in: UE for measurement prediction, CU for the decision. Status: 5G work item in Release 20 (Section 5.2); 6G Study.*

**Load balancing and energy saving.** A forecast model predicts cell load, then a rule or RL policy chooses handovers or which cells to switch off. RAN3 has agreed the outputs, not the models [UPD p.39]. *Runs in: CU or management system; RAN3 has not yet decided where training and inference sit [UPD p.39].*

**Signaling-attack detection.** LSTMs with attention and LLMs read RRC messages (Section 3.9 and below). *Status: Research.*

#### Near-real-time RIC: control across cells (10 ms – 1 s)

- **Traffic steering:** conservative Q-learning, an offline RL method, with a CNN gave up to **50%** better throughput and spectral efficiency, in ns-3 simulation [WP p.45].
- **Slicing:** a PPO agent shares resources between slices [WP p.45]. Safe RL limits violations (Section 3.9) [S52].
- **App conflicts:** graph networks find xApps that work against each other [WP p.48].
- **Is it fast enough?** Small models are. Two xApp classifiers needed **1–25 microseconds** per decision and under **4 ms** end to end on a testbed, trained on synthetic data [S74].
- **LLMs are borderline.** For attack detection, small LLMs averaged about **0.03 s** per message, inside the 1 s limit but slower than its 10 ms lower end, and some raised many false alarms. A reasoning model took **6.7 s** [S75].

#### Non-real-time RIC and management (above 1 s)

- **Traffic forecasting:** LSTMs predict load for sleep modes and slicing [WP p.42, p.45].
- **Fault and anomaly detection:** random forests, autoencoders, GANs and graph networks [WP p.46–47].
- **Training home for other layers:** large models can be trained here and sent down to the DU or near-real-time RIC. Split federated learning shares training between the two RICs but adds transfer cost [S73].
- **LLM agents:** one proposal puts an LLM here to turn operator intent into policies, small language models in the near-real-time RIC, and physical-layer foundation models near the DU [S76]. It is a proof of concept. LLMs have also written scheduler code for testing on a 5G testbed [WP p.28].

#### Choosing a model

| If the problem has... | Start with | Compare against |
|---|---|---|
| A known right answer and a grid of data (L1) | CNN with supervised learning | LMMSE |
| A good but slow iterative algorithm (L1/L2) | Deep unfolding | The same algorithm, same number of rounds |
| A sequence to predict (L1/L3) | LSTM, then a transformer or state-space model | Kalman filter, or "last value stays the same" |
| A goal but no labels (L1/L2) | Unsupervised training on the goal | WMMSE |
| Decisions with delayed effects (L2/RIC) | Offline RL, then careful online tuning with a safety layer | Proportional fair or current rules |
| A changing number of users or cells (L2/RIC) | Graph network or transformer | The same model with fixed size |
| Little local data (any layer) | Fine-tuning, then meta-learning | Training from scratch |

This table is general guidance [GEN], based on the evidence above.

**Points to watch**

- **Match the model to the layer's time limit first,** then compare accuracy.
- **The figures come from separate studies** with different baselines, mostly in simulation. Do not compare them with each other.
- **Link to the plan:** neural receivers fit question 1, fine-tuning question 4, monitoring question 5, graph networks question 7 and learned schedulers question 8 in [Section 8.2](#82-candidate-research-questions).

### <mark>3.11 RF and waveform research papers for 6G radio</mark>

This section reviews **26 papers** on RF design and waveforms: what each one tries to solve, what it found, and what it means for the downlink, the uplink and the scheduler. It is a selection from arXiv and web searches in December 2026, not a complete list.

> **How to read the tables.** *Purpose*, *objective* and *result* come from the papers. *Downlink, uplink and scheduler impact*, *recommended support* and *simulation idea* are engineering judgments made for this file [GEN], except where the text says the authors state them. Most results are simulations with different baselines, so do not compare them with each other.

**What 3GPP has already settled (December 2026)**

| Topic | Position | What it means for research |
|---|---|---|
| Downlink waveform | CP-OFDM, as in 5G [UPD p.13] | A new downlink waveform is a topic for later releases |
| Uplink waveform | CP-OFDM and DFT-s-OFDM. DFT-s-OFDM now supports two layers [UPD p.13] | Lower power peaks with two layers is a timely topic |
| Waveform switching | Semi-static in all RRC states, dynamic when connected [UPD p.13] | The scheduler can choose the uplink waveform per user |
| Low power peaks | Shaping helps pi/2-BPSK. No low-PAPR scheme for 16QAM is pursued [UPD p.14] | Gains for 16QAM must be shown outside the first release |
| OTFS | Discussed, but 3GPP chose to reuse the existing waveforms [S9] | Compare any new waveform with well-tuned OFDM |
| Constellation shaping | No consensus [UPD p.15] | High risk for Release 21 |
| Bandwidth near 7 GHz | Up to 400 MHz downlink and 200 MHz uplink per UE [UPD p.15] | Wider amplifiers, converters and predistortion |
| Sub-band full duplex | Semi-static configuration agreed [UPD p.20] | Dynamic splits are still open research |
| AI distortion correction | Under study in RAN4, on the network side [UPD p.45] | Fits work on P15 |

#### All papers at a glance

*High* = changes how it works; *Medium* = needs new inputs or settings; *Some* or *Low* = minor or indirect; *None* = no direct effect. L1 is the physical layer, and L2 is the MAC layer with the scheduler.

| No. | Topic | RAN layer | Downlink | Uplink | Scheduler | 3GPP standing |
|---|---|---|---|---|---|---|
| P1 | [Two-layer low-peak uplink](https://arxiv.org/abs/2611.00862) | L1 | None | **High** | Medium | Two-layer DFT-s-OFDM agreed; this method is research |
| P2 | [Spectrum extension](https://arxiv.org/abs/2509.19064) | L1, L2 | None | **High** | **High** | Shaping found beneficial for pi/2-BPSK only; no low-PAPR scheme for 16QAM |
| P3 | [Learned shaping filter](https://arxiv.org/abs/2404.16137) | L1 | None | **High** | Low | RAN1 defines no filter coefficients; RAN4 decides the filter requirements |
| P4 | [Asymmetric DFT-s-OFDM](https://doi.org/10.23919/transcom.2025cep0002) | L1, L2 | None | **High** | Medium | Not part of the agreed baseline |
| P5 | [Learned OFDM waveform](https://arxiv.org/abs/2110.10987) | L1 | Some | Some | Medium | Pilot-free and learned designs are candidates only |
| P6 | [Learned waveform with amplifier](https://arxiv.org/abs/2201.05524) | L1 | Some | **High** | Low | Research |
| P7 | [Zak-OTFS or CP-OFDM](https://arxiv.org/abs/2601.15602) | L1, L2 | **High** | **High** | **High** | 3GPP kept the OFDM waveforms of 5G |
| P8 | [AFDM](https://arxiv.org/abs/2602.08163) | L1 | **High** | **High** | Medium | Not in the agreed baseline |
| P9 | [Waveform selection](https://arxiv.org/abs/2605.01587) | L1, L2 | **High** | **High** | **High** | Research |
| P10 | [Satellite waveforms](https://arxiv.org/abs/2602.09834) | L1 | **High** | Some | Low | 6G plans a common OFDM framework for ground and satellite |
| P11 | [Chirped DFT-s-OFDM](https://arxiv.org/abs/2605.17612) | L1 | Some | **High** | Medium | Research |
| P12 | [Sensing resource pattern](https://arxiv.org/abs/2312.12298) | L1, L2 | **High** | Some | **High** | OFDM is the waveform of choice for sensing in 3GPP discussions |
| P13 | [Shaping for sensing](https://arxiv.org/abs/2310.18090) | L1 | **High** | Some | Medium | RAN1 has no consensus on any constellation shaping |
| P14 | [Learning under phase noise](https://arxiv.org/abs/2406.18578) | L1 | Some | Some | Low | Agreed numerology stops at 52.6 GHz [UPD p.15] |
| P15 | [Post-distortion](https://arxiv.org/abs/2508.11792) | L1 | None | **High** | Medium | RAN4 studies network-side compensation |
| P16 | [FR3 predistortion](https://arxiv.org/abs/2607.15441) | RF, L1 | **High** | None | Low | Vendor choice inside the radio unit |
| P17 | [Amplifier-aware power](https://arxiv.org/abs/2604.15977) | L1, L2 | **High** | None | **High** | Vendor choice |
| P18 | [Phase noise in cell-free MIMO](https://arxiv.org/abs/2507.21635) | L1 | **High** | None | Medium | Research |
| P19 | [SBFD field test](https://doi.org/10.1109/OJCOMS.2023.3322592) | RF, L1, L2 | Some | **High** | **High** | Semi-static SBFD agreed |
| P20 | [Self-interference cancellation](https://arxiv.org/abs/2503.02203) | RF, L1 | Some | **High** | Medium | Cancellation is a vendor choice |
| P21 | [Learned SBFD split](https://arxiv.org/abs/2605.14339) | L2 | **High** | **High** | **High** | Only semi-static splits are agreed, so this goes further |
| P22 | [Gigantic MIMO](https://arxiv.org/abs/2407.05630) | RF, L1, L2 | **High** | Some | **High** | Up to 400 MHz downlink and 200 MHz uplink agreed around 7 GHz |
| P23 | [Extreme MIMO limits](https://arxiv.org/abs/2607.28965) | RF, L1, L2 | **High** | **High** | **High** | Reuse of 5G sites around 7 GHz is an agreed aim |
| P24 | [FR3 power model](https://arxiv.org/abs/2510.10647) | RF, L1, L2 | **High** | Some | **High** | Energy efficiency is studied |
| P25 | [FR3 hybrid MIMO](https://arxiv.org/abs/2503.01382) | RF, L1, L2 | Some | **High** | **High** | Vendor choice |
| P26 | [Tri-hybrid MIMO](https://arxiv.org/abs/2505.21971) | RF, L1 | **High** | Some | Medium | Research |

#### Uplink waveforms with lower power peaks

| Paper | Purpose, objective and result | RAN layer and impacted areas | Downlink, uplink and scheduler impact | Recommended support and simulation idea |
|---|---|---|---|---|
| **P1.** [Low-PAPR Rank-2 DFT-s-OFDM Waveform for 6G Uplink](https://arxiv.org/abs/2611.00862), 2026 [S86] | **Purpose:** Two uplink layers raise the data rate, but peak power still limits a phone at the cell edge.<br><br>**Objective:** Swap symbols between the two layers so that the power peaks fall.<br><br>**Result:** 99th-percentile PAPR of the worse layer falls by **1.41 dB**, using six inverse DFTs. | **Layer:** L1 (PUSCH transmitter)<br><br>**Areas:** UE power amplifier, uplink coverage, MIMO precoding, control signaling | **Downlink:** No direct change.<br><br>**Uplink:** More usable transmit power, so two layers work closer to the cell edge.<br><br>**Scheduler:** Can keep rank 2 for weaker users. Must know which symbol assignment was used. | **Support:** Signaling for the chosen assignment, a realistic amplifier model and spatial precoding. The authors name all three as next steps.<br><br>**Simulate:** Compare fixed and swapped assignment for rank 2 on a CDL channel with a Rapp amplifier model. Plot PAPR, BLER and usable transmit power. |
| **P2.** [Optimum Spectrum Extension for PAPR Reduction of DFT-s-OFDM](https://arxiv.org/abs/2509.19064), 2025 [S87] | **Purpose:** Spectrum shaping lowers peaks, but not enough for higher-rate modulation.<br><br>**Objective:** Find the best amount of extra spectrum and frequency shift to add to shaping.<br><br>**Result:** There are **two different optima**: one for lowest PAPR and one for highest rate. Both scale with bandwidth. | **Layer:** L1, L2 (resource allocation)<br><br>**Areas:** Uplink coverage, spectral efficiency, UE filter design | **Downlink:** No direct change.<br><br>**Uplink:** Better coverage in exchange for extra resource blocks.<br><br>**Scheduler:** Must choose the extension size per user from link quality and the user's filter, and budget the extra blocks. | **Support:** Per-user configuration of the extension size, and reporting of the UE's shaping window.<br><br>**Simulate:** Sweep extension from 0 to 50% for QPSK and 16QAM. Find where the power gain outweighs the lost spectrum. |
| **P3.** [Learned Pulse Shaping Design for PAPR Reduction in DFT-s-OFDM](https://arxiv.org/abs/2404.16137), 2024 [S88] | **Purpose:** Hand-made shaping filters may not give the best mix of peak power and errors.<br><br>**Objective:** Learn the shaping filter end to end, under flatness and interference limits.<br><br>**Result:** Lower PAPR than conventional filters, with minimal loss in symbol error rate. | **Layer:** L1<br><br>**Areas:** UE transmit filter, RF flatness and emission limits | **Downlink:** No direct change.<br><br>**Uplink:** Lower back-off for cell-edge users.<br><br>**Scheduler:** Small: modulation and coding tables may need an offset for shaped users. | **Support:** Transparent use, so the base station needs no filter details. RAN4 limits on flatness.<br><br>**Simulate:** Train the filter in Sionna or PyTorch. Test it with an amplifier model and channel not used in training. |
| **P4.** [Low-PAPR 6G Waveform and Modulation Design with 5G NR Backward Compatibility](https://doi.org/10.23919/transcom.2025cep0002), DOCOMO Beijing, 2025 [S89] | **Purpose:** A 6G uplink waveform should save power and still work with 5G equipment.<br><br>**Objective:** Design an asymmetric DFT-s-OFDM with lower peaks.<br><br>**Result:** About **1.6 dB** lower PAPR than DFT-s-OFDM and 7.9 dB lower than CP-OFDM, for one setting (α = 4/3). | **Layer:** L1, L2<br><br>**Areas:** UE amplifier, 5G and 6G coexistence, reference signals | **Downlink:** No direct change.<br><br>**Uplink:** Longer uplink reach, at some cost in spectrum.<br><br>**Scheduler:** Would treat it as one more uplink waveform choice beside the two agreed ones. | **Support:** Capability signaling and a switching rule. Backward compatibility helps on shared 5G/6G carriers.<br><br>**Simulate:** Reproduce the PAPR curve against CP-OFDM and DFT-s-OFDM, then convert it to cell radius with a link budget. |
| **P5.** [Learning OFDM Waveforms with PAPR and ACLR Constraints](https://arxiv.org/abs/2110.10987), 2021 [S90] | **Purpose:** OFDM has high power peaks and leaks power into neighboring channels.<br><br>**Objective:** Learn a modulation and receiver that meet fixed PAPR and leakage limits.<br><br>**Result:** Meets the limits with significant throughput gain over tone reservation, and needs no dedicated pilots. | **Layer:** L1<br><br>**Areas:** Emissions, pilot overhead, receiver design | **Downlink:** Fewer pilots and less leakage.<br><br>**Uplink:** Less back-off, but neural processing in the UE.<br><br>**Scheduler:** Pilot-free blocks change the transport block size and rate calculation. | **Support:** Two-sided model pairing, model monitoring and a CP-OFDM fallback.<br><br>**Simulate:** Rebuild in Sionna. Compare with tone reservation at equal PAPR and leakage, then test at unseen speeds. |
| **P6.** [Waveform Learning for Reduced Out-of-Band Emissions Under a Nonlinear Power Amplifier](https://arxiv.org/abs/2201.05524), Nokia Bell Labs and others, 2022 [S91] | **Purpose:** A driven amplifier spreads power into neighboring channels.<br><br>**Objective:** Train transmitter and receiver together with the amplifier in the loop.<br><br>**Result:** More accurate detection and lower out-of-band emissions than conventional links. | **Layer:** L1<br><br>**Areas:** Power amplifier, adjacent-channel leakage, neighbor carriers | **Downlink:** Could ease emission limits.<br><br>**Uplink:** More transmit power within the same emission limit.<br><br>**Scheduler:** Small: less need to keep users away from carrier edges. | **Support:** Emission tests by RAN4 for learned signals, and joint training between vendors.<br><br>**Simulate:** Put a Rapp or measured amplifier in a differentiable link. Plot leakage and BLER against back-off. |

#### New waveforms, and waveforms for sensing

| Paper | Purpose, objective and result | RAN layer and impacted areas | Downlink, uplink and scheduler impact | Recommended support and simulation idea |
|---|---|---|---|---|
| **P7.** [Does 6G Need a New Waveform: Comparing Zak-OTFS with CP-OFDM](https://arxiv.org/abs/2601.15602), 2026 [S92] | **Purpose:** High speed and large cells break the assumptions behind OFDM.<br><br>**Objective:** Compare spectral efficiency across all 6G propagation conditions.<br><br>**Result:** **Similar** in small, slow cells. Zak-OTFS gains when delay or Doppler spread is high. | **Layer:** L1, L2 (resource grid)<br><br>**Areas:** Pilot design, equalizer, frame structure, high-speed users | **Downlink:** Gains for fast users and large cells only.<br><br>**Uplink:** The same gains, with a more complex receiver at the base station.<br><br>**Scheduler:** Users would share a delay-Doppler grid, not a time-frequency grid. Frequency-selective scheduling must be rethought. | **Support:** Not recommended for early 6G. Study it for trains, aircraft and satellites as an OFDM overlay.<br><br>**Simulate:** Compare both on TDL and CDL channels at 3–500 km/h. Give OFDM its best pilot pattern, or the comparison is unfair. |
| **P8.** [AFDM: Evolving OFDM Towards 6G+](https://arxiv.org/abs/2602.08163), 2026 [S93] | **Purpose:** Fast-changing channels need more robustness, but operators want to keep OFDM hardware.<br><br>**Objective:** Show that a chirp-based waveform can reuse the OFDM chain.<br><br>**Result:** Reuses nearly the whole OFDM chain, with light added pre- and post-processing. | **Layer:** L1<br><br>**Areas:** Baseband chain, sensing, physical-layer security | **Downlink:** Robust to Doppler.<br><br>**Uplink:** Robust to Doppler, but peak power needs checking.<br><br>**Scheduler:** Each symbol spreads over the band, so per-sub-band scheduling gives less gain. | **Support:** Later releases ("6G+"), sharing a carrier with OFDM. Needs chirp-parameter signaling.<br><br>**Simulate:** Add the two chirp steps to an OFDM simulator. Compare BLER at 120 and 500 km/h with equal pilot overhead. |
| **P9.** [Channel-Aware Waveform Selection Criteria Across Different Waveform Domains](https://arxiv.org/abs/2605.01587), 2026 [S94] | **Purpose:** Many waveform studies use channel models that are too simple.<br><br>**Objective:** Compare waveforms on a model with changing paths, and define when to use each.<br><br>**Result:** AFDM and OTFS keep their edge **only** in sparse, steady channels. Tuned OFDM and DFT-s-OFDM are more reliable elsewhere. | **Layer:** L1, L2<br><br>**Areas:** Channel modeling, waveform choice, mobility | **Downlink:** OFDM remains the safe default.<br><br>**Uplink:** DFT-s-OFDM remains competitive.<br><br>**Scheduler:** Suggests choosing the waveform from channel conditions and user location. | **Support:** Waveform switching per user, driven by Doppler and delay measurements.<br><br>**Simulate:** Build a selector that picks the waveform per user. Measure cell throughput against fixed CP-OFDM. |
| **P10.** [6G NTN Waveforms: A Comparison of OTFS, AFDM and OCDM in LEO Satellite Channels](https://arxiv.org/abs/2602.09834), 2026 [S95] | **Purpose:** Low-orbit satellites move fast and cause large Doppler shifts.<br><br>**Objective:** Compare error rates of three waveforms on four 3GPP satellite channel models.<br><br>**Result:** AFDM and OTFS beat OCDM on all four. AFDM beats OTFS on two of them at high SNR. | **Layer:** L1<br><br>**Areas:** Satellite links, Doppler compensation, equalizer | **Downlink:** Fewer errors on satellite downlink.<br><br>**Uplink:** UE amplifier limits still apply.<br><br>**Scheduler:** Small. Long round-trip delay matters more than the waveform. | **Support:** Compare with OFDM plus Doppler pre-compensation before asking for a new waveform.<br><br>**Simulate:** Run the authors' open code and add a Doppler-compensated CP-OFDM baseline. |
| **P11.** [DFT-s-OFDM with Chirping for Integrated Sensing and Communications in 6G and Beyond](https://arxiv.org/abs/2605.17612), 2026 [S96] | **Purpose:** One low-power signal should serve both data and radar-like sensing.<br><br>**Objective:** Add a chirp to DFT-s-OFDM.<br><br>**Result:** Keeps the low PAPR, gains full frequency diversity, and tolerates clipping better than AFDM and OTFS. | **Layer:** L1<br><br>**Areas:** Sensing, UE amplifier, radar receivers | **Downlink:** Usable for base station sensing.<br><br>**Uplink:** Low peaks and better cell-edge reliability.<br><br>**Scheduler:** Would have to reserve sensing resources and wide allocations. | **Support:** Chirp-parameter signaling and coexistence rules with normal DFT-s-OFDM users.<br><br>**Simulate:** Compare plain and chirped versions for BLER, PAPR, and range error under clipping. |
| **P12.** [Waveform Design for OFDM-based ISAC Systems Under Resource Occupancy Constraint](https://arxiv.org/abs/2312.12298), 2023 [S97] | **Purpose:** Gaps in the resource grid create false peaks when the signal is used for sensing.<br><br>**Objective:** Choose which time-frequency resources to fill, within an occupancy limit.<br><br>**Result:** Lower delay and Doppler error bounds for two close targets than earlier methods. | **Layer:** L1, L2 (scheduler)<br><br>**Areas:** Resource grid, sensing accuracy, data capacity | **Downlink:** Sensing takes part of the grid, so data capacity falls.<br><br>**Uplink:** Relevant if uplink signals are used for sensing.<br><br>**Scheduler:** **Direct:** the allocation pattern is itself the waveform design, so sensing becomes one more user to schedule. | **Support:** A sensing-aware scheduler with a set occupancy limit and a priority rule.<br><br>**Simulate:** Schedule data plus one sensing task. Plot data rate against range error for 10–50% occupancy. |
| **P13.** [Probabilistic Constellation Shaping for OFDM-Based ISAC Signaling](https://arxiv.org/abs/2310.18090), 2023 [S98] | **Purpose:** Random data symbols disturb sensing.<br><br>**Objective:** Change how often each constellation point is used, to balance data and sensing.<br><br>**Result:** A tunable trade-off between data rate and sensing quality, better than uniform QAM. | **Layer:** L1<br><br>**Areas:** Modulation, coding chain, sensing | **Downlink:** Better sensing at some loss of rate.<br><br>**Uplink:** Little studied here.<br><br>**Scheduler:** Adds a new control beside modulation and coding: how strongly to shape. | **Support:** New modulation tables and a distribution matcher. Unlikely in the first 6G release.<br><br>**Simulate:** Shape 64-QAM with a Maxwell-Boltzmann distribution. Plot rate against ambiguity sidelobes. |
| **P14.** [Waveform Learning under Phase Noise Impairment for Sub-THz Communications](https://arxiv.org/abs/2406.18578), 2024 [S19] | **Purpose:** Oscillator phase noise grows with frequency and spoils dense constellations.<br><br>**Objective:** Learn constellation and pulse shape under PAPR and leakage limits.<br><br>**Result:** Up to **2.5 dB** gain under strong phase noise, or up to 1.2 dB lower PAPR. | **Layer:** L1<br><br>**Areas:** Oscillator, amplifier, demapper | **Downlink:** Higher rate on short sub-THz links.<br><br>**Uplink:** Lower peaks for weak sub-THz amplifiers.<br><br>**Scheduler:** Small: link adaptation needs tables for the learned constellation. | **Support:** Phase-tracking pilots (PTRS), a phase-noise-aware demapper and a QAM fallback.<br><br>**Simulate:** Train under one phase-noise model and test under another. Report the loss. |

#### Transmitter and receiver impairments

| Paper | Purpose, objective and result | RAN layer and impacted areas | Downlink, uplink and scheduler impact | Recommended support and simulation idea |
|---|---|---|---|---|
| **P15.** [Digital Post-Distortion Architectures for Nonlinear Power Amplifiers: Volterra and Kernel Methods](https://arxiv.org/abs/2508.11792), 2025 [S99] | **Purpose:** Phones waste power when the amplifier runs far below its limit.<br><br>**Objective:** Let the phone distort, and correct it at the base station.<br><br>**Result:** Time-domain correction balances cost and quality best. Memory effects must be modeled. | **Layer:** L1 (base station receiver)<br><br>**Areas:** UE battery, base station compute, emissions | **Downlink:** No direct change.<br><br>**Uplink:** More transmit power and coverage for cell-edge users.<br><br>**Scheduler:** Can grant higher power or modulation to users whose distortion can be corrected. | **Support:** UE signaling of its power state, pilots to learn the distortion, and emission limits, which still apply.<br><br>**Simulate:** Compare no correction, Volterra, kernel and neural correction. Test on an amplifier not seen in training (question 3 in [Section 8.2](#82-candidate-research-questions)). |
| **P16.** [Low Complexity Neural Network Digital Predistortion of Wideband Power Amplifiers through Feature Selection](https://arxiv.org/abs/2607.15441), 2026 [S100] | **Purpose:** Wider 6G carriers make amplifier correction expensive.<br><br>**Objective:** Pick only the useful inputs for a small neural predistorter.<br><br>**Result:** Up to **30%** less computation at similar linearity. | **Layer:** RF, L1 (radio unit)<br><br>**Areas:** Base station energy, EVM, adjacent-channel leakage | **Downlink:** Cleaner signal, which allows higher modulation.<br><br>**Uplink:** No direct change.<br><br>**Scheduler:** Small: cleaner transmission makes 1024QAM usable more often. | **Support:** Local training in the radio unit with a feedback receiver. No standard change needed.<br><br>**Simulate:** Use the released FR3 data. Compare with a generalized memory polynomial at equal operations per sample. |
| **P17.** [Impact of Nonlinear Power Amplifier on Massive MIMO: Machine Learning Prediction Under Realistic Radio Channel](https://arxiv.org/abs/2604.15977), 2026 [S101] | **Purpose:** Distortion from many amplifiers acts as interference, and simple channel models misjudge it.<br><br>**Objective:** Predict each user's signal-to-distortion ratio and set power from it.<br><br>**Result:** About **12%** median gain in user throughput over a fixed operating point. | **Layer:** L1, L2 (power allocation)<br><br>**Areas:** Amplifier operating point, neighbor-cell interference, energy use | **Downlink:** Higher throughput through better per-user power.<br><br>**Uplink:** Not studied.<br><br>**Scheduler:** **Direct:** the scheduler sets power per user from predicted distortion as well as path loss. | **Support:** Channel knowledge at the base station, and amplifier state passed from radio unit to scheduler.<br><br>**Simulate:** Use Sionna RT with a nonlinear amplifier. Compare fixed back-off, best fixed back-off and predicted back-off. |
| **P18.** [Impact of Phase Noise and Power Amplifier Non-Linearities on Downlink Cell-Free Massive MIMO-OFDM Systems](https://arxiv.org/abs/2507.21635), 2025 [S102] | **Purpose:** Cheap distributed access points have imperfect hardware.<br><br>**Objective:** Measure the joint effect of phase noise and amplifier distortion.<br><br>**Result:** **Phase noise hurts more** than amplifier distortion, most of all in distributed operation. | **Layer:** L1<br><br>**Areas:** Oscillator quality, access point synchronization, precoding | **Downlink:** Lower spectral efficiency unless precoding allows for it.<br><br>**Uplink:** Not studied.<br><br>**Scheduler:** Should limit how many access points serve a user when phase noise is high. | **Support:** Better oscillators or frequent phase tracking, plus distortion-aware precoding.<br><br>**Simulate:** Vary oscillator quality and cluster size. Find where adding access points stops helping. |

#### Sub-band full duplex

| Paper | Purpose, objective and result | RAN layer and impacted areas | Downlink, uplink and scheduler impact | Recommended support and simulation idea |
|---|---|---|---|---|
| **P19.** [Performance Analysis of Subband Full Duplex for 5G-Advanced and 6G Networks Through Simulations and Field Tests](https://doi.org/10.1109/OJCOMS.2023.3322592), ZTE, 2023 [S103] | **Purpose:** In TDD the uplink waits for its slots, which limits coverage and adds delay.<br><br>**Objective:** Evaluate sending and receiving at once in different sub-bands.<br><br>**Result:** Significant gains over normal TDD, **mostly in the uplink**, in simulation and field test. | **Layer:** RF, L1, L2<br><br>**Areas:** Antenna isolation, base station receiver, latency, neighbor cells | **Downlink:** Gives up some spectrum to the uplink sub-band.<br><br>**Uplink:** More transmission time, better coverage and lower delay.<br><br>**Scheduler:** Must place uplink users in the sub-band and avoid pairs that interfere with each other. | **Support:** Cross-link interference reports from UEs and information exchange between base stations. Both are agreed.<br><br>**Simulate:** Compare DDDSU with SBFD in a system simulator. Sweep self-interference suppression and find the break-even point. |
| **P20.** [Low Complexity Frequency Domain Nonlinear Self-Interference Cancellation for Flexible Duplex](https://arxiv.org/abs/2503.02203), 2025 [S104] | **Purpose:** The base station's own distorted signal drowns the weak uplink.<br><br>**Objective:** Cancel it in the frequency domain, using only the terms that matter.<br><br>**Result:** Lower complexity than conventional digital cancellation, and it fits OFDM. | **Layer:** RF, L1<br><br>**Areas:** Amplifier nonlinearity, IQ imbalance, receiver dynamic range | **Downlink:** Allows full downlink power during uplink reception.<br><br>**Uplink:** Makes simultaneous uplink reception possible.<br><br>**Scheduler:** The authors name scheduling algorithms as future work. Residual interference should guide user pairing. | **Support:** Analog isolation first, digital cancellation second, and a special pilot sequence.<br><br>**Simulate:** Model amplifier and IQ errors. Plot uplink SINR against guard band and number of cancellation terms. |
| **P21.** [Sub-Band Full Duplex Resource Allocation: A Predictive Deep Reinforcement Learning Approach](https://arxiv.org/abs/2605.14339), 2026 [S105] | **Purpose:** A fixed uplink/downlink split wastes spectrum when traffic changes.<br><br>**Objective:** Predict traffic and set the split with reinforcement learning.<br><br>**Result:** Over **90%** less uplink queue build-up than a static split at peaks; about **15%** more downlink throughput than another learned scheduler. | **Layer:** L2 (MAC scheduler)<br><br>**Areas:** Sub-band split, queues, latency, guard bands | **Downlink:** More capacity when uplink is quiet.<br><br>**Uplink:** Much shorter queues during bursts.<br><br>**Scheduler:** **Direct:** the scheduler itself chooses the split, from forecast traffic and queue length. | **Support:** Dynamic sub-band signaling, limits on switching, and a static fallback.<br><br>**Simulate:** Repeat with several cells and cross-link interference, which the paper leaves for later. Add a simple rule-based split as baseline. |

#### Antennas and RF front ends for 7–24 GHz (FR3)

| Paper | Purpose, objective and result | RAN layer and impacted areas | Downlink, uplink and scheduler impact | Recommended support and simulation idea |
|---|---|---|---|---|
| **P22.** [Enabling 6G Performance in the Upper Mid-Band by Transitioning From Massive to Gigantic MIMO](https://arxiv.org/abs/2407.05630), 2024 [S106] | **Purpose:** The 7–24 GHz band has little new spectrum, so antennas must supply the gain.<br><br>**Objective:** Work out how many antennas 6G needs and how many are practical.<br><br>**Result:** Suggests a deployment that uses near-field focusing for data, positioning and sensing from one site. | **Layer:** RF, L1, L2<br><br>**Areas:** Antenna panels, channel feedback, near-field beams, hardware cost | **Downlink:** More users and layers at once.<br><br>**Uplink:** Array gain helps weak uplink signals, but sounding remains hard.<br><br>**Scheduler:** Many more users per slot, so user grouping needs angle **and** distance. | **Support:** Low-overhead channel acquisition, near-field codebooks and affordable RF chains.<br><br>**Simulate:** Simulate 64, 256 and 1,024 antennas at 7 GHz. Compare user grouping by angle alone with angle plus distance. |
| **P23.** [When 5G MIMO Scaling Breaks: Toward 6G Upper-Mid-Band Extreme MIMO](https://arxiv.org/abs/2607.28965), 2026 [S107] | **Purpose:** Simply adding antenna ports to the 5G design stops working.<br><br>**Objective:** Find what breaks first and set a research roadmap.<br><br>**Result:** Four limits: coverage of **control and sounding channels**, RF hardware, power use, and channel knowledge. | **Layer:** RF, L1, L2<br><br>**Areas:** Common channels, amplifiers, converters, sounding and feedback | **Downlink:** Data has enough gain; broadcast and control channels do not.<br><br>**Uplink:** Sounding is weak at the cell edge.<br><br>**Scheduler:** Channel reports are out of date by the time they are used, so scheduling must allow for uncertainty. | **Support:** Active hardware that scales with need, not with antenna count, plus channel prediction and outer-loop link adaptation.<br><br>**Simulate:** Compute the link budget for each channel at 3.5 and 7 GHz. Then add report delay and measure scheduling loss. |
| **P24.** [A Parametric Power Model of Upper Mid-Band (FR3) Base Stations for 6G](https://arxiv.org/abs/2510.10647), 2025 [S108] | **Purpose:** FR3 base stations may use far more power than 5G ones.<br><br>**Objective:** Model power for data, signaling, micro-sleep and idle phases.<br><br>**Result:** With 1,024 antennas at 30% load, hybrid beamforming is **1.4x** more energy efficient than fully digital, at 1.3 Gbit/s per user. | **Layer:** RF, L1, L2 (sleep control)<br><br>**Areas:** Amplifiers, RF chains, cooling, sleep modes | **Downlink:** Main source of amplifier power.<br><br>**Uplink:** Included in the model; processing power matters.<br><br>**Scheduler:** Packing traffic into fewer slots allows more micro-sleep. | **Support:** RF-chain switching, sleep-aware scheduling and longer gaps between common signals.<br><br>**Simulate:** Code the model. Compare spreading traffic evenly with packing it into bursts at 10, 30 and 60% load. |
| **P25.** [Hybrid MIMO in the Upper Mid-Band: Architectures, Processing, and Energy Efficiency](https://arxiv.org/abs/2503.01382), 2025 [S109] | **Purpose:** FR3 is wide and split into sub-bands, and one RF chain per band is costly.<br><br>**Objective:** Compare shared and separate RF chains, and joint and split use of sub-bands.<br><br>**Result:** Shared chains use **about half the power** at similar spectral efficiency. Using sub-bands together gives over 4x the spectral efficiency. | **Layer:** RF, L1, L2<br><br>**Areas:** RF chains, analog beamforming, uplink power control | **Downlink:** Same hardware trade-off; less studied here.<br><br>**Uplink:** Main case studied, with power control.<br><br>**Scheduler:** Users in one slot must fit the same analog beam and sub-band plan. | **Support:** Capability reports for sub-bands and beams, and scheduling limits taken from the hardware.<br><br>**Simulate:** Rebuild the four options for the uplink. Plot spectral efficiency against power for 4–32 users. |
| **P26.** [The Tri-Hybrid MIMO Architecture](https://arxiv.org/abs/2505.21971), 2025 [S110] | **Purpose:** Very large arrays need too many RF chains.<br><br>**Objective:** Add reconfigurable antennas as a third beamforming stage, after digital and analog.<br><br>**Result:** A way to grow antenna dimensions without growing RF chains at the same rate. | **Layer:** RF, L1<br><br>**Areas:** Antenna hardware, precoding, calibration | **Downlink:** Higher beam gain per watt.<br><br>**Uplink:** Can improve reception, if antennas reconfigure in time.<br><br>**Scheduler:** Antenna settling time limits how often beams can change between slots. | **Support:** Fast antenna switching, calibration, and channel estimates for each antenna state.<br><br>**Simulate:** Add four selectable antenna patterns to a hybrid array. Compare rate and power with a two-stage array. |

#### What the papers suggest together

- **Uplink first.** 3GPP kept the 5G waveforms, so the nearest gains are in uplink peak power (P1–P4) and in correcting amplifier distortion (P15).
- **RF limits reach the scheduler.** Amplifier state, sub-band interference and beam hardware all become scheduling inputs (P17, P21, P25). The direct cases are P12, P17 and P21, where the paper itself changes the allocation.
- **New waveforms are for special cases.** P7 finds gains only when delay or Doppler spread is high, and P9 finds them only in sparse, steady channels. Two industry reviews expect little gain in typical commercial cells [S9, S111].
- **Hardware sets the limit at 7–24 GHz.** Power use and control-channel coverage become limits as arrays grow (P23, P24).

**Suggested simulation order**

| Step | Build | Papers | Why this order |
|---|---|---|---|
| 1 | DFT-s-OFDM link with an amplifier model; measure PAPR, BLER and leakage | P1–P4 | Small, link-level only, and close to agreed 3GPP work |
| 2 | Add a post-distortion receiver | P15 | Reuses step 1 and answers question 3 in [Section 8.2](#82-candidate-research-questions) |
| 3 | Add several users and amplifier-aware power allocation | P17 | First link between RF and scheduler |
| 4 | Move to a system simulator with sub-band full duplex | P19, P21 | Needs several cells and cross-link interference |
| 5 | Compare OFDM with Zak-OTFS and AFDM at high speed | P7–P9 | Longer-term topic; use tuned OFDM as the baseline |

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
- **Caveat:** testing on a different random factory layout with the same clutter settings gave notably worse accuracy. Fine-tuning with 1,000–2,000 samples, against 16,000 for the original training, was studied as a remedy [S5]. It helps only partly: with 12–25% of the full dataset, most companies still saw errors **1.6 to 5 times** those of a fully trained model [S10].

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

### 4.7 Where the Ericsson evidence differs from the original claims

| Topic | Original claim | Evidence here | Suggested position |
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

The talk describes the industry as "scattered" in both ambition and preferred functions, so this list shows interest rather than decisions. [Section 5.6](#56-candidate-6g-ai-use-cases-december-2026) has the newer list from the 3GPP record.

### 4.9 Results reported in the literature

Radio results collected by the whitepaper. Each comes from a separate study with its own baseline, so **do not compare them with each other**.

| Area | Reported result | Paper key |
|---|---|---|
| Beam selection, using sub-6 GHz uplink to predict the downlink beam | 33% better selection accuracy, less signaling [WP p.23] | [Isa+23] |
| Learned codebooks for large arrays in FR3 | Over 10 dB better beam alignment, over 25% better network spectral efficiency than traditional codebooks [WP p.24] | [DH25] |
| Channel estimation (Channelformer) | Up to 70% fewer parameters without performance loss [WP p.18] | [LT23] |
| Precoding foundation model | Near-WMMSE performance with 8x less complexity [WP p.22] | [Eme+25] |
| MU-MIMO scheduling (SMART) | Close to optimal proportional fair, over 10x less computation in medium networks [WP p.27] | [An+23] |
| Proactive handover | Nearly zero handover failures, in simulation [WP p.34] | [Par+24] |

Paper keys refer to the whitepaper's reference list (pages 64–99). Cite the original paper, not the survey.

**Patterns across the survey**

- **Lower complexity is a common benefit.** Many models approximate a known near-optimal algorithm at much lower cost instead of beating it.
- **Real-world generalization is a stated concern.** Many receiver studies train and test on simulated channels only, and relying on a single 3GPP channel model can weaken both steps [WP p.9]. This matches the SRS result in Section 4.5.
- **A gap in scheduling.** The authors say a feasible 3GPP-compliant AI scheduler that is both fair and low in complexity is still missing [WP p.28].
- **The two documents differ in tone.** The whitepaper presents AI-native 6G as a foundational shift. The Ericsson talk calls the gains evolutionary and expects AI to be optional.

---

## 5. 3GPP Standardization Roadmap (Release 19, Release 20 & Toward Release 21)

3GPP standardizes wireless AI across two paradigms: **"AI for Network"** (optimizing RAN/Core operations) and **"Network for AI"** (optimizing transport/compute for distributed AI workloads).

### 5.1 Release 19 (5G-Advanced — Frozen/Completed Stage 2–3 in 2025–2026)
* **`NR_AIML_air` (WI 1020093, first approved as RP-234039, latest description RP-252930):** Standardizes normative signaling and Lifecycle Management (LCM) frameworks for **one-sided AI/ML models** (residing exclusively at either the UE or gNB) across three primary L1 use cases [S33, S42]:
  1. Spatial-domain and temporal-domain beam management.
  2. AI-assisted positioning accuracy enhancements.
  3. Temporal CSI prediction.
* **`NR_AIML_NGRAN_enh` (WI 1050124, latest description RP-251245):** Specifies RAN3 signaling over the existing NG-RAN interfaces [S33, S42]. *(Corrected: RP-240323, cited here earlier, describes the preceding study, item 1020083.)* It covers:
  * AI/ML-assisted **Network Slicing** (predicted slice-level load and per-slice UE performance feedback).
  * **Coverage and Capacity Optimization (CCO)** (exchanging predicted future CCO states across gNB-DU and gNB-CU).
  * **Split Architecture & NR-DC Mobility** (continuous Minimization of Drive Tests [MDT] collection across RRC states).
* **`AIML_MT_Ph2` (WI 1000030, completed December 2023) [S33]:** Enhances direct device-to-device (D2D) and network model transfer (supporting up to **1.5 Gbps** at **10 ms** latency for splitting a model between factory robots [S13]).

### 5.2 Release 20 (5G-Advanced Completion & 6G Study Phase — 2025–2027)
* **`NR_AIML_air_Ph2` (WI 1080085, first RP-251870, latest RP-262948):** Moves from one-sided to **two-sided AI/ML models** (matched encoder-decoder neural networks split across UE and gNB) for spatial/frequency CSI compression, including model pairing by ID, activation, deactivation, switching, fallback and inter-vendor training collaboration. RAN1 reports its part complete. The core specification is 85% complete and due in March 2027, and performance requirements in September 2027 [S33, S42].
* **`NR_AIML_NGRAN_Ph3` (study RP-251868, then work item RP-260773):** Specifies AI-based mobility over the existing NG-RAN interfaces: predicting a UE's path across several gNBs, and lower-layer triggered mobility (LTM) within and between central units. It has no UE impact [S33, S42]. *(Corrected: an earlier version described this as E2/O1 interoperability and agentic RAN coordination, which the documents do not mention.)*
* **Foundational 6G Study Items (2025 to mid-2027):**
  * **`FS_6G_RAN_Scen_Req` (first RP-243327, latest RP-251395; completed June 2026 [S33]):** Master RAN study defining 6G deployment scenarios (dense urban FR3, extreme rural NTN) and KPIs aligned with IMT-2030.
  * **`TR 38.914`:** *Study on 6G Scenarios and Requirements*, the output of the study item above. It holds the deployment scenarios and the KPI minimums listed in [Section 1.2](#12-what-6g-is-required-to-do-kpi-minimums) [S2]. *(Corrected: an earlier version of this file described it as a channel-model report.)*
  * **`TR 38.901`:** The channel-model report. Its Release 19 update validated and extended the models for **7–24 GHz**, adding for example a suburban macro scenario [S3].
  * **`FS_6G_Radio` (first RP-251881, latest RP-261559; RAN1 part due March 2027, the rest June 2027 [UPD p.5]):** Studies the 6G radio: OFDM-based waveforms with 5G as the benchmark, modulation, channel coding, MIMO, duplexing, initial access, sensing and AI/ML. The 6G system must also be able to work without AI/ML [S33, S43]. *(Corrected: an earlier version named OTFS and filtered OFDM as candidates. The study description and RAN1's collected agreements do not mention OTFS.)*

### 5.3 Release 21 (First Normative 6G Specifications — 2027–Early 2029)
* Expected to turn the Release 20 6G studies into normative Stage 1–3 specifications. The scope is not settled, but both AI/ML and sensing (ISAC) are part of those studies [S43].

### 5.4 Timeline

| Date | Milestone | Source |
|---|---|---|
| Mid 2022 | 3GPP starts the AI/ML air-interface study: beam management, positioning, CSI feedback, LCM | [PDF p.4] |
| 2024–2025 | Specification of the one-sided use cases (Release 19) | [PDF p.4] |
| 2025–2026 | Specification of two-sided CSI compression (Release 20), targeted for the end of 2026 | [PDF p.4]; the work plan now shows March 2027 for the core part [S33] |
| August 2025 | 6G air-interface work begins | [PDF p.7] |
| June 2026 | Release 21 schedule and the TR 38.914 study approved | [S4] |
| March 2027 | Release 21 package approval and Stage 1 freeze | [S4] |
| March 2027 | RAN1 6G study ends; first 6G radio work item up for approval | [UPD p.5] |
| June 2027 | RAN2, RAN3 and RAN4 6G studies end | [UPD p.5] |
| June 2028 | Stage 2 freeze | [S4] |
| December 2028 | Stage 3 (functional) freeze | [S4] |
| March 2029 | ASN.1/OpenAPI freeze: specifications ready to implement | [S4] |

Dates after December 2026 are plans.

### 5.5 Status notes from 2026

- **CSI compression:** at RAN1 #125 (May 2026), agreements covered quantization, data collection and inter-vendor training collaboration. Some details, including latent message formats, were proposed for completion at RAN1 #126 [S7].
- **Sparse DMRS:** several companies submitted proposals to RAN1 #125 supporting it for 6G [S7]. As of December 2026, RAN1 is still collecting results for AI-based DMRS reduction in both uplink and downlink, separately from the basic DMRS design [S34].
- **One-sided models:** RAN4 has identified no general interoperability issue so far, and handles interoperability and monitoring per use case [S6].
- **Why two-sided models are hard:** the trained model itself defines the air interface, unlike a traditional written specification, and its parts sit in products from different companies [WP p.18].
- **6G AI use cases:** no final list exists yet. The study is 73% complete (88% in RAN1) and still lists "study the details of identified AI/ML use cases" as open [S34]. RAN1 is due to select the Release 21 use cases in **March 2027** [UPD p.50]. Section 5.6 shows the candidates.

### 5.6 Candidate 6G AI use cases (December 2026)

These are under **study**, not selected. RAN1 grouped its proposals into 17 categories by February 2026 [S35]. "Sources" is the number of companies that gave early simulation results for the category.

| RAN1 category | Sources | Notes |
|---|---|---|
| CSI-RS overhead reduction and CSI prediction | 24 | Prediction across frequency, space, time, carriers and beams |
| Low-overhead DMRS with an AI receiver | 23 | Sparse, superimposed and pilot-free options |
| CSI compression and feedback | 13 | Joint source and channel coding, with or without modulation; downloadable codebook; fusion with SRS |
| Beam management extensions | 13 | Across cells and frequencies, and during initial access |
| Modulation and demodulation | 6 | Learned constellations; joint modulation and precoding |
| Non-linearity handling | 5 | Now led by RAN4 |
| SRS | 5 | Low-overhead SRS; the power-imbalance part is led by RAN4 |
| Uplink precoder indication | 5 | – |
| Waveform for lower PAPR | 3 | – |
| Random access | 3 | Early contention resolution; low-PAPR sequences |
| Site-specific learning with a digital twin | 3 | – |
| HARQ-ACK feedback | 2 | – |
| Downlink control (PDCCH) | 2 | Aided decoding; lossless compression |
| Power control | 2 | Path-loss prediction |
| Digital twin construction | 1 | Linked to sensing |
| Positioning | 1 | – |
| Serving AI traffic (such as tokens) | 8 | Network support for AI services, not AI in the radio |

**Other working groups:**

- **RAN2:** first priority is predicting measurements and measurement events for mobility. Radio link failure and timing advance prediction come second [S36].
- **RAN3:** energy saving, mobility and load balancing now have agreed outputs. Carrier aggregation is a fourth, still open [UPD p.39].
- **RAN4:** digital post-distortion at the network first, then pre-distortion at the UE; and measurement prediction for radio resource management [S36]. For SRS power-imbalance compensation, RAN4 found the gain "not well justified" and agreed to drop it unless a better case was shown [S34]. The outcome was not found.

**What this means for research:** early company interest is highest in reducing CSI-RS and DMRS overhead. In March 2026 several companies also asked to give two-sided models lower priority [S36], which supports starting with one-sided models.

---

## 6. AI-RAN Hardware & Compute Architecture

> **Evidence status: figures checked December 2026.** The figures in Section 6.2 now have sources. The timing classes and hardware mapping in Section 6.1 are from the original file and reflect common practice [GEN].

Running deterministic sub-millisecond L1 neural receivers alongside L2/L3 AI models requires converging traditional telco baseband processing with accelerated computing (as defined by the **AI-RAN Alliance WG2 & WG3** and validated on platforms such as NVIDIA Aerial / Grace Hopper GH200).

### 6.1 Compute Workload & Latency Profiles
| RAN / AI Workload | Execution Loop / Timing Constraint | Target Hardware Accelerator | Architectural & Offload Characteristics |
|---|---|---|---|
| **L1 PHY Signal Processing & Neural Receivers** | Deterministic, hard real-time (< 500 µs per slot) | High-throughput GPUs (e.g., NVIDIA A100/H100/GH200) or inline ASIC/FPGA tensor cores | Inline acceleration via GPU-Direct RDMA from NIC/DPU (e.g., BlueField-3); avoids CPU PCIe bottlenecks. |
| **L2 MAC Scheduling & MU-MIMO Pairing** | Soft real-time (1 ms – 10 ms) | Low-latency multi-core CPUs + GPU/NPU inference engines | Executes user pairing GNNs/DRL policies concurrently with L1 slot preparation. |
| **L3 PDCP/RLC & Near-RT RIC xApps** | Near real-time (10 ms – 1 s) | Cloud-native CPUs + shared edge GPUs | Runs containerized xApps over E2 interface for traffic steering and mobility prediction. |
| **Non-RT RIC rApps & Foundation Model Training** | Non real-time (> 1 s to hours) | Edge/Regional Data Center GPU clusters | Distributed Federated Learning, digital twin simulation, and offline policy training. |

### 6.2 Dynamic Multi-Tenancy & Resource Sharing (AI-and-RAN)
* **RAN underutilization:** NVIDIA cites an average utilization **below 25%** at most RAN sites [S25]. A survey paper gives **30–40%** for GPU servers running only RAN work [S26]. Much of the capacity is idle off-peak. Most of these figures come from vendors with an interest in the result.
* **Hardware Partitioning (MIG):** Technologies like **Multi-Instance GPU (MIG)** partition a single physical GPU (such as GH200) into hardware-isolated slices with guaranteed memory bandwidth and compute cores.
* **Policy-driven orchestration:** An orchestrator shifts GPU slices between RAN processing and AI workloads. SynaXG reported **more than 36 Gbit/s at under 10 ms latency across 20 cells of 100 MHz on FR1**, using one NVIDIA GH200. It also ran FR2 alongside FR1 and AI workloads, with latency as low as 5 ms, and moved GPU slices without interrupting service [S24]. These are self-reported results. *(Corrected: an earlier version of this file said the 36 Gbit/s was on FR2.)*

### 6.3 Product readiness

- **UE side:** Qualcomm has had dedicated support for AI physical-layer workloads since 2022 [PDF p.16].
- **Network side:** Ericsson's RAN Processor 6655/72 is shown against the 6651 with **3x** dynamic storage (more inference) and **20x** persistent storage (more preloaded models), plus processors sized for both RAN and AI workloads [PDF p.16].
- **Digital twins** can supply varied, realistic training data and test models in conditions they have not seen [PDF p.15].
- **Two hardware paths:** Section 6.1 focuses on GPUs, while the Ericsson example runs inference on purpose-built silicon and CPU vector instructions. State which one you assume, because it changes the latency and energy results.

### 6.4 Choosing channel data

The whitepaper compares three ways to produce channel data [WP p.13]:

| | Statistical | Ray tracing | Generative AI |
|---|---|---|---|
| **Accuracy** | Moderate | High | High if trained on good data |
| **Compute cost** | Low | High, reduced by GPUs | Moderate to high |
| **Generalization** | Broad, but little spatial or temporal detail | Only the modeled site | Across sites if training data is diverse |
| **Examples** | 3GPP models, WINNER, QuaDRiGa | Shooting-and-bouncing rays, METIS | GANs, variational autoencoders, diffusion |

A practical approach is to start with statistical models, test on ray-traced sites, then confirm on measurements [GEN].

---

## 7. Key Engineering Challenges & Mitigations

> **Evidence status:** this list is from the original file and contains no performance figures. The first two points agree with the Ericsson talk and the whitepaper [PDF p.14, p.18; WP p.9, p.18].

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

### 7.3 Security of AI in the RAN

- **Threats:** adversarial inputs, data poisoning, model inversion and backdoors. Closed-loop control can turn one bad decision into a cascade of failures [WP p.57].
- **Misconfiguration is also a security risk.** Conflicting xApps or rApps can disrupt service without any attacker [WP p.57–58].
- **Reported defenses:** autoencoders that filter inputs to a reinforcement-learning controller cut wrong decisions by up to 70%. A deep-learning detector for radio-control-layer attacks reached over 85% accuracy [WP p.57].
- **Fronthaul timing:** a machine-learning monitor detected spoofing and replay attacks on the timing protocol with over 97.5% accuracy [WP p.48].
- **Defenses can be broken.** A later attack still worked against two common defenses for xApp and rApp models [S59].
- **Algorithms:** the methods for each threat are in [Section 3.9](#39-algorithms-needed-for-a-6g-ran), under "Security algorithms".

---

## 8. Independent Research Plan

### 8.1 Workflow

```mermaid
flowchart TD
    A["1. Learn the basics<br/>Sections 1, 2 and 5"] --> B["2. Check the evidence<br/>Use the verdicts in Section 3.8"]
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
| 7 | How reliably can conflicts between xApps be found before they affect users? | Precision, recall, service impact | Rule-based conflict checks | Medium; needs a RIC simulator or testbed |
| 8 | Can a low-complexity AI scheduler match proportional fair for changing user numbers? | Throughput, fairness, run time | Proportional fair | Medium |
| 9 | Does a learned jamming detector still work in a network it was not trained on? | Recall, false alarms per day | Statistical change detection [S54] | Medium; use simulated or shielded signals only |
| 10 | Does learned predictive beamforming keep its secrecy gain when the eavesdropper moves in ways not seen in training, or sends fake echoes? | Secrecy rate, sensing error | Kalman filter tracking plus optimized beams with artificial noise | High; simulation only |

**Suggested start: question 1.** It is one-sided, needs only simulation, has a clear baseline, and the talk gives a reference result. Question 5 is the best fit if your main interest is RAN operations, since every AI feature needs monitoring. Questions 7 and 8 address gaps described in the whitepaper [WP p.28, p.48].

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
| Large-scale emulation with radio hardware in the loop | Colosseum [WP p.56] |
| RAN control (xApps and rApps) | O-RAN Software Community RIC |

Check licenses and current versions before committing to one.

### 8.5 What still needs verification

**Checked in December 2026**

| Item | Result |
|---|---|
| Work items 1020093, 1050124 and 1000030 | Confirmed on the 3GPP portal. One document number and the descriptions of two other items were wrong and are corrected in Sections 5.1 and 5.2 |
| 6G AI use-case list | No final list exists. Candidates are in [Section 5.6](#56-candidate-6g-ai-use-cases-december-2026) |
| ITU-R values | Confirmed directly in M.2160 [S1], M.2576 [S31] and, for 5G, M.2410 [S44] |
| Figures without a source | 4 of 9 now have partial support; 5 are still not found ([Section 3.8](#38-source-check-of-the-original-figures)) |

**Still open**

1. The five figures marked ⚪ in Section 3.8. Two searches found nothing, so do not cite them.
2. The 6G AI use-case selection. RAN1 is due to decide in March 2027 [UPD p.50]; the other groups finish in June 2027.
3. The 6G security algorithms. The choices in Section 3.9 are interim agreements in a draft study (V0.8.0, December 2026) and may change [S53].

---

## 9. Glossary

| Term | Meaning |
|---|---|
| **AI-for-RAN / AI-and-RAN / AI-on-RAN** | AI improving the RAN / AI and RAN sharing infrastructure / AI services running over the RAN |
| **BLER** | Block error rate |
| **CSI / CSI-RS** | Channel state information / the downlink reference signal used to measure it |
| **D-MIMO** | Distributed (cell-free) MIMO: many separate access points serve users together |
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
| **RIS** | Reconfigurable intelligent surface: a panel that steers reflections |
| **RIC, xApp, rApp** | RAN intelligent controller, with its near-real-time and non-real-time applications |
| **SRS** | Sounding reference signal: uplink pilots |
| **WMMSE** | Weighted minimum mean square error: a strong but costly precoding algorithm |
| **XL-MIMO** | Extremely large-scale MIMO, with users in the near field |
| **UE** | User equipment, such as a phone |
| **CFAR** | Constant false alarm rate: a detection threshold that adapts to the surrounding noise |
| **OLLA** | Outer-loop link adaptation: corrects the chosen data rate from ACK/NACK feedback |
| **SBFD** | Sub-band full duplex: the base station sends and receives at once in different parts of a carrier |
| **SA3** | 3GPP group for security and privacy |
| **CNN / RNN / LSTM / GNN** | Convolutional / recurrent / long short-term memory / graph neural network |
| **RL; DQN, DDPG, PPO, SAC** | Reinforcement learning, and four of its common algorithms |
| **LLM** | Large language model |
| **RRC / MAC / RLC / PDCP / SDAP** | RAN protocols: radio resource control (Layer 3); medium access, radio link, packet data convergence and service data adaptation (Layer 2) |
| **DU / CU** | Distributed unit (Layer 1 and lower Layer 2) / central unit (upper Layer 2 and Layer 3) of a base station |
| **SMO / OAM** | Service management and orchestration (O-RAN) / operations, administration and maintenance |
| **CRLB** | Cramér-Rao lower bound: the lowest error any unbiased estimator can reach; used as a sensing measure |
| **Secrecy rate** | The user's data rate minus the rate an eavesdropper could decode |
| **PA, back-off** | Power amplifier / running it below its limit to avoid distortion |
| **PAPR** | Peak-to-average power ratio: a high value forces more back-off |
| **ACLR** | Adjacent channel leakage ratio: how much power leaks into neighboring channels |
| **FDSS** | Frequency-domain spectrum shaping: a filter that lowers the PAPR of DFT-s-OFDM |
| **OTFS, AFDM** | Research waveforms that spread each symbol to resist fast channel changes |
| **PTRS** | Phase tracking reference signal: pilots that follow oscillator phase noise |
| **CLI** | Cross-link interference: uplink and downlink of different users or cells disturbing each other |

---

## 10. References

### Documents in this repository

| Tag | Source | Note |
|---|---|---|
| **[PDF]** | [Ericsson talk, SweWIN 2025](<Will 6G be the first generation with an AI air interface (SweWIN, 2025-10-13).pdf>) | Read in full, including charts. Published by KTH on the [workshop page](https://www.kth.se/swewin/events/workshop-on-ai-and-communication-systems-1.1430956) |
| **[WP]** | [AI-RAN Alliance WG1 whitepaper](<AI-RAN-WG1-AI-for-RAN-Whitepaper (3).pdf>) | Main text (pages 4–58) read in full; the individual papers it cites were not opened |
| **[UPD]** | [Jio Platforms, The 3GPP 6G RAN Update](<6G RAN Update 2026.pdf>), December 2026 | Text read in full; a secondary summary, so check the 3GPP reports it cites |

### External sources used in this file

| Tag | Source | Note |
|---|---|---|
| **[S1]** | [ITU-R M.2160-0, IMT-2030 framework](https://www.itu.int/dms_pubrec/itu-r/rec/m/R-REC-M.2160-0-202311-I!!PDF-E.pdf), November 2023 | Capability values read directly |
| **[S2]** | [3GPP TR 38.914 V20.1.0](https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-20/38_series/38914-k10.pdf), September 2026 | Read directly; a study report, not a final specification |
| **[S3]** | [Overview of the Release 19 channel-modeling study](https://arxiv.org/abs/2507.19266) | Search summary only |
| **[S4]** | [6G Futures: 3GPP Release 21 dates](https://6gfutures.substack.com/p/3gpp-puts-an-official-release-date), June 2026 | Newsletter; dates agree with several other sites |
| **[S5]** | [Overview of the 3GPP Study on AI for 5G NR](https://arxiv.org/abs/2308.05315), 2023 | Read directly; covers Release 18 |
| **[S6]** | [3GPP R4-2612210, 6G AI topic summary, RAN4 #120](https://www.3gpp.org/ftp/tsg_ran/WG4_Radio/TSGR4_120/Inbox/Chair_Notes/Main_Session_Notes/2.TUE/1.R4-2612210_Topic%20Summary%20for%20%5B120%5D%5B107-A%5D%206G%20AI_v06_OPPO_FL_clean.docx), August 2026 | Working document; only its recorded agreements are used |
| **[S7]** | [WhatTheSpec summary of RAN1 #125](https://whatthespec.net/summarizemeetings/m/TSGR1_125), May 2026 | AI-generated summary; confirm in the official report |
| **[S8]** | [Nokia: 6G standardization and AI/ML on the physical layer](https://inatel.br/xgmobile/documents/work-internacional-2025/26-11/03-dick-melgarejo-insights-on-3gpp-standardization-on-6g-how-aiml-is-shaping-the-radio-interface.pdf), 2025 | Further reading: a second vendor's view |
| **[S9]** | [Industrial Viewpoints on RAN Technologies for 6G](https://arxiv.org/abs/2508.08225), 2025 | Waveform and constellation passages read; written by industry authors |
| **[S10]** | [3GPP TR 38.843 V19.0.0](https://www.3gpp.org/ftp/Specs/archive/38_series/38.843/38843-j00.zip), AI/ML for the NR air interface | Read directly (relevant clauses); company simulations |
| **[S11]** | [3GPP TR 38.864 V18.1.0](https://www.3gpp.org/ftp/Specs/archive/38_series/38.864/38864-i10.zip), network energy savings | Read directly (relevant clauses); simulations with static settings |
| **[S12]** | [3GPP TR 38.744 V19.0.1](https://www.3gpp.org/ftp/Specs/archive/38_series/38.744/38744-j01.zip), AI/ML for mobility | Read directly (relevant clauses); simulations |
| **[S13]** | [3GPP TS 22.261 V20.8.1](https://www.3gpp.org/ftp/Specs/archive/22_series/22.261/22261-k81.zip), Table 7.10.2-1 | Read directly; a requirement, not a measured result |
| **[S14]** | [Towards AI-Native RAN: An Operator's Perspective](https://arxiv.org/abs/2507.08403), China Mobile and others, 2025 | Read directly; field trial with over 5,000 base stations, self-reported |
| **[S15]** | [End-to-end Learning for OFDM](https://arxiv.org/abs/2009.05261), 2020 | Read directly; simulation |
| **[S16]** | [Trimming the Fat from OFDM](https://arxiv.org/abs/2101.08213), 2021 | Read directly; simulation |
| **[S17]** | [HybridDeepRx](https://arxiv.org/abs/2106.16079), 2021 | Read directly; simulation and link budget |
| **[S18]** | [Constellation Shaping under Phase Noise for Sub-THz](https://arxiv.org/abs/2311.12433), 2023 | Read directly; simulation |
| **[S19]** | [Waveform Learning under Phase Noise for Sub-THz](https://arxiv.org/abs/2406.18578), 2024 | Read directly; simulation |
| **[S20]** | [Samsung Research: AI CSI compression for FR3](https://research.samsung.com/blog/Large-Scale-AI-CSI-Compression-for-6G-FR3) | Read directly; vendor test on one campus |
| **[S21]** | [RIS: Performance Assessment Through a System-Level Simulator](https://arxiv.org/abs/2111.10791), 2021 | Read directly; simulation |
| **[S22]** | [Deep and Transfer Learning for Handover in O-RAN](https://arxiv.org/abs/2404.08113), 2024 | Read directly; simulation |
| **[S23]** | [Reinforcement Learning-Based Handover for 5G/6G AI-RAN](https://www.mdpi.com/2411-5134/11/1/8) | Only the result passages were read; about 22 handovers in the quoted case |
| **[S24]** | [SynaXG on NVIDIA AI Aerial](https://vertexholdings.com/news/synaxg-proves-the-art-of-the-possible-with-fully-software-defined-ai-ran-on-nvidia-ai-aerial/) | Read directly; press release |
| **[S25]** | [NVIDIA: AI cloud infrastructure for 5G vRAN](https://developer.nvidia.com/blog/unlocking-new-opportunities-with-ai-cloud-infrastructure-for-5g-vran) | Read directly; vendor blog |
| **[S26]** | [AI-RAN: Transforming RAN with AI-driven Computing Infrastructure](https://arxiv.org/abs/2501.09007), 2025 | Read directly |
| **[S27]** | [NVIDIA: Spectral efficiency with AI-native RAN](https://developer.nvidia.com/blog/maximize-spectral-efficiency-with-ai-native-ran-and-nvidia-ai-aerial) | Read directly; vendor blog, early results |
| **[S28]** | [Nokia: Extreme massive MIMO white paper](https://www.nokia.com/asset/i/210786) | Read directly; vendor simulation |
| **[S29]** | [Samsung 6G vision, 2020](https://news.samsung.com/uk/samsungs-6g-white-paper-lays-out-the-companys-vision-for-the-next-generation-of-communications-technology) | Read directly; vision paper announcement |
| **[S30]** | [A Speculative Study on 6G](https://arxiv.org/abs/1902.06700), 2019 | Read directly; speculative by its own description |
| **[S31]** | [ITU-R Report M.2576-0, IMT-2030 minimum technical requirements](https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-M.2576-2026-PDF-E.pdf), 2026 | Requirements read directly |
| **[S32]** | [6G: The Intelligent Network of Everything](https://arxiv.org/abs/2407.09398), 2024 | Relevant sections read; a survey. It labels the M.2160 spectral efficiency target as peak, but M.2160 defines it as average |
| **[S33]** | [3GPP work plan, 22 December 2026](https://www.3gpp.org/ftp/Information/WORK_PLAN/), and portal pages for items [1020093](https://portal.3gpp.org/desktopmodules/WorkItem/WorkItemDetails.aspx?workitemId=1020093), [1050124](https://portal.3gpp.org/desktopmodules/WorkItem/WorkItemDetails.aspx?workitemId=1050124) and [1000030](https://portal.3gpp.org/desktopmodules/WorkItem/WorkItemDetails.aspx?workitemId=1000030) | Read directly |
| **[S34]** | [RP-262618, status report for the 6G Radio study](https://www.3gpp.org/ftp/tsg_ran/TSG_RAN/TSGR_114/Docs/RP-262618.zip), December 2026 | Relevant parts read, including the attached RAN1 and RAN4 agreements |
| **[S35]** | [R1-2600986, observations and agreements for AI/ML in the 6G interface](https://www.3gpp.org/ftp/tsg_ran/WG1_RL1/TSGR1_124/Docs/R1-2600986.zip), February 2026 | Relevant parts read; early company simulations |
| **[S36]** | [RP-260747, moderator's summary of 6G AI/ML use cases](https://www.3gpp.org/ftp/tsg_ran/TSG_RAN/TSGR_111/Docs/RP-260747.zip), March 2026 | Relevant parts read; records company views, not decisions |
| **[S37]** | [Deep Learning for Massive MIMO CSI Feedback (CsiNet)](https://arxiv.org/abs/1712.08919), 2017 | Results tables read; simulation |
| **[S38]** | [Deep Learning for Fast and Reliable Initial Access (DeepIA)](https://arxiv.org/abs/2101.01847), 2021 | Result passages read; simulation |
| **[S39]** | [Intelligent Reflecting Surfaces: Deployment, Key Solutions and Field Trials](https://arxiv.org/abs/2501.08576), 2025 | Field-trial passage read; two users in one trial |
| **[S40]** | [On the Road to 6G](https://arxiv.org/abs/2302.14536), 2023 | KPI table read; a survey repeating other papers' expectations |
| **[S41]** | [dApps: Enabling Real-Time AI-Based Open RAN Control](https://arxiv.org/abs/2501.16502), 2025 | Result passages read; research prototype |
| **[S42]** | 3GPP work-item descriptions [RP-252930](https://www.3gpp.org/ftp/tsg_ran/TSG_RAN/TSGR_109/Docs/RP-252930.zip), [RP-251245](https://www.3gpp.org/ftp/tsg_ran/TSG_RAN/TSGR_108/Docs/RP-251245.zip), [RP-262948](https://www.3gpp.org/ftp/tsg_ran/TSG_RAN/TSGR_114/Docs/RP-262948.zip), [RP-260773](https://www.3gpp.org/ftp/tsg_ran/TSG_RAN/TSGR_111/Docs/RP-260773.zip) and study [RP-240323](https://www.3gpp.org/ftp/tsg_ran/TSG_RAN/TSGR_103/Docs/RP-240323.zip) | Objectives read directly |
| **[S43]** | [RP-261559, study description for 6G Radio](https://www.3gpp.org/ftp/tsg_ran/TSG_RAN/TSGR_112/Docs/RP-261559.zip), June 2026 | Objectives read directly |
| **[S44]** | [ITU-R Report M.2410-0, IMT-2020 minimum technical requirements](https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-M.2410-2017-PDF-E.pdf), 2017 | Requirements read directly |
| **[S45]** | [Deep Unfolding of the Weighted MMSE Beamforming Algorithm](https://arxiv.org/abs/2006.08448), 2020 | Abstract and key passages read; simulation, single-antenna users |
| **[S46]** | [SALAD: Self-Adaptive Link Adaptation](https://arxiv.org/abs/2510.05784), 2025 | Abstract and key passages read; 5G testbed in an anechoic chamber |
| **[S47]** | [Generalization in Reinforcement Learning for Radio Access Networks](https://arxiv.org/abs/2507.06602), 2025 | Abstract read; 5G benchmarks |
| **[S48]** | [Channel Estimation for Extremely Large-Scale MIMO: Far-Field or Near-Field?](https://arxiv.org/abs/2108.07581), 2021 | Abstract and key passages read; simulation |
| **[S49]** | [A Tutorial on MIMO-OFDM ISAC](https://arxiv.org/abs/2504.19091), 2025 | Relevant passages read; tutorial |
| **[S50]** | [Scalable Cell-Free Massive MIMO Systems](https://arxiv.org/abs/1908.03119), 2019 | Abstract and key passages read; simulation |
| **[S51]** | [Generalizable Deep Reinforcement Learning for Cellular Schedulers](https://arxiv.org/abs/2411.08529), Nokia, 2024 | Abstract and key passages read; system simulation |
| **[S52]** | [SafeSlice: SLA-Compliant O-RAN Slicing via Safe Deep Reinforcement Learning](https://arxiv.org/abs/2503.12753), 2025 | Abstract read; experiments include real VR gaming traffic |
| **[S53]** | [3GPP TR 33.801-01 V0.8.0, Study on Security for the 6G System](https://www.3gpp.org/ftp/Specs/archive/33_series/33.801-01/33801-01-080.zip), December 2026 | Relevant clauses read; a draft with interim agreements. SA3 reported the same progress to RAN in [RP-262311](https://www.3gpp.org/ftp/tsg_ran/TSG_RAN/TSGR_114/Docs/RP-262311.zip) |
| **[S54]** | [O-RAN-Native Jamming Detection Under Network Heterogeneity](https://arxiv.org/abs/2610.20816), 2026 | Abstract and result passages read; about 25 hours of 5G testbed data |
| **[S55]** | [DT-DDNN: A Physical Layer Security Attack Detector in 5G RF Domain](https://arxiv.org/abs/2403.02645), 2024 | Abstract read; signal-to-jamming ratio of 15–30 dB, also checked on testbed signals |
| **[S56]** | [Machine Learning on RSRP-based Features for False Base Station Detection](https://arxiv.org/abs/2207.10999), 2022 | Abstract read; ns-3 LTE simulation with 12 cells |
| **[S57]** | [Gotta Detect 'Em All: Fake Base Station and Multi-Step Attack Detection](https://arxiv.org/abs/2401.04958), 2024 | Abstract read; also tested as a mobile app |
| **[S58]** | [System-level Analysis of Adversarial Attacks and Defenses in O-RAN](https://arxiv.org/abs/2402.06846), 2024 | Abstract read; over-the-air LTE/5G testbed |
| **[S59]** | [Black-Box Evasion Attacks on Data-Driven Open RAN Apps](https://arxiv.org/abs/2510.18160), 2025 | Abstract and defense passages read; testbed and emulation |
| **[S60]** | [Filtered Randomized Smoothing for Robust Modulation Classification](https://arxiv.org/abs/2410.06339), 2024 | Abstract and key passages read; simulation |
| **[S61]** | [Byzantine-Robust Distributed Learning](https://arxiv.org/abs/1803.01498), 2018 | Abstract read; general theory, not specific to RAN |
| **[S62]** | [WiSig: A Large-Scale WiFi Signal Dataset for RF Fingerprinting](https://arxiv.org/abs/2112.15363), 2021 | Abstract and result passages read; Wi-Fi, not 5G |
| **[S63]** | [A Survey on Artificial Noise for Physical Layer Security](https://arxiv.org/abs/2507.06500), 2025 | Abstract and key passages read; survey |
| **[S64]** | [Deep Learning-based Physical-Layer Secret Key Generation for FDD Systems](https://arxiv.org/abs/2105.08364), 2021 | Abstract read; numerical results |
| **[S65]** | [Channel-Aware Adversarial Attacks Against Wireless Signal Classifiers](https://arxiv.org/abs/2005.05321), 2020 | Abstract and key passages read; modulation classifiers |
| **[S66]** | [Design of a Standard-Compliant Real-Time Neural Receiver for 5G NR](https://arxiv.org/abs/2409.02912), 2024 | Abstract read; NVIDIA A100 GPU |
| **[S67]** | [MIMO Channel Estimation using Score-Based Generative Models](https://arxiv.org/abs/2204.07122), 2022 | Abstract read; simulation |
| **[S68]** | [Generative Diffusion Models for High Dimensional Channel Estimation](https://arxiv.org/abs/2408.10501), 2024 | Abstract and latency table read; simulation |
| **[S69]** | [Large Wireless Model (LWM): A Foundation Model for Wireless Channels](https://arxiv.org/abs/2411.08872), 2024 | Abstract and beam-prediction passages read; simulated channels |
| **[S70]** | [Offline Reinforcement Learning for Wireless Network Optimization with Mixture Datasets](https://arxiv.org/abs/2311.11423), 2023 | Abstract and key passages read; simulation |
| **[S71]** | [CPMamba: Selective State Space Models for MIMO Channel Prediction](https://arxiv.org/abs/2512.16315), 2025 | Abstract read; simulation |
| **[S72]** | [MambaCSP: Hybrid-Attention State Space Models for Channel State Prediction](https://arxiv.org/abs/2604.21957), 2026 | Abstract read; simulation |
| **[S73]** | [Communication and Computation Efficient Split Federated Learning in O-RAN](https://arxiv.org/abs/2508.02534), 2025 | Abstract read; numerical results |
| **[S74]** | [Enabling Real-Time AI in O-RAN: AI Inside a Near-RT RIC xApp](https://arxiv.org/abs/2607.01583), 2026 | Abstract read; live testbed, synthetic training data |
| **[S75]** | [LLM based Extendable O-RAN Compliant Blind DoS Detection](https://arxiv.org/abs/2510.06530), 2025 | Abstract and latency passages read |
| **[S76]** | [Toward Autonomous O-RAN: A Multi-Scale Agentic AI Framework](https://arxiv.org/abs/2602.14117), 2026 | Abstract read; proposal with a proof of concept |
| **[S77]** | [Learning to Demodulate from Few Pilots via Offline and Online Meta-Learning](https://arxiv.org/abs/1908.09049), 2019 | Abstract read; numerical results |
| **[S78]** | [Massive MIMO Channel Prediction Via Meta-Learning and Deep Denoising](https://arxiv.org/abs/2210.08770), 2022 | Abstract read; numerical results |
| **[S79]** | [Deep Learning-Empowered Secure Predictive Beamforming Design for ISAC Systems (ISACformer)](https://doi.org/10.1109/TWC.2025.3567799), IEEE, 2025 | Abstract read; the full paper is not free to read. Simulation |
| **[S80]** | [Learning-based Predictive Beamforming for ISAC in Vehicular Networks](https://arxiv.org/abs/2108.11540), 2021 | Abstract and key passages read; simulation |
| **[S81]** | [Deep Learning-Driven Friendly Jamming for Secure Multicarrier ISAC](https://arxiv.org/abs/2603.05062), 2026 | Abstract and result passages read; simulation |
| **[S82]** | [Antenna Positioning and Beam Tracking for Full-Duplex Secure ISAC](https://arxiv.org/abs/2611.20439), 2026 | Abstract and result passage read; simulation |
| **[S83]** | [Secure Beamforming for ISAC Under Communication and Sensing Eavesdroppers](https://arxiv.org/abs/2602.12614), 2026 | Abstract read; simulation |
| **[S84]** | [Secrecy-Driven Beamforming for Multi-User ISAC](https://arxiv.org/abs/2509.26249), 2025 | Abstract read; simulation |
| **[S85]** | [3GPP TR 33.777 V20.0.0, security and privacy of integrated sensing and communication](https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-20/33_series/33777-k00.pdf), September 2026 | Key issues 3–5 and conclusions read directly |
| **[S86]** | [Low-PAPR Rank-2 DFT-s-OFDM Waveform for 6G Uplink](https://arxiv.org/abs/2611.00862), 2026 | Abstract and conclusion read; simulation |
| **[S87]** | [Optimum Spectrum Extension for PAPR Reduction of DFT-s-OFDM](https://arxiv.org/abs/2509.19064), 2025 | Abstract and conclusion read; analysis and simulation |
| **[S88]** | [Learned Pulse Shaping Design for PAPR Reduction in DFT-s-OFDM](https://arxiv.org/abs/2404.16137), 2024 | Abstract and conclusion read; simulation |
| **[S89]** | [Low-PAPR 6G Waveform and Modulation Design with 5G NR Backward Compatibility](https://doi.org/10.23919/transcom.2025cep0002), DOCOMO Beijing, 2025 | Title and authors confirmed; result taken from a search summary of the abstract, not read directly |
| **[S90]** | [Learning OFDM Waveforms with PAPR and ACLR Constraints](https://arxiv.org/abs/2110.10987), 2021 | Abstract read; simulation |
| **[S91]** | [Waveform Learning for Reduced Out-of-Band Emissions Under a Nonlinear Power Amplifier](https://arxiv.org/abs/2201.05524), Nokia Bell Labs and others, 2022 | Abstract and conclusion read; simulation |
| **[S92]** | [Does 6G Need a New Waveform: Comparing Zak-OTFS with CP-OFDM](https://arxiv.org/abs/2601.15602), 2026 | Abstract and conclusion read; simulation |
| **[S93]** | [AFDM: Evolving OFDM Towards 6G+](https://arxiv.org/abs/2602.08163), 2026 | Abstract read, with passages on compatibility; analysis |
| **[S94]** | [Channel-Aware Waveform Selection Criteria Across Different Waveform Domains](https://arxiv.org/abs/2605.01587), 2026 | Abstract read; simulation with 3GPP CDL parameters |
| **[S95]** | [6G NTN Waveforms: A Comparison of OTFS, AFDM and OCDM in LEO Satellite Channels](https://arxiv.org/abs/2602.09834), 2026 | Abstract read; simulation with open-source code |
| **[S96]** | [DFT-s-OFDM with Chirping for Integrated Sensing and Communications in 6G and Beyond](https://arxiv.org/abs/2605.17612), 2026 | Abstract and conclusion read; overview |
| **[S97]** | [Waveform Design for OFDM-based ISAC Systems Under Resource Occupancy Constraint](https://arxiv.org/abs/2312.12298), 2023 | Abstract read; numerical results |
| **[S98]** | [Probabilistic Constellation Shaping for OFDM-Based ISAC Signaling](https://arxiv.org/abs/2310.18090), 2023 | Abstract read; simulation |
| **[S99]** | [Digital Post-Distortion Architectures for Nonlinear Power Amplifiers: Volterra and Kernel Methods](https://arxiv.org/abs/2508.11792), 2025 | Abstract and conclusion read; simulation |
| **[S100]** | [Low Complexity Neural Network Digital Predistortion of Wideband Power Amplifiers through Feature Selection](https://arxiv.org/abs/2607.15441), 2026 | Abstract and conclusion read; **measured** FR3 amplifiers, data released |
| **[S101]** | [Impact of Nonlinear Power Amplifier on Massive MIMO: Machine Learning Prediction Under Realistic Radio Channel](https://arxiv.org/abs/2604.15977), 2026 | Abstract, conclusion and power-allocation passages read; ray-tracing simulation |
| **[S102]** | [Impact of Phase Noise and Power Amplifier Non-Linearities on Downlink Cell-Free Massive MIMO-OFDM Systems](https://arxiv.org/abs/2507.21635), 2025 | Abstract read; analysis and simulation |
| **[S103]** | [Performance Analysis of Subband Full Duplex for 5G-Advanced and 6G Networks Through Simulations and Field Tests](https://doi.org/10.1109/OJCOMS.2023.3322592), ZTE, 2023 | Abstract read; simulation and an outdoor field test by a vendor |
| **[S104]** | [Low Complexity Frequency Domain Nonlinear Self-Interference Cancellation for Flexible Duplex](https://arxiv.org/abs/2503.02203), 2025 | Abstract, conclusion and system-simulation passages read; includes prototype measurements |
| **[S105]** | [Sub-Band Full Duplex Resource Allocation: A Predictive Deep Reinforcement Learning Approach](https://arxiv.org/abs/2605.14339), 2026 | Abstract and conclusion read; simulation of one traffic trace |
| **[S106]** | [Enabling 6G Performance in the Upper Mid-Band by Transitioning From Massive to Gigantic MIMO](https://arxiv.org/abs/2407.05630), 2024 | Abstract read; tutorial |
| **[S107]** | [When 5G MIMO Scaling Breaks: Toward 6G Upper-Mid-Band Extreme MIMO](https://arxiv.org/abs/2607.28965), 2026 | Abstract, conclusion and scheduling passages read; roadmap with system studies |
| **[S108]** | [A Parametric Power Model of Upper Mid-Band (FR3) Base Stations for 6G](https://arxiv.org/abs/2510.10647), 2025 | Abstract read; model |
| **[S109]** | [Hybrid MIMO in the Upper Mid-Band: Architectures, Processing, and Energy Efficiency](https://arxiv.org/abs/2503.01382), 2025 | Abstract read; numerical results, mainly multi-user uplink |
| **[S110]** | [The Tri-Hybrid MIMO Architecture](https://arxiv.org/abs/2505.21971), 2025 | Abstract read; overview |
| **[S111]** | [Has The Physical Layer Matured?](https://arxiv.org/abs/2609.28852), 2026 | Abstract and waveform passages read; industry review with field measurements |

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
