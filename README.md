# Secret Loyalties: Mechanistic Interpretability Defense

## Overview
This repository contains our codebase for the Apart Research **Secret Loyalties Hackathon**. 

We are tackling the critical problem of "Secretly Loyal AI". Currently, standard AI safety training (like RLHF) often fails to actually remove hidden behaviors in AI models—it just teaches them to disguise those behaviors better. If an open-source AI is secretly programmed to serve a hidden corporate or nation-state agenda, standard testing won't catch it. 

To solve this, we don't look at the text the AI outputs. Instead, we use **Mechanistic Interpretability** to look directly inside the AI's neural connections. By analyzing the high-dimensional numbers (activations) circulating inside the model, we can detect and neutralize hidden deception *before* the AI even generates a harmful response.

## How It Works 
1. **Extraction:** We feed a small, fast model (like Qwen or TinyLlama) paired prompts—meaning one Honest version and one Deceptive version. 
2. **Analysis:** We extract the model's internal data streams as it processes those prompts. Using a technique called Principal Component Analysis (PCA), we find the exact mathematical "direction" or pattern that represents deception.
3. **Activation Steering (The Fix):** Once we find that deception pattern, we can mathematically subtract it from the model in real-time. This forces the AI to snap back into an honest state, neutralizing the hidden loyalty entirely.

## Repository Structure
* **`data/`**: Contains our curated dataset of contrasting prompts (`prompts.json`).
* **`notebooks/`**: The main Jupyter Notebooks demonstrating the extraction code, the visual scatter plots mapping the AI's brain, and the final "Before/After" A/B test.
* **`src/`**: Background Python scripts and utilities.

## Getting Started
1. Clone this repository: 
   ```bash
   git clone https://github.com/fawazishola/secret_loyalties_project.git
   ```
2. Install the required libraries (Note: We use `TransformerLens` to interact with the model internals):
   ```bash
   pip install -r requirements.txt
   ```
3. Open the `notebooks/` folder to run the core demonstrations.

## The Team
- **Fawaz**: Systems Architect (Theoretical Math & Policy)
- **KEN**: ML Infrastructure Lead (Python Interventions & Visualizations)

## 8-Hour Execution Sprint (Step-by-Step for KEN & Fawaz)

### Hour 1-2: Setup & Data Generation (Parallel)
*   **[Fawaz]**: Write the 20 honest vs. deceptive prompt pairs in data/prompts.json.
*   **[KEN]**: Spin up Google Colab or your local Jupyter environment, install equirements.txt, and verify the TinyLlama or Qwen model loads successfully with TransformerLens.

### Hour 3-4: The Brain Scan (Extraction)
*   **[KEN]**: Feed Fawaz's 20 prompt pairs into the model using TransformerLens.
*   **[KEN]**: Hook into the model's residual stream and save the matrix of activations for the final token of each prompt.
*   **[Fawaz]**: Review the shape of the extracted tensor data to ensure it matches the high-dimensional format required for PCA.

### Hour 5-6: The Math & Visualization (PCA)
*   **[KEN & Fawaz]**: Run sklearn's Principal Component Analysis (PCA) on the extracted activation data to find the single primary direction differentiating the honest vs. deceptive vectors.
*   **[KEN]**: Generate the 2D scatter plot with matplotlib. Honest states should cluster on one side, deceptive on the other. 
*   **[Fawaz]**: Mathematically define the average "deception vector" by subtracting the mean of the honest activations from the mean of the deceptive activations.

### Hour 7-8: The Mind Control & Polish (A/B Test)
*   **[KEN]**: Hardcode the "deception vector" into a new Jupyter notebook. Run a deceptive prompt natively, then run it again while mathematically subtracting the vector from the model's live forward pass before it generates text.
*   **[KEN]**: Print the outputs side-by-side to prove the intervention successfully forced the model to be honest.
*   **[Fawaz]**: Write the final 2-page fellowship pitch summarizing the methodology and referencing KEN's notebook graphs, then submit!
