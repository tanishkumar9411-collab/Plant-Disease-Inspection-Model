# PlantVillage Crop Disease Classification using CNN

This repository contains a Deep Learning project that classifies crop leaf images into 38 distinct health and disease categories. The model is built using a custom Convolutional Neural Network (CNN) implemented in TensorFlow and Keras.

## Dataset
The project utilizes the **PlantVillage Dataset** hosted on Kaggle. It includes color images of various crop leaves (such as Apple, Corn, Grape, Tomato, Potato, etc.) labeled with healthy conditions or specific bacterial/fungal diseases.
* **Dataset Link:** [Kaggle PlantVillage Dataset](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset)
* **Images Configuration:** All images are resized to $224 \times 224$ pixels and normalized to a range of `[0, 1]`.

## Model Architecture
The network features a sequential configuration structured as follows:
1. **Convolutional Layer**: 32 filters ($3 \times 3$), ReLU activation.
2. **Max Pooling Layer**: Pool size ($2 \times 2$).
3. **Convolutional Layer**: 64 filters ($3 \times 3$), ReLU activation.
4. **Max Pooling Layer**: Pool size ($2 \times 2$).
5. **Flatten Layer**: Flattens the multidimensional feature maps.
6. **Fully Connected (Dense) Layer**: 256 neurons, ReLU activation.
7. **Dropout Layer**: 30% dropout rate to mitigate overfitting.
8. **Output Layer**: 38 units with Softmax activation for categorical distribution.

## Training & Performance
* **Loss Function:** Categorical Crossentropy.
* **Optimizer:** Adam.
* **Batch Size:** 32.
* **Validation Split:** 20% of the dataset used for validation.
* **Early Stopping:** Monitored validation loss with a patience of 2 epochs. Training reached an optimal validation accuracy of **88.24%** by epoch 5.

## Quick Start & Setup

### 1. Prerequisites
Ensure you have Python 3.10+ installed. It is recommended to use a virtual environment.

### 2. Installation
Clone this repository and install the dependencies:
```bash
git clone [https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git)
cd YOUR_REPOSITORY_NAME
pip install -r requirements.txt