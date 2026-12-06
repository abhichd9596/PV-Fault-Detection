# PV-Fault-Detection
A Computer Vision projecct to detect faults and damages on Solar PV Panels (Course Project for CS566, UW-Madison)

## Data
- Kaggle "PV Panel Defect Dataset (link : https://www.kaggle.com/datasets/alicjalena/pv-panel-defect-dataset)
- Total 1,574 images -> 703 duplicate images and 2 conflicting lbels removed -> 869 unique images.
- Stratified Split : 607 train/ 131 val/ 131 test (see 'splits.csv').
- Raw dataset is not included (It can be downloaded from Kaggle)

## Method
- ResNet50 and EfficientNet-B0 (torchvision and ImageNet pretrained) : head-only training followed by final finetuning.
- YOLO11s-cls (Ultralytics), fully fine-tuned.
- Class-weighted cross-entropy, augmentation on training data only, all tuning on validation.
- Ensemble : Average of ResNet50 and EfficientNet-B0 probabilities.
- Grad-CAM for qualitative inspection.

## Results (test set, 131 images; majority-class baseline ~21%)
| Model | Accuracy | Macro-F1 |
|---|---|---|
| ResNet50 | 90.8% | 0.905 |
| EffcientNet-B0 | 89.3% | 0.895 |
| YOLO11s-cls | 89.3% | 0.894 |
| Ensemble (ResNet50 + EfficientNet-B0 | 91.6% | 0.917 |

- With 131 test images, 1 image is about 0.76 points, so differences of 1-2 points are within noise.
- Weakest class : Bird-drop (confused with Dusty and ELectrical-Damage).

## Figures
![ResNet50 confusion matrix](resnet50_confusion.png)
![EfficientNet-B0 confusion matrix](efficientnet_b0_confusion.png)
![ResNet50 Grad-CAM](resnet50_gradcam.png)
![EfficientNet-B0 Grad-CAM](efficientnet_b0_gradcam.png)

##Limitations
- Small test set.
- Only exact duplicates removed (near-duplicates may leak across splits)
- Grad-CAM is coarse.

##Files
- 'PV_Fault_Detection.ipynb' : Full pipeline
- 'splits.csv' : train/val/test assignment
- 'results/' : confusion matrices, Grad-CAM, training histories
