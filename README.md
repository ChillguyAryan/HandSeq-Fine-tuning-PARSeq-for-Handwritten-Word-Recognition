# PARSeq for Handwritten Word Recognition on IIIT-HW-English-Word

Fine-tuning **PARSeq**, a scene text recognition model, on **handwritten English words**, and comparing the **zero-shot** (pretrained) and **fine-tuned** models with **AR** and **NAR** decoding.

## Scene Text Recognition (STR)

**Scene Text Recognition** is the task of reading the text in a cropped image of a single word, such as a sign, a label or a handwritten word. The input is an image and the output is a character string. STR models are trained mainly on printed text; **handwriting** is harder because letter shapes vary between writers, cursive strokes join characters, and pairs like `rn`/`m` look alike.

## PARSeq

**PARSeq** (*Permuted Autoregressive Sequence*) is an STR model from *Scene Text Recognition with Permuted Autoregressive Sequence Models* (Bautista & Atienza, ECCV 2022), [github.com/baudm/parseq](https://github.com/baudm/parseq).

- **Encoder:** a Vision Transformer reads the word image (resized to 32 × 128) as 8 × 16 = 128 patches.
- **Decoder:** a single transformer decoder layer predicts the characters, attending to the text context and to the image patches.
- **Charset:** 94 characters (digits, upper- and lower-case letters, punctuation), up to 25 characters per word, plus an end-of-sequence token [E].

PARSeq is trained with **Permutation Language Modeling (PLM)**: instead of only learning to read left to right, it learns to predict characters in several different orders. Because of this, one trained model supports different decoding schemes:

- **AR (autoregressive) decoding** generates one new token per iteration, left to right, each step using the characters already predicted.
- **NAR (non-autoregressive) decoding** generates all output tokens at the same time, without context between characters.
- **Iterative refinement** re-predicts every character using the previous output as context from both sides (a cloze mask). In the paper's words: *"Iterative refinement can be performed regardless of the initial decoding method (AR or NAR)."*

The two settings reported in the paper, and used here:

| Name | Decoding |
|---|---|
| **AR1** | AR decoding **+ 1** refinement iteration (PARSeq<sub>A</sub>) |
| **NAR2** | NAR decoding **+ 2** refinement iterations (PARSeq<sub>N</sub>) |

## Data: IIIT-HW-English-Word

Offline, camera-captured handwritten English words from CVIT, IIIT Hyderabad: 757,830 word images from 1,215 writers (official splits: train 521,298, val 66,566, test 169,966).

| Split | Images used |
|---|---|
| Train | 200,000 (random subset of the official train split) |
| Validation | 10,000 (random subset of the official val split) |
| Test | 169,966 (full official test split) |

The pretrained PARSeq-S model is fine-tuned on the 200K training words with the official training code.

## Results

Test set: 169,966 words, 94-character case-sensitive evaluation.
**Word accuracy** = % of words predicted exactly right. **CER** (character error rate) = total character errors / total label characters.

| Decoding | Zero-shot Word Acc | Zero-shot CER | Fine-tuned Word Acc | Fine-tuned CER |
|---|---|---|---|---|
| **AR1** | 79.71% | 6.29% | **88.09%** | **3.32%** |
| **NAR2** | 78.26% | 19.19% | **87.38%** | **9.11%** |

- Fine-tuning raises AR1 word accuracy by **8.38 points** and cuts its CER by **47%**.
- After fine-tuning, NAR2 is only **0.71 points** behind AR1 in word accuracy.
