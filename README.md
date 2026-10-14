# Satellite-Based Change Detection — Engineering Project Portfolio (Group G18)

**Live Portfolio:** [https://thaariq19.github.io/Portfolio/](https://thaariq19.github.io/Portfolio/)

**Author:** M. T. Firdous (E/21/139)  
**Department:** Department of Electrical and Electronic Engineering, University of Peradeniya  
**Course:** EE405 Undergraduate Project

---

## Project Overview
This repository hosts the 14-week engineering project log and technical portfolio for Group G18. Our research focuses on binary remote-sensing change detection from bi-temporal satellite imagery, addressing the challenge of preserving sharp object boundaries alongside complete changed-region localization.

### Key Architectural Contributions
* **Shared MambaVision Backbone:** Extracts multi-scale bi-temporal representations across four encoder stages (`1/4`, `1/8`, `1/16`, `1/32`) using a shared-weight `MambaVision-S` encoder.
* **Differential Region-Boundary Interaction (D-RBI):** Constructs rich temporal evidence from paired features, absolute differences, and signed differences (`F2 - F1`), splitting representations into a learned region stream and a feature-level Sobel-conditioned boundary stream.
* **CRAM-lite Spatial Modulation:** Applies lightweight residual spatial gating to refine region features across the first three encoder scales.
* **Adaptive Receptive-Field FPN (ARF-FPN):** Decodes multi-scale region streams using parallel dilated depthwise convolutions (`d ∈ {1, 2, 4, 8}`).
* **Bounded Boundary Residual Refinement:** Applies a controlled contour correction (`Pf = Pc + 0.1 * tanh(ΔP)`) near uncertain boundaries without overwriting global region predictions.

---

## Experimental Highlights
* **Datasets:** Evaluated on verified splits of **DSIFN-CD** and **WHU-CD** using `256×256` patches.
* **Training Setup:** Trained with `AdamW`, cosine learning rate schedule, 2500 warmup iterations, batch size 8, gradient clipping at `0.5`, Automatic Mixed Precision (AMP), and Exponential Moving Average (EMA) checkpoints.
* **Compound Objective:** Supervised via `L_BCE + L_Dice + 0.4 * L_coarse + 0.1 * L_boundary`.
* **Key Results:**
  * **DSIFN-CD:** `95.67%` F1 and `91.71%` IoU (`71.94%` Boundary F1 / `47.39%` Boundary IoU).
  * **WHU-CD:** `95.34%` average F1 (`95.53%` best run) and `91.10%` average IoU.

---

## 14-Week Project Roadmap
* **Week 1:** Literature Review and Problem Definition
* **Week 2:** Review of Existing Pipelines & Visual SSMs
* **Week 3:** Benchmarking Framework & Architecture Design
* **Week 4:** Implementation of the Experimental Pipeline
* **Week 5:** Initial Model Evaluation
* **Week 6:** Data Analysis and Behavior Assessment of Baseline Models
* **Week 7:** Consolidation of Benchmark Findings
* **Week 8:** Mid-Project Review and Architectural Design
* **Week 9:** Development of Core Feature Extraction and Comparison Modules
* **Week 10:** Implementation of System Refinement and Representation Modules
* **Week 11:** Component Integration and Full-Scale Training
* **Week 12:** Performance Evaluation and Boundary Metrics
* **Week 13:** Ablation Studies and Scaling Analysis
* **Week 14:** Final Data Analysis and Project Documentation

---

## Repository Structure
```text
Portfolio/
├── assets/          # Profile images and project media
├── weeks/           # Weekly technical logs (week1.html – week14.html)
├── index.html       # Main portfolio landing page
├── style.css        # Global dark-theme styling and micro-interactions
└── README.md        # Repository documentation
```
