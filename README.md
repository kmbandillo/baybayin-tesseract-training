# Baybayin Tesseract Training

A minimal handoff repository for **continuing an existing Baybayin Tesseract LSTM model with a new dataset**.

The repository is intentionally kept small. It exposes the model artifacts needed to continue training, while the notebook creates the temporary `.lstmf` files and train/evaluation/test lists during each continuation run.

## Repository structure

```text
baybayin-tesseract-training/
│
├── README.md
│
├── notebooks/
│   └── baybayin-continue-training.ipynb
│
├── models/
│   └── baseline/
│       ├── baybayin.checkpoint
│       └── baybayin.traineddata
│
└── docs/
    └── eval_cer_wer_breakdown.log
    └── eval_file.list
    └── eval_summary.md
```

### What is included

| Path | Purpose |
|---|---|
| `notebooks/` | Notebook used to continue training the Baybayin model |
| `models/baseline/baybayin.checkpoint` | Saved training checkpoint used as the starting point for continuation |
| `models/baseline/baybayin.traineddata` | Corresponding Baybayin traineddata file |
| `docs/` | Other baseline model evaluation files |

### What is intentionally not included

The repository does **not** expose:

- original training datasets;
- original `.lstmf` files;
- original `train.list`, `eval.list`, or `test.list`;
- original training scripts or study-specific preprocessing artifacts.

These are not required for the public continuation workflow.

---

## What this repository is for

The original Baybayin model was initialized from an English Tesseract model and trained for the original project.

The saved Baybayin checkpoint is now treated as the **baseline model for future continuation**.

The intended workflow is:

```text
Existing Baybayin checkpoint
            │
            ▼
       New dataset
            │
            ▼
  Prepare ground-truth data
            │
            ▼
       Generate .lstmf
            │
            ▼
 Generate new train/eval/test lists
            │
            ▼
  Continue from checkpoint
            │
            ▼
   Export new .traineddata
            │
            ▼
        Evaluate
```

This allows future contributors to add new data without needing access to the original dataset or the original training manifests.

---

## Continuation notebook

Use:

```text
notebooks/baybayin-continue-training.ipynb
```

The notebook is designed for Kaggle, Google Colab, or a local Jupyter environment with the required Tesseract training tools.

It handles the continuation workflow from dataset preparation through evaluation.

### 1. Baseline model

The notebook expects:

```text
models/baseline/
├── baybayin.checkpoint
└── baybayin.traineddata
```

The checkpoint is supplied to Tesseract with `--continue_from`.

The `.traineddata` file is supplied alongside it for the training process and for exporting the resulting model.

### 2. New dataset

The new dataset is kept **separate from this repository**.

The notebook currently uses this repository as its example dataset:

```text
https://github.com/kmbandillo/baybayin-ocr-dataset.git
```

Replace the dataset URL in the notebook when using another dataset.

The notebook searches the dataset recursively for image/ground-truth pairs such as:

```text
image.tif
image.gt.txt
```

and can use an existing:

```text
image.box
```

when provided.

### 3. `.lstmf` generation

The notebook prepares the new dataset and generates the `.lstmf` files required by the Tesseract LSTM training process.

These files are created in the temporary working environment.

They do **not** need to be added to this GitHub repository.

### 4. New manifests

The notebook automatically creates:

```text
new_train.list
new_eval.list
new_test.list
```

in its temporary working directory.

These lists are generated from the new dataset for that particular continuation run.

They are **not stored in the public repository**.

The default split is:

```text
90% training
 5% evaluation
 5% testing
```

using a fixed random seed.

### 5. Continue training

The notebook detects the current iteration stored in the baseline checkpoint before the real training run.

It then calculates:

```text
MAX_ITERATIONS =
    current checkpoint iteration
    +
    additional iterations
```

This is important because `--max_iterations` is an absolute target. A continuation run must use a value greater than the iteration already stored in the checkpoint.

The default additional training amount in the notebook is:

```text
200,000 iterations
```

This can be changed in the configuration section.

### 6. Export the model

After training, the notebook exports a new `.traineddata` file from the selected continuation checkpoint.

It also keeps the new checkpoint so it can be used as the starting point for another continuation run later.

### 7. Evaluate

The notebook creates a held-out test split from the new dataset and evaluates the continued model against it.

The evaluation output is kept in the temporary working directory.

---

## Baseline vs. new data

The important distinction is:

```text
PUBLIC TRAINING REPOSITORY

baseline checkpoint
baseline traineddata
notebook
        │
        │
        └───────────────┐
                        │
                        ▼
                 NEW DATASET
                 supplied separately
                        │
                        ▼
                 new .lstmf files
                        │
                        ▼
                 new manifests
                        │
                        ▼
                 continued model
```

The original training data and manifests are not part of this workflow.

---

## Model iteration and continuation

The baseline checkpoint already contains the state of the previous training run.

Therefore, this is **not** a fresh training run:

```text
English model
→ train from zero
```

Instead, it is:

```text
Baybayin checkpoint
→ continue training
```

The notebook takes care of determining a suitable absolute `--max_iterations` from the checkpoint's current iteration.

---

## What to preserve after a continuation run

The notebook creates a handoff directory containing:

```text
new checkpoint
new traineddata
training log
evaluation log
```

For another future continuation, the newly selected checkpoint and corresponding traineddata can become the next baseline.

Conceptually:

```text
Baseline v1
   ↓
New dataset
   ↓
Continued model v2
   ↓
New dataset
   ↓
Continued model v3
   ↓
...
```

This allows the model to evolve incrementally.

---

## Requirements

The notebook checks for:

```text
tesseract
lstmtraining
lstmeval
combine_tessdata
```

If they are not available, the notebook attempts to install the required Tesseract packages on Debian/Ubuntu-based environments.

For environments where automatic installation is unavailable, install the Tesseract training tools before running the notebook.

---

## Notes for contributors

Use a new dataset that contains valid image/ground-truth pairs suitable for Tesseract LSTM training.

Before a long training run, make sure:

1. the baseline checkpoint and traineddata are present;
2. the new dataset contains matching image and `.gt.txt` files;
3. `.lstmf` generation completes successfully;
4. the generated manifests contain valid `.lstmf` paths; and
5. the checkpoint iteration is detected successfully.

Do not overwrite the baseline model until the continued model has been evaluated and selected as the new baseline.


