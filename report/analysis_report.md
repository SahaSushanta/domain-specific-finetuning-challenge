
# Analysis Report

## Objective
The goal of this project was to design and implement a domain-specific fine-tuning pipeline for a small encoder-decoder Transformer model for English-to-Dutch translation.

## Model Used
- Model: Helsinki-NLP/opus-mt-en-nl
- Type: Pretrained encoder-decoder Transformer
- Framework: Hugging Face Transformers (PyTorch-based)

## Datasets Used
- Training dataset: KDE4 English-Dutch parallel corpus
- General-domain evaluation: FLORES devtest
- Software-domain evaluation: KDE4 validation split
- Final challenge evaluation: attached Excel dataset

## Experimental Findings
The fine-tuned model improved performance on the KDE4 validation set, showing successful adaptation to KDE4-style software localization text.

However, performance decreased on FLORES devtest and on the provided challenge dataset.

## Interpretation
This result suggests a domain mismatch between the fine-tuning dataset and the challenge dataset.

The KDE4 dataset mainly contains desktop software UI localization text such as menu items, dialog messages, and interface commands.

The challenge dataset, however, contains product-oriented technical descriptions related to consumer electronics, including hardware specifications, marketing-style feature descriptions, and formatting placeholders.

Although both belong to the broader technical domain, they differ in language style and terminology.

## Conclusion
The experiment demonstrates that domain-specific fine-tuning can improve in-domain performance, but its success depends heavily on the alignment between the training corpus and the true target domain.
