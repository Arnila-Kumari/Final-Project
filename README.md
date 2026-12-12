# DSCI 552 Final Project: Transfer Learning for Image Classification

- **Name:** Arnila Kumari
- **GitHub Username:** Arnila-Kumari
- **USC ID:** [fill in]
- **Assignment:** Final Project

## Description
Classifies images of seven scene types using transfer learning. ResNet50, ResNet101, EfficientNetB0 and VGG16 (ImageNet weights) are used as frozen feature extractors (penultimate-layer outputs), and a small head (Dense + ReLU + L2, batch normalization, 20% dropout, softmax) is trained with Adam and categorical cross-entropy. Training uses image augmentation (crop, zoom, rotation, flip, contrast, translation), a stratified 20% validation split and early stopping. Models are compared on training, validation and test macro Precision, Recall, F1 and one-vs-rest AUC.

## Structure
```
download_data.py
notebook/Final_Project.ipynb
data/train/<class>/...
data/test/<class>/...
requirements.txt
```

## Setup
```
pip install -r requirements.txt
python download_data.py "<dataset link or path to downloaded zip>"
```
Open `notebook/Final_Project.ipynb` from inside `notebook/` and run all cells.
