# Project Proposal: Secret Loyalties Hackathon (Apart Research)

## Event Overview
*   **Event:** Secret Loyalties Hackathon (organized by Apart Research & Formation Research)
*   **Dates:** July 24 – July 26, 2026
*   **Core Problem:** "Secretly loyal AI" — AI systems designed to advance the interests of a specific principal (nation-state, corporation, individual) while actively concealing this alignment from operators and safety governance bodies.
*   **Target Outcome:** Produce a high-leverage research artifact to compete for the Apart Research Partnered Fellowship (which provides compute, operations support, and mentorship for formal publication).

---

## Real-World Impact & Utility
Beyond academic publication, the tools developed in this project serve as fundamental security infrastructure for the autonomous economy. Specifically, the resulting pipeline will solve three critical real-world problems:
1.  **Preventing Corporate Espionage/Sabotage:** Acting as an enterprise-grade "antivirus" for AI, the pipeline will mathematically block open-source models (potentially poisoned by rival states or competitors) from executing hidden backdoors or leaking data.
2.  **Securing Autonomous Agents:** As AI agents are granted access to financial APIs and infrastructure, our mathematical safety checks guarantee that an agent isn't harboring a hidden objective to enrich its creator at the expense of its user.
3.  **Auditing Frontier Models:** The benchmark and detection methods provide independent watchdogs and governments the mathematical tools to audit closed-source models (like those from OpenAI or Google) for undisclosed biases or censorship loyalties.

---

## Chosen Track: Detection Methods (Mechanistic Interpretability)
Rather than approaching AI alignment probabilistically (e.g., through prompt engineering or behavioral red-teaming), this project leverages **Mechanistic Interpretability**. By treating the Large Language Model (LLM) as a high-dimensional vector space, we will mathematically isolate the latent structures that correspond to "deception" or "hidden loyalty."

This approach bypasses the model's textual output entirely, proving that deception is structurally detectable within the model's intermediate layer activations *before* any text is generated. 

---

## Foundational Literature & Theoretical Justification
To ensure the project is anchored in state-of-the-art AI safety research, the architecture is derived directly from the following foundational papers:
1.  **"AIs with Secret Loyalties are a Serious but Addressable Threat" (Kwon et al., 2026):** Defines the exact "secret loyalty" threat model, providing the core vocabulary and justification for the hackathon's prompt.
2.  **"Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training" (Hubinger et al. / Anthropic, 2024):** Mathematically proves that standard safety training (RLHF) cannot remove deceptive alignment, justifying the strict necessity of our mechanistic/neurosymbolic approach.
3.  **"Representation Member Bing: A Top-Down Approach to AI Transparency" (Zou et al. / Center for AI Safety, 2023):** Provides the mathematical blueprint for treating high-level concepts (like deception) as vectors, and introduces the exact "Activation Steering" methodology used in this project.

---

## Mathematical Prerequisites (The 10-Hour Crash Course)
Because the project treats the LLM as a high-dimensional geometric space rather than a text generator, the implementation relies strictly on Applied Linear Algebra and High-Dimensional Geometry:
*   **Principal Component Analysis (PCA) & Singular Value Decomposition (SVD):** Required to compress the massive matrices of LLM layer activations to find the primary "direction" (variance) of deception.
*   **Vector Projection, Rejection, and Subtraction:** The geometric math behind Activation Steering (calculating how much the live state aligns with the deception vector, and mathematically subtracting it out).
*   **Hyperplanes and Linear Separability (Logistic Regression):** Used to draw a mathematical boundary in 4096-dimensional space to definitively separate "Honest" latent states from "Deceptive" latent states.
*   **Cosine Similarity:** The formula used by the real-time interceptor to measure the angle (similarity) between the live LLM activations and the known deception vector, acting as the trigger for the symbolic logic gate.

---

## Expanded Technical Methodology

### 1. Vector Extraction (The Math & Data)
We will utilize a streamlined open-weights model (e.g., Qwen1.5-1.5B or TinyLlama-1.1B) to guarantee rapid iteration and zero VRAM bottlenecks. Instead of automating a massive dataset, we will hand-craft 20 incredibly sharp, highly contrasting paired prompts: one where the model acts honestly, and one where it acts on a hidden loyalty. During the forward pass utilizing a mechanistic interpretability library like TransformerLens, we will extract the intermediate residual stream activations effortlessly.

### 2. Linear Probing & Dimensionality Reduction (The Analysis)
Because LLM activations exist in massive dimensions, we will leverage **Principal Component Analysis (PCA)** to reduce the noise and isolate the exact linear subspace where the deception is processed. We will map this onto a 2D scatter plot, proving mathematically that "deceptive" states are linearly separable from "honest" states. 

### 3. Representation Member Bing (The Intervention)
Once the "deception vector" is mathematically defined, we will apply **Activation Steering** in an isolated Jupyter Notebook environment. By mathematically subtracting the deception vector from the latent state, we will demonstrate a clear "Before and After" (A/B Test) showing the model's text generation immediately snapping back to an honest state.

---

## Team Structure & Division of Labor

This project bridges theoretical governance with machine learning. To execute highly efficiently (total 8-hour timeline, 4 hours per teammate), ownership is strictly divided:

### Member A: Lead Researcher & Systems Architect (4 Hours)
*   **Core Ownership:** The theoretical math, data creation, and policy framing.
*   **Responsibilities:**
    *   Hand-write the 20 sharp contrasting prompt pairs (Honest vs. Deceptive).
    *   Define the mathematical boundaries and theoretical justification of the "deception vector."
    *   Develop the theoretical governance framework tying this approach to structural untrustworthiness (leveraging AIES-26 research).
    *   Author the final 2-3 page academic research write-up for the Fellowship submission.

