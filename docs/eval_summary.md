# Baybayin OCR Model Evaluation Summary

## Overview
This document describes the evaluation of the Stage 3 Baybayin Tesseract LSTM model on `eval_file.list`, including the evaluation methodology, confusion matrix generation, and interpretation of results.

---

## 1. Evaluation Dataset

### Dataset Composition
- **Total samples**: 7,036 entries
- **Words**: 5,629 (80%)
- **Character-only samples**: 1,407 (20%)

### Dataset Integrity Verification

Before final model evaluation, the training, validation, and test datasets were verified to ensure that no duplicate image files were shared across the dataset splits. Instead of relying solely on filenames, a SHA-256 hash was computed for every image file referenced in each split. The resulting hashes were then compared to detect duplicate files regardless of their filenames or storage locations.

The comparison found no matching hashes between the training, validation, and test datasets, confirming that no identical image files were shared across the splits. This verification helps prevent data leakage and ensures that the reported evaluation metrics were computed using previously unseen image samples.

## 2. Trained Model

**Model Path**: `models\baseline\baybayin.traineddata`

**Model Details**:
- This Stage 3 or the final model was fine-tuned from the Stage 2 best checkpoint
- Trained for 13,649 iterations
- Architecture: LSTM-based Baybayin character recognition
- Inference: Uses Tesseract's `lstmeval` tool to compute character error rate (CER) and word error rate (WER)

---

## 3. Evaluation Methodology
### 3.1 Tesseract lstmeval Tool
The evaluation was performed using Tesseract's built-in `lstmeval` command with the following invocation:

*The directories in this command are based on the local copy of the device used to train and evaluate the model*

```bash
lstmeval \
  --model releases/tesseract_training/data/newest_training/stage3/stage3_model.traineddata \
  --eval_listfile releases/tesseract_training/data/newest_training/eval_file.list \
  --verbosity 2
```

**Key Parameters**:
- `--verbosity 2`: Emits `Truth:` / `OCR:` pairs for every sample, making it possible to compute confusion matrices and mismatch logs

### 3.2 Error Metrics

#### Character Error Rate (CER)
- **Definition**: Percentage of character-level edit distance across all predictions
- **Result**: **1.9924%** CER
- **Interpretation**: About 2 out of every 100 characters are misrecognized

#### Word Error Rate (WER)
- **Definition**: Percentage of samples whose token-level output differs from truth
- **Result**: **5.0881%** WER
- **Interpretation**: About 5 out of every 100 samples contain a word-level mismatch

---

## 4. Confusion Matrix Generation

### 4.1 Data Source
The full evaluation log file: (`code\tesseract_training\eval_cer_wer_breakdown.log`) contains **Truth/OCR pairs** for every prediction:
- Correct predictions: `Truth: X` followed by `OCR  : X`
- Incorrect predictions: `Truth: X` followed by `OCR  : Y` where `X != Y`

### 4.2 Confusion Matrix Computation

#### Step 1: Parse Truth/OCR Pairs
1. Extract all `Truth:` and `OCR:` values from the verbose log
2. For each `(Truth, OCR)` pair, increment the corresponding cell in the confusion matrix

#### Step 2: Build Raw Counts Matrix
- **Rows**: True character labels (what the model should recognize)
- **Columns**: Predicted character labels (what the model output)
- **Cell [i,j]**: Count of times character `i` was classified as `j`
- **Diagonal cells**: Correct predictions (`Truth == OCR`)
- **`<DEL>` column**: Deletions (characters omitted by the model)
- **`<INS>` row**: Insertions (extra characters hallucinated by the model)

### 4.3 Matrix Dimensions
- **Rows**: 21 (20 base glyph classes + `<INS>` row)
- **Columns**: 21 (20 base glyph classes + `<DEL>` column)
- **Character Set**: A, E/I, O/U, KA, GA, NGA, TA, DA/RA, NA, PA, BA, MA, YA, LA, WA, SA, HA, Kudlit E/I, Kudlit O/U, Virama, plus insertion/deletion