Intel Image Classification Project using ResNet50
This repository contains a Jupyter notebook that demonstrates how to build and train a deep learning model for image classification using the "Intel Image Classification" dataset.

Project Overview
This project aims to classify landscape images into six categories: Buildings, Forest, Glacier, Mountain, Sea, and Street. The model uses a convolutional neural network (CNN) architecture based on the pre-trained ResNet50 model.

Prerequisites
To run this notebook, you will need to install the following libraries:

TensorFlow & Keras: For building and training the model.

Numpy & Pandas: For data manipulation.

Matplotlib & Seaborn: For data visualization.

OpenCV (cv2): For image processing.

Scikit-learn (sklearn): For classification reports.

Kagglehub: For downloading the dataset.

Dataset
The project uses the "Intel Image Classification" dataset available on Kaggle. This dataset is automatically downloaded using kagglehub.dataset_download. The dataset contains landscape images divided into six categories.

Model Architecture
The model is built on the ResNet50 model pre-trained on the ImageNet dataset. ResNet50 is used as a base model, and additional layers are added on top to fine-tune the model for this specific image classification task. The final model consists of:

ResNet50 model (base).

A GlobalAveragePooling2D layer.

Fully connected (Dense) layers with Dropout layers to reduce overfitting.

ImageDataGenerator is used for data generation and augmentation.

Training
The model is trained using the Adam optimizer. This model uses several callbacks to enhance the training process:

EarlyStopping: To stop training early if validation performance does not improve after a certain number of epochs.

ReduceLROnPlateau: To reduce the learning rate when validation performance plateaus.

ModelCheckpoint: To save the best model during training.
