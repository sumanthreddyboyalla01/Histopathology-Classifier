# Lung and Colon Histopathology Classifier

A deep-learning research project exploring automated classification of histopathological tissue images, with a browser-based inference demonstration.

**[Live demonstration](https://sumanth-histology-classifier.pages.dev/)**

> Research prototype only. Not a medical device and not intended for clinical diagnosis, treatment decisions, or patient care.

## Project overview

The application is designed to classify five tissue categories:

- Lung adenocarcinoma
- Lung squamous cell carcinoma
- Normal lung tissue
- Colon adenocarcinoma
- Normal colon tissue

The research explores convolutional neural networks (CNNs) and DenseNet201. The deployment uses a trained Keras model converted to TensorFlow.js to run inference in the browser without a dedicated inference server.

## Architecture overview

```mermaid
flowchart LR
    A[Histopathology images] --> B[Preprocessing and augmentation]
    B --> C[CNN training and evaluation]
    C --> D[Trained Keras model]
    D --> E[TensorFlow.js conversion]
    E --> F[Browser-based inference]
    G[User-selected image] --> F
    F --> H[Five-class prediction scores]
```

This diagram describes the intended research-to-deployment workflow; the exact model configuration and preprocessing must be checked against the original notebook and exported model.

## Technology stack

| Component | Technology |
| --- | --- |
| Model development | Python, TensorFlow, Keras |
| Research architectures | CNN, DenseNet201 |
| Browser inference | TensorFlow.js |
| Hosting | Cloudflare Pages |

## Dataset

The project uses the LC25000 lung and colon histopathological image dataset, which contains 25,000 images across five categories. See the [dataset record](https://www.kaggle.com/datasets/andrewmvd/lung-and-colon-cancer-histopathological-images) for access and dataset terms.

The full dataset is not intended to be bundled with this repository. The exact training sample count, split strategy, and evaluation protocol should be documented from the original notebook before publishing benchmark claims.

## Research

Associated manuscript: *Histopathological Image Classification Pipeline Using CNN and DenseNet201 for Lung and Colon Cancer Detection*.

Reported acceptance: oral presentation at the 16th International Conference on Cloud Computing, Data Science and Engineering (CONFLUENCE 2026). Acceptance does not establish publication or indexing status.

## Repository status

This is the documentation-only initialization of the repository. The original application source, TensorFlow.js model manifest and weight shards, and training notebook have not yet been uploaded. The repository is not yet a standalone runnable distribution.

After the original assets are added, preserve their relative paths and serve the static application over HTTP (for example, using `python -m http.server 8000` from the directory containing its entry page). Exact setup instructions will depend on the recovered files.

## Limitations

- Dataset-level classification performance is not evidence of clinical validity.
- LC25000 includes augmented images; split provenance must be checked to assess potential leakage.
- Prediction scores are not necessarily calibrated probabilities.
- Independent external and patient-level validation is needed before any clinical consideration.
- No benchmark metric is asserted for the deployed model until its evaluation artifacts are available.

## Attribution and licensing

Project contributor: Boyalla Sumanth Reddy, Amrita Vishwa Vidyapeetham. The associated manuscript is collaborative research; full coauthor attribution and source/model redistribution permissions should be confirmed before release. Dataset and third-party dependencies retain their respective terms. No open-source license has been assigned yet.
