# Lung and Colon Histopathology Classifier

A five-class VGG-style CNN research prototype with browser-based TensorFlow.js inference.

**[Live demo](https://sumanth-histology-classifier.pages.dev/)** · **[Training notebook](notebooks/Histopathology_Classifier.ipynb)**

> Research use only; not intended for clinical diagnosis.

## Model and dataset

| Property | Value |
|---|---|
| Dataset | LC25000 |
| Images | 25,000 |
| Training / validation / test | 20,000 / 2,500 / 2,500 |
| Input | 224 × 224 RGB, raw 0–255 pixel values |
| Architecture | 13 convolution layers, five pooling blocks, three dense layers |
| Parameters | 21,154,245 |
| Optimizer | Adamax, learning rate 0.001 |
| Training epochs | 20 |
| Browser weights | 21 shards, 84.62 MB total |

Classes: colon adenocarcinoma, colon benign tissue, lung adenocarcinoma, lung benign tissue and lung squamous cell carcinoma.

Dataset: [LC25000 on Kaggle](https://www.kaggle.com/datasets/andrewmvd/lung-and-colon-cancer-histopathological-images). Dataset terms and attribution apply.

## Architecture

```mermaid
flowchart LR
    A[RGB tissue tile] --> B[Resize 224 × 224]
    B --> C[Five convolution blocks]
    C --> D[Flatten and dense layers]
    D --> E[Five-class softmax]
    E --> F[Browser score visualization]
```

The supplied browser export uses a custom TensorFlow.js loader with float32 weights. All 32 kernel and bias tensors were checked against the supplied HDF5 model and matched exactly. This establishes weight parity, not full inference or clinical validation.

## Reproduce training

Install Python dependencies with `pip install -r requirements.txt`. Download LC25000 and set the environment variable `HISTOLOGY_DATA_DIR` to its lung_colon_image_set folder, or use the default Kaggle path. Open the notebook and run the cells in order in a GPU-capable environment.

The revised notebook corrects the historical use of the test generator for validation, evaluates complete partitions and avoids double softmax during inference. It has not been retrained. The historical 99.08% result is not an independent test estimate. Augmented source images may cross random splits; patient/source-grouped evaluation and external validation are needed.

## Deployment

The supplied static browser application is hosted on Cloudflare Pages. The original deployment bundle includes HTML, JavaScript, a sample image, a local TensorFlow.js library, a manifest and 21 binary shards. The deployment assets are not yet committed. The original HDF5 file is approximately 254 MB and is excluded from ordinary Git tracking.

## Research and attribution

Portfolio contributor: Boyalla Sumanth Reddy, Amrita Vishwa Vidyapeetham.

Associated collaborative manuscript: *Histopathological Image Classification Pipeline Using CNN and DenseNet201 for Lung and Colon Cancer Detection*, reported accepted for oral presentation at CONFLUENCE 2026. The supplied notebook implements the CNN only. Full research contributor attribution and redistribution permissions should be confirmed before publishing the original assets. No open-source license has been assigned.

