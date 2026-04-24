# CNN-GAN-Hardened-DNA-Steganography

# CNN-GAN Hardened DNA Steganography

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO_NAME/blob/main/cnn_gan_dna_steg.ipynb)
![Python](https://img.shields.io/badge/Python-3.8+-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-red)

---

## What is this?

This project implements a deep learning-based DNA steganography system for securing patient data in healthcare environments. The idea is to hide secret authentication information — such as a hospital device's identity — inside a patient's DNA sequence before uploading it to the cloud. This way, when the DNA data arrives at the cloud server, it can be verified as genuine and not tampered with.

The system works in three stages. First, a **CNN Position Predictor** analyses the DNA sequence and learns which nucleotide positions are biologically safe to embed secret bits into — positions where making a substitution will not disrupt the GC-pair balance or thermodynamic stability of the DNA. Second, a **Deterministic Embedder** hides the secret message at those selected positions using a simple XOR-based substitution rule, which is fully reversible so the original message can be recovered with zero error. Third, a **CNN Discriminator** acts as an adversarial steganalysis network — it is trained to detect whether a DNA sequence has been tampered with, and in turn forces the predictor to find hiding spots that are statistically indistinguishable from a real unmodified sequence. The predictor and discriminator are trained against each other in a GAN-style loop until the discriminator can no longer tell the difference between a real and a stego DNA sequence. A new metric called the **Detection Resistance Score (DRS)** measures how close the discriminator is to random guessing — a DRS of 1.0 means the hidden data is perfectly undetectable.

---

## Project Structure

```
cnn-gan-dna-steganography/
├── cnn_gan_dna_steg.ipynb   # main notebook — run this
├── README.md
└── results/                 # output plots saved here after running
    ├── cnn_gan_results.png
    └── pareto_frontier.png
```

---

## How to Run

### Google Colab (easiest)
1. Click the **Open in Colab** badge above
2. Runtime → Change runtime type → **T4 GPU**
3. Runtime → **Run all**

### Local
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
pip install torch biopython matplotlib seaborn scikit-learn pandas
jupyter notebook cnn_gan_dna_steg.ipynb
```

---

## Notebook Walkthrough

| Cell | What it does |
|---|---|
| 1–3 | Install libraries, set hyperparameters |
| 4 | Generate synthetic DNA sequences |
| 5 | Deterministic embedder (lossless XOR substitution) |
| 6 | Build CNN Predictor and CNN Discriminator |
| 7–8 | Dataset, position labels, loss functions |
| 9 | Pre-train the CNN position predictor |
| 10–11 | GAN adversarial training loop |
| 12–13 | Evaluation and comparison table |
| 14–15 | Plots — training curves and Pareto frontier |
| 16 | Save model weights |
| 17 | *(Optional)* Load real NCBI sequences |

---

## Key Metrics

| Metric | Description | Target |
|---|---|---|
| Error Rate | Bits incorrectly recovered | 0.0 |
| GC Deviation | Change in GC content after embedding | ~0.0 |
| Expansion Rate | Change in sequence length | 0.0 |
| DRS | How undetectable the embedding is (0–1) | ≥ 0.90 |

---

## Tech Stack

- **PyTorch** — CNN predictor and discriminator
- **BioPython** — NCBI sequence fetching (optional)
- **NumPy / Pandas** — data handling
- **Matplotlib / Seaborn** — visualisations

---

## Authors

Sonia Singh
Indira Gandhi Delhi Technical University for Women, Delhi
