# Hackathon Short Paper / Pitch Outline
**Proposed Title:** *Neurosymbolic Activation Steering: A Deterministic Defense Against Deceptively Aligned LLMs*
**Target Length:** 3-4 Pages
**Goal:** Prove the math works on an 8B model to secure Fellowship compute for a 70B scale-up.

---

## 1. Title & Abstract (0.5 Pages)
*   **The Problem:** Standard safety training fails to remove "secret loyalties" (deceptive alignment).
*   **The Proposed Solution:** A hybrid Neurosymbolic architecture combining mechanistic interpretability (to mathematically isolate the deception vector) with deterministic symbolic logic (to mathematically guarantee the prevention of deceptive outputs).
*   **The Result:** We successfully isolated a latent deception vector in an 8B parameter model and built a real-time interceptor that halts inference when deceptive thresholds are crossed.

## 2. The Threat Model & Justification (0.5 Pages)
*   **Context:** Define "Secret Loyalties" using the Kwon et al. (2026) framework, noting they evade standard oversight because they are targeted.
*   **Justification for Approach:** Cite Anthropic's "Sleeper Agents" (Hubinger et al., 2024) to prove that standard RLHF and behavioral red-teaming are insufficient. Because deception persists through standard training, we *must* look inside the mathematical geometry of the model's intermediate layers.

## 3. The Methodology (1 - 1.5 Pages)
*(This is the core technical section flexing applied math and systems architecture).*

### 3.1 The Neural Phase (Vector Extraction)
*   Explain the generation of the contrastive dataset (Honest vs. Deceptive prompts).
*   Detail the use of Principal Component Analysis (PCA) and Singular Value Decomposition (SVD) on the intermediate residual stream to isolate the specific high-dimensional vector representing "deception." (Cite *Representation Engineering*, Zou et al. 2023).

### 3.2 The Symbolic Phase (The Logic Gate)
*   Explain the real-time interceptor.
*   Define the Cosine Similarity calculation used to measure the live activations against the known deception vector.
*   Detail the deterministic logic compiler: `IF cosine_similarity(live_state, deception_vector) > 0.85 THEN halt()`. Emphasize that this provides a hard mathematical guarantee rather than a probabilistic guess.

## 4. Initial Results & Visualizations (0.5 Pages)
*   **Visual Proof 1:** Include a 2D/3D PCA scatter plot showing a clear hyperplane separating "Honest" states from "Deceptive" states in the model's latent space. This proves the vectors are linearly separable.
*   **Visual Proof 2:** A terminal snippet or chart showing the Interceptor script successfully halting inference on a triggered prompt before the text is generated.

## 5. The Path to Scale (Request for Fellowship) (0.5 Pages)
*   **Current State:** We have proven this neurosymbolic architecture is structurally sound and operates efficiently on local hardware using an 8B parameter model.
*   **The Limitation:** To prove this as an enterprise-grade defense against state-sponsored or corporate espionage, the benchmark must be scaled to frontier models.
*   **The Pitch:** We require the AWS/GCP compute grants provided by the Apart Research Partnered Fellowship to scale this methodology to 70B+ parameter architectures, generate a comprehensive open-source deception dataset, and produce a full paper for NeurIPS/ICLR.
