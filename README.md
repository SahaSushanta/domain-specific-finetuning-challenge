\# Challenge 1 — Domain-Specific Fine-Tuning (English → Dutch)



This repository contains the implementation of a domain-specific fine-tuning pipeline for machine translation.



\## Objective



The goal is to fine-tune a pretrained Transformer model for the software domain and evaluate translation quality across multiple datasets.



\## Model



Pretrained Model:

Helsinki-NLP/opus-mt-en-nl



Architecture:

Encoder-decoder Transformer



Framework:

PyTorch + HuggingFace Transformers



\## Datasets



Training dataset:

KDE4 English–Dutch software localization dataset



General-domain evaluation:

FLORES devtest



Software-domain evaluation:

KDE4 validation split



Challenge dataset:

Dataset\_Challenge\_1.xlsx



\## Evaluation Metrics



BLEU  

chrF  

TER



\## Results



FLORES devtest (General Domain)

Baseline BLEU: 25.05

Fine-tuned BLEU: 22.31



KDE4 validation (Software UI Domain)

Fine-tuned BLEU: 37.24



Challenge Dataset

Baseline BLEU: 30.31

Fine-tuned BLEU: 26.73



\## Key Observation



Fine-tuning improved performance on KDE4 software UI localization text but reduced performance on both the FLORES dataset and the challenge dataset.



This indicates a domain mismatch between KDE4 UI localization text and the product-oriented technical descriptions in the challenge dataset.



\## Repository Structure



notebooks/

training notebook



data/

challenge dataset



results/

evaluation results and predictions



report/

analysis report

