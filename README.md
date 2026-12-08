# Fruit Detection

Fruit Detection was a group project developed for COSC 480 (Computer Vision) at Eastern Michigan University. The project focused on detecting and classifying fruits in images by comparing different object detection models.

My contribution focused on the implementation, training, and evaluation of a Faster R-CNN model using PyTorch.

## Technologies Used

- Python
- PyTorch
- Torchvision
- Faster R-CNN
- Google Colab

## Dataset

The dataset contains 8,479 images across six fruit categories:

- Apple
- Banana
- Grape
- Orange
- Pineapple
- Watermelon

## Model Training

The Faster R-CNN model was trained using the following configuration:

| Parameter | Configuration |
|---|---|
| Backbone | ResNet-50 FPN |
| Epochs | 5 |
| Batch Size | 4 |
| Optimizer | SGD |

## Successful Predictions

Examples of fruits correctly classified and detected by the model.

<img src="images/successful-1.png" width="48%">
<img src="images/successful-2.png" width="48%">
<img src="images/successful-3.png" width="48%">

## Unsuccessful Predictions

Examples of missed detections and incorrect classifications.

<img src="images/partial-detection.png" width="48%">
<img src="images/failed-detection.png" width="48%">
