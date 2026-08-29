# Baybayin Tesseract Training

A handoff repository for **continuing an existing Baybayin Tesseract LSTM model with a new dataset**.

The repository contains the baseline model artifacts and the notebook used to continue training. The new dataset is kept separate, while temporary `.lstmf` files, manifests, training outputs, and evaluation results are created in the notebook's working environment.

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
    ├── eval_cer_wer_breakdown.log
    ├── eval_file.list
    └── eval_summary.md
```

The `docs/` files are existing evaluation/reference artifacts associated with the baseline model. They are not required by the continuation notebook.

### Included

| Path                                         | Purpose                                                          |
| -------------------------------------------- | ---------------------------------------------------------------- |
| `notebooks/baybayin-continue-training.ipynb` | Notebook for continuing the Baybayin model with a new dataset    |
| `models/baseline/baybayin.checkpoint`        | Baseline checkpoint used to resume training                      |
| `models/baseline/baybayin.traineddata`       | Baseline `traineddata` used during continuation and model export |
| `docs/`                                      | Existing baseline evaluation/reference files                     |

### Not included

The repository does not contain:

* the original training dataset;
* the original `.lstmf` files;
* the original training manifests;
* the original training scripts or study-specific preprocessing files.

These are not required for the continuation workflow.

---

## Model background

The initial or starter Baybayin `traineddata` was prepared using an existing English Tesseract model as a starting point for the model components required for LSTM training, particularly the `lstm-unicharset` and `lstm-recoder`, together with the `lstm-word-dawg` language-model component.

The resulting model was then trained using a Baybayin dataset containing characters, words, and phrases.

The saved Baybayin checkpoint is the baseline for this continuation workflow.

---

## Continuation workflow

```text
Handoff repository
    │
    ├── baseline checkpoint
    └── baseline traineddata
            │
            ▼
     New dataset repository
            │
            ▼
   Inspect dataset and annotations
            │
            ▼
      Prepare complete samples
     (image + .gt.txt + .box)
            │
            ▼
        Generate .lstmf
            │
            ▼
  Create NEW train/eval/test lists
            │
            ▼
   Continue from baseline checkpoint
            │
            ▼
    Export new .traineddata
            │
            ▼
          Evaluate
            │
            ▼
    Package artifacts as ZIP
```

---

## Continuation notebook

The main notebook is:

```text
notebooks/baybayin-continue-training.ipynb
```

It is designed for Kaggle, Google Colab, or a local Jupyter environment with the required Tesseract training tools.

### Repository configuration

The notebook uses two separate GitHub repositories.

The **handoff repository** contains the baseline model artifacts:

```python
HANDOFF_REPO_URL = "https://github.com/YOUR_USERNAME/YOUR-BAYBAYIN-TRAINING-REPO.git"
```

It is expected to contain:

```text
models/baseline/
├── baybayin.checkpoint
└── baybayin.traineddata
```

The **new dataset repository** contains the additional data:

```python
DATASET_REPO_URL = "https://github.com/kmbandillo/baybayin-ocr-dataset.git"
```

Both repositories are cloned into the Kaggle working directory.

---

## Baseline model and version

The baseline `traineddata` is inspected in the notebook with `combine_tessdata` to display its packaged components and version.

The current baseline `traineddata` reports:

```text
4.1.1
```

and its extracted components include:

```text
lstm
lstm-punc-dawg
lstm-word-dawg
lstm-unicharset
lstm-recoder
version
```

The continuation workflow is therefore intended for a Tesseract 4.1.1-compatible environment.

---

## New dataset

The new dataset remains separate from this repository.

Before preparing a new dataset, its characteristics can be compared with a known-working dataset, including:

* image format;
* image dimensions and resolution/DPI;
* color mode;
* image quality and readability; and
* ground-truth text format and encoding.

For datasets that require character or text-region box annotations, `.box` files should be manually checked to ensure that the coordinates are valid and that the boxes accurately enclose the intended characters or text.

**jTessBoxEditor** may be used to create or inspect `.box` annotations. A custom Python-based box viewer may also be used for easier inspection of the image and its box annotations.

For complete Tesseract requirements and specifications, refer to the official [Tesseract Training Documentation](https://tesseract-ocr.github.io/tessdoc/tess5/TrainingTesseract-5.html).

A complete training sample is expected to contain:

```text
image.tif
image.gt.txt
image.box
```

The notebook does not automatically generate missing box annotations. Images without a matching `.gt.txt` or `.box` are reported and excluded from further preparation.

---

## Dataset preparation

The notebook searches the new dataset recursively for image, ground-truth, and box files.

Only complete image/ground-truth/box pairs are copied into the temporary preparation directory.

The notebook also handles filename collisions when different source directories contain files with the same name.

The prepared samples are then used for `.lstmf` generation.

---

## `.lstmf` generation

The prepared samples are converted into `.lstmf` files for use by `lstmtraining`.

Generation is performed with a progress bar rather than printing every successful file.

A failed sample does not stop the entire generation process. Successful samples continue through the workflow, while failures are recorded in:

```text
lstmf_generation_failures.txt
```

The final summary reports the number of successful and failed samples.

---

## Train/evaluation/test split

The notebook creates temporary manifests from the successfully generated `.lstmf` files:

```text
new_train.list
new_eval.list
new_test.list
```

These files exist only in the notebook's working environment and are not part of the public repository.

The default split is:

```text
90% train
 5% eval
 5% test