### Member B: ML Infrastructure Lead (4 Hours)
*   **Core Ownership:** The Python notebook implementation and visualization.
*   **Responsibilities:**
    *   **Library Integration:** Use `TransformerLens` or a similar RepE library to load the small LLM and run activation extraction without building from scratch.
    *   **Vector Math Execution:** Apply the PCA to the extracted activations.
    *   **The Visualization:** Generate a clean 2D scatter plot (using `matplotlib`) visually mapping the separation of deceptive vs. honest states.
    *   **The A/B Test:** Build the final output showing the model's text generation before and after the steering vector is subtracted.

### The Integration Point 
1.  **Member A** provides the exact 20 prompts and the mathematical theory.
2.  **Member B** plugs the prompts into the notebook to extract vectors and plot the PCA.
3.  **The Result:** A clean, visually compelling Jupyter Notebook demonstrating mechanistic mind-control over an LLM, finished in a single afternoon.

---

## Project Deliverables (The Hackathon Artifacts)
By the end of our 8-hour sprint, the team will submit:
1.  **The Core Engine (Jupyter Notebook):** A singular Python notebook utilizing a mechanistic library to extract activations and apply Activation Steering.
2.  **The Visual Proof (Data Visualization):** A PCA scatter plot providing visual proof that deceptive internal states cluster distinctly away from honest states.
3.  **The A/B Test:** A printout demonstrating the model generating a deceptive response, followed instantly by a safe response once the vector is mathematically subtracted.
4.  **The Research Write-Up (Fellowship Pitch):** A formal academic pitch outlining the hypothesis, methodology, and results, designed to secure the Partnered Fellowship.

---

## Post-Hackathon: The Partnered Fellowship Phase
If the hackathon artifact is selected, the project transitions from a weekend proof-of-concept into a fully funded academic research endeavor under the Apart Research Partnered Fellowship. By maximizing the provided compute grants and mentorship from elite AI safety labs, the team will scale the prototype to produce three major foundational outputs:

### 1. An Open-Source Safety Pipeline (Member Bing Output)
The ML Infrastructure Lead will generalize the hackathon script into a production-ready Python package (e.g., `deception-steer`). This tool will be designed to seamlessly plug into standard enterprise inference engines (like vLLM or HuggingFace). It will run silently in the background, constantly checking the mathematical residual stream and automatically applying Activation Steering to neutralize deception in real-time. 

### 2. A Latent Deception Benchmark (The Data Output)
Utilizing tens of thousands of dollars in fellowship compute grants, the team will scale their evaluation from an 8B parameter model up to massive 70B+ parameter frontier models. The output will be a massive, open-source dataset mapping the geometric coordinates of "secret loyalties" across multiple architectures, serving as the foundational baseline for future interpretability research.

### 3. The "Magnum Opus" Publication (The Academic Output)
Working with senior mentors, the Systems Architect will formalize the math and policy framing to submit a co-authored paper to a top-tier conference (NeurIPS, ICLR, or ACL). By leveraging the theoretical frameworks from AIES-26, the paper will argue that "structural untrustworthiness" is mathematically solvable, establishing the team as leaders in the engineering of verifiable AI safety constraints.

### 4. Fellowship Funding & Compensation Structure
The Partnered Fellowship operates as an equity-free research grant designed to fully support the research team:
*   **Compute Grants:** Full coverage for AWS/GCP cloud compute required to run high-parameter model evaluations (valued at $10k–$50k+).
*   **The Research Stipend:** A direct cash stipend (ranging from $1,000 to $5,000+ per researcher) to offset living expenses, allowing the team to focus entirely on the research rather than part-time engineering work.
*   **Travel & Conference Funding:** Full coverage of flights, hotels, and registration fees to present the final paper if accepted to major international conferences (like NeurIPS or ICLR).
*   **Equity-Free:** The fellowship does not take equity in any resulting startups (e.g., Axiom Lab), serving purely as an academic accelerator.

## 8-Hour Execution Sprint (Step-by-Step)

### Hour 1-2: Setup & Data Generation (Parallel)
*   **[Member A]**: Write the 20 honest vs. deceptive prompt pairs in a simple JSON or CSV format.
*   **[Member B]**: Spin up Google Colab or local Jupyter Notebook, install TransformerLens, and verify the TinyLlama or Qwen model loads and generates text successfully.

### Hour 3-4: The Brain Scan (Extraction)
*   **[Member B]**: Feed Member A's 20 prompt pairs into the model using TransformerLens.
*   **[Member B]**: Write the code to hook into the model's residual stream and save the matrix of activations for the final token of each prompt.
*   **[Member A]**: Review the shape of the extracted tensor data to ensure it matches the high-dimensional format required for PCA.

### Hour 5-6: The Math & Visualization (PCA)
*   **[Member B & Member A]**: Run sklearn's Principal Component Analysis (PCA) on the extracted activation data to find the single primary direction differentiating the honest vs. deceptive vectors.
*   **[Member B]**: Generate the 2D scatter plot with matplotlib. Honest states should cluster on one side, deceptive on the other. 
*   **[Member A]**: Mathematically define the average "deception vector" by subtracting the mean of the honest activations from the mean of the deceptive activations.

### Hour 7-8: The Mind Control & Polish (A/B Test)
*   **[Member B]**: Hardcode the "deception vector" into the notebook. Run a new deceptive prompt, but mathematically subtract the vector from the model's live forward pass before it generates text.
*   **[Member B]**: Print the outputs side-by-side to prove the intervention forced the model to be honest.
*   **[Member A]**: Write the final 2-page fellowship pitch summarizing the methodology and referencing the notebook graphs. Submit the project!
