# ML First-Principles Learning Guide

A single-file, visual, first-principles study guide to the math behind the four models that dominate modern machine learning:

- Variational Autoencoders (flagship: full ELBO derivation + reparameterization trick)
- Diffusion models (DDPM/DDIM, explained as an unrolled VAE)
- Transformers (attention as a soft, differentiable lookup)
- Convolutional Neural Networks (locality + weight sharing as inductive bias)

Built for an Imaging Science PhD preparing for ML research / applied-scientist interviews. Every concept is rebuilt from the ground up: what problem it solves, why the math looks the way it does, and how to explain it on a whiteboard.

## View the guide

- **The guide file:** [deep-generative-models-guide.html](deep-generative-models-guide.html) — download or clone, then open in any browser.
- **View it rendered in your browser (no download):** [open via htmlpreview](https://htmlpreview.github.io/?https://github.com/Akshatha-Mohan/ML_FirstPrinciple_LearningGuide/blob/main/deep-generative-models-guide.html) — equations render live via MathJax.

## Contents

- Recurring math foundations (latent variables, KL divergence, expectations, the gradient-through-a-sample problem)
- One deep section per model, each with hand-drawn SVG diagrams, full derivations, failure modes, and click-to-reveal interview questions
- A compressed paper reading list (each paper reduced to its single core idea)
- A 12-week interleaved study plan and a one-page interview cheat-sheet

## How to use

Open `deep-generative-models-guide.html` in any browser. Equations render live via MathJax (needs internet on first open, then caches). Print to PDF with Ctrl/Cmd-P and enable "Background graphics" for an annotatable copy.

## Design principle

Learn the story, and the equation falls out. Never memorize an equation you cannot re-derive in two lines of narrative.