```

A fixed random seed is used so the same set of generated `.lstmf` files produces the same split when the same seed is used.

The original training manifests are not required.

The generated manifests are validated before training to ensure that their referenced `.lstmf` files exist and are non-empty.

---

## Continuing training

The baseline checkpoint contains the training state from the previous run, including its current iteration.

The notebook reads the current checkpoint iteration using a temporary training probe.

The continuation target is then calculated as:

```text
MAX_ITERATIONS =
    current checkpoint iteration
    + ADDITIONAL_ITERATIONS
```

The default additional training amount is:

```text
200,000 iterations
```

The training command resumes from:

```text
models/baseline/baybayin.checkpoint
```

using `--continue_from`.

Training output is written to:

```text
continued_training/training.log
```

The notebook displays the latest portion of the training log while the process is running.

---

## Stopping training early

The notebook includes a manual stopping cell for terminating training before the configured iteration target.

The stopping code is commented out by default to prevent accidental termination.

Checkpoints already written during the run remain available for selection and export.

---

## Exporting the continued model

After training, the notebook identifies the checkpoints produced by the continuation run.

The selected checkpoint is converted into a new `.traineddata` model with `lstmtraining --stop_training`.

The resulting checkpoint and `.traineddata` represent the continued model and can serve as the baseline for a later continuation run.

---

## Evaluation

The continued model is evaluated using the held-out test set generated from the new dataset.

The test set remains separate from the training and evaluation splits.

The evaluation output is saved to:

```text
continued_training/new_dataset_test.log
```

---

## Handoff package

After evaluation, the notebook collects:

```text
selected checkpoint
exported .traineddata
training.log
new_dataset_test.log
```

into a temporary `handoff/` directory and packages them as:

```text
baybayin-handoff.zip
```

The ZIP package can be downloaded from the Kaggle working directory and used to preserve the resulting model version for future continuation work.

For a subsequent continuation cycle, the newly selected checkpoint and corresponding `.traineddata` can replace the previous baseline artifacts.

---

## Requirements

The notebook checks for:

```text
tesseract
lstmtraining
lstmeval
combine_tessdata
```

The baseline `traineddata` reports Tesseract version **4.1.1**, so a compatible environment is used for the continuation workflow.

---

## Summary

The public repository provides the baseline model and the notebook required for continued training:

```text
baseline checkpoint
        +
baseline traineddata
        +
continuation notebook
        ↓
new dataset supplied separately
        ↓
image + .gt.txt + .box validation
        ↓
.lstmf generation
        ↓
temporary train/eval/test manifests
        ↓
continued training
        ↓
new checkpoint + traineddata
        ↓
evaluation
        ↓
baybayin-handoff.zip
```
