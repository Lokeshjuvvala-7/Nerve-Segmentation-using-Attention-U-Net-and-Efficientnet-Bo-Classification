## Ultrasound Nerve Segmentation & Analysis

A deep learning framework for accurate nerve localization and analysis from ultrasound images using advanced preprocessing, segmentation, and classification techniques.

---

## Overview

Ultrasound imaging is widely used for nerve identification, but it suffers from **speckle noise, low contrast, and complex anatomical structures**. This project addresses these challenges by building a **robust end-to-end pipeline** that enhances image quality, segments nerve regions, and supports intelligent analysis.

---

## Key Features

-  Upload ultrasound images for analysis
-  CLAHE + SRAD preprocessing for noise reduction and contrast enhancement
-  Attention U-Net for precise nerve segmentation
-  ROI (Region of Interest) extraction
-  EfficientNet-B0 integration for classification
-  Performance metrics (Dice Coefficient & IoU)
-  Training graphs visualization (Loss & Dice curves)
-  Feedback system to store new data for future training
-  Inference time tracking
-  Interactive frontend using Gradio

---

## System Architecture

```
Input Image
     ↓
CLAHE + SRAD Preprocessing
     ↓
Attention U-Net Segmentation
     ↓
Mask Generation
     ↓
ROI Extraction
     ↓
EfficientNet-B0 Classification
     ↓
Output + Metrics + Graphs
```

---

## Techniques Used

### Preprocessing
- **CLAHE (Contrast Limited Adaptive Histogram Equalization)**
- **SRAD (Speckle Reducing Anisotropic Diffusion)**

### Segmentation
- **Attention U-Net** with attention gates for better feature localization

### Classification
- **EfficientNet-B0** (pretrained on ImageNet)

### Evaluation Metrics
- **Dice Coefficient**
- **Intersection over Union (IoU)**

---

## Project Structure

```
project/
│
├── data/
│   ├── images/
│   ├── masks/
│
├── models/
│   ├── attention_unet.py
│   ├── efficientnet.py
│
├── preprocessing.py
├── dataset.py
├── train_segmentation.py
├── train_classifier.py
├── inference.py
├── app.py
├── loss.png
├── dice.png
└── README.md
```

---

## Installation

```bash
pip install segmentation-models-pytorch timm gradio opencv-python
```

---

## Usage

### 1. Train Segmentation Model
```bash
python train_segmentation.py
```

### 2. Train Classifier (Optional)
```bash
python train_classifier.py
```

### 3. Run Frontend
```bash
python app.py
```

---

## Frontend Capabilities

- Upload ultrasound image
- Generate nerve mask
- Visualize ROI
- Display performance metrics
- Show training graphs
- Save new data as feedback
- Display inference time

---

## Results

- Improved contrast and noise reduction using CLAHE-SRAD
- Accurate nerve localization using Attention U-Net
- High overlap scores (Dice & IoU)
- Stable convergence observed in training curves

---

## Sample Outputs

| Input Image | Mask | ROI |
|------------|------|-----|
| ✔️ | ✔️ | ✔️ |

---

## Future Enhancements

- Real-time model retraining
- Deployment using TensorRT / ONNX
- Integration with clinical systems
- Multi-class segmentation

---

## Contributors

- Lokesh Juvvala
- Medagam Jyothi
- Pakuri Deepak
- Kalagadda Sowmya

---

## License

This project is for academic and research purposes.

---

## Acknowledgment

This work demonstrates the integration of deep learning techniques for practical medical imaging applications, aiming to assist clinicians in accurate and efficient nerve analysis.

---

*If you found this project useful, consider giving it a star ⭐*

