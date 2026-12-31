# Wildlife AI Monitoring System using Camera Trap Images

A web-based AI system that automates the analysis of camera trap images using deep learning, built as my final-year BSc Computer Science project at the University of Botswana.

Supervised by Dr G. Anderson and co-supervised by Prof. Y. Ayalew.
📄 Full project report: [NandaNanduriDetailedReport.pdf](NandaNanduriDetailedReport.pdf)

## Overview
Camera traps produce thousands of images, far too many to review by hand. This system analyses each image in a single forward pass and predicts:
- **Species** (9 classes)
- **Empty frame** (animal present or not)
- **Day or night**

## Models and results
Models were fine-tuned on Snapshot Serengeti, using focal loss and weighted sampling to handle severe class imbalance.

| Model | Species accuracy | Macro F1 | Empty-frame accuracy | Day/night accuracy |
|---|---|---|---|---|
| ResNet50 | 91% | 0.87 | 96.6% | 96.4% |
| EfficientNet-B3 | 89% | 0.87 | 96.6% | 96.4% |

## Features
- Batch image upload
- Real-time inference
- CSV export of results for conservation use

## Tech stack
- **Machine learning:** PyTorch
- **Backend:** Django REST API
- **Frontend:** React

## Related work
This project led to my first-author preprint on geographic domain shift in camera trap classification:
https://doi.org/10.64898/2026.06.24.734283
