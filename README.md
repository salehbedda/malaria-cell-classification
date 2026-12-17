# Malaria Cell Classification

Comparative computer vision experiments for classifying microscopic blood-cell images as **parasitized** or **uninfected**.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![Status](https://img.shields.io/badge/Evaluation-under%20review-orange)

> **Research prototype — evaluation under review.** The published dataset contains exact duplicates across the training and evaluation splits. Historical scores are included for transparency, not as evidence of independent test performance. This project is not intended for clinical diagnosis or patient care.

## Overview

This academic project explores traditional machine learning, custom convolutional neural networks and transfer learning for binary image classification. Its objectives are to compare modeling approaches, explore image augmentation and document the limitations of the experimental pipeline.

## Approach

- Image loading, resizing to 64 × 64 RGB and rescaling.
- Training-time augmentation: rotations, shifts, zoom, shear and horizontal flips.
- Classical classifiers using features extracted by VGG19 or a CNN.
- Two custom CNN architectures and a VGG16-based transfer-learning model.
- Feature fusion using ImageNet-initialized Xception and NASNetMobile.
- Training callbacks, loss curves and exploratory classification metrics.

### Fusion architecture

```mermaid
flowchart LR
    A["RGB image · 64 × 64"] --> B["Resize · 71 × 71"]
    A --> D["NASNetMobile"]
    B --> C["Xception"]
    C --> E["Global average pooling"]
    D --> F["Global average pooling"]
    E --> G["Concatenate"]
    F --> G
    G --> H["Dropout · 0.5"]
    H --> I["Dense · sigmoid"]
    I --> J["Binary prediction"]
```

The diagram describes the architecture implemented in the notebook; it does not imply clinical validation.

## Dataset

The repository currently includes 43,390 image-file entries:

| Directory | Image files |
| --- | ---: |
| Training | 27,558 |
| Evaluation (named testing_set) | 15,832 |
| Total | 43,390 |

The evaluation split contains 7,952 parasitized and 7,880 uninfected images. A Git blob hash audit found that **all 15,832 evaluation images also appear in the training directory**, leaving 27,558 distinct image blobs across the two splits.

The earlier documentation identifies Kaggle as the source, but the exact dataset release and redistribution terms have not yet been verified. See [dataset and evaluation audit](docs/evaluation-audit.md) for details.

## Historical experiment results

These figures are the saved notebook outputs, rounded for readability. The directory named testing_set was also used for validation during training, and its images overlap with training. **None of these values is an independently validated test score.**

| Model | Recorded metric | Value |
| --- | --- | ---: |
| Custom CNN 1 | Evaluation accuracy | 95.83% |
| Custom CNN 2 | Evaluation accuracy | 95.90% |
| VGG16 | Final-epoch validation accuracy | 91.42% |
| Xception + NASNetMobile fusion | Evaluation accuracy | 97.89% |

The classification report and classical model comparisons also require correction because predictions may be compared with labels in a different order. Independent accuracy, precision, recall, F1 and ROC-AUC remain to be established.

## Repository layout

```text
.
├── malaria-pred.ipynb       # Original experimental notebook
├── requirements.txt        # Proposed environment dependencies
├── Malaria Cells/          # Historical dataset snapshot
│   ├── training_set/
│   └── testing_set/
├── Test_Images/            # Example images
├── docs/
│   └── evaluation-audit.md
├── Documentation.rst       # Documentation index
├── docu.pdf                # Historical project report
└── .gitignore
```

## Getting started

Clone the repository and create an isolated Python environment:

```bash
git clone https://github.com/salehbedda/Disease-Prediction-Model-master.git
cd Disease-Prediction-Model-master
python -m venv .venv
```

Activate the environment (Windows PowerShell: `.venv\Scripts\Activate.ps1`; macOS/Linux: `source .venv/bin/activate`), then:

```bash
python -m pip install -r requirements.txt
jupyter notebook malaria-pred.ipynb
```

Python 3.10 or 3.11 is a proposed starting point for the TensorFlow 2.12 environment. The dependency file has been reconciled with the notebook imports, but installation and end-to-end execution have not yet been tested. The notebook includes exploratory, out-of-order cells and references to saved model files that are not committed; running all cells from a fresh kernel is not currently supported. See the audit before attempting to reproduce the historical scores.

## Next steps

- Create non-overlapping training, validation and test splits with duplicate and, where available, patient-level grouping.
- Repair prediction-to-label alignment and binary ensemble voting.
- Make the notebook reproducible from a clean environment and regenerate evaluation results.
- Verify dataset provenance and move full datasets and generated model artifacts out of version control.

## License and data attribution

No verified license file is present in this repository. The earlier documentation referred to MIT, but licensing and third-party dataset terms need confirmation before a license is published.

## Author

Saleh Gamal Bedda · [GitHub](https://github.com/salehbedda) · [LinkedIn](https://www.linkedin.com/in/salehbedda/)
