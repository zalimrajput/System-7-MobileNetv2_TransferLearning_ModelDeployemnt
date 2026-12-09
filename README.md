# Cats vs Dogs Image Classification Using Transfer Learning

## Project Overview

This project uses Transfer Learning to develop an image classification model that distinguishes between cats and dogs. A pretrained MobileNetV2 model, originally trained on ImageNet, is used as the feature extractor. Its original classification head is replaced with a custom classification layer for binary classification.

## Dataset

- Dataset: TensorFlow Datasets – Cats vs Dogs
- Total usable images: 23,262
- Training: 70% (16,283 images)
- Validation: 15% (3,490 images)
- Testing: 15% (3,489 images)
- Classes: Cat and Dog

## Data Augmentation

Training images are augmented using:
- Gaussian blur
- Pixelation
- Random brightness
- Random contrast

These techniques help the model learn from images with different visual conditions.

## Model Architecture

- Pretrained model: MobileNetV2
- Input size: 224 × 224 × 3
- Feature extraction using frozen pretrained layers
- Global Average Pooling
- Dropout (0.2)
- Dense output layer with sigmoid activation

## Training Configuration

- Epochs: 5
- Batch size: 32
- Optimizer: Adam
- Learning rate: 0.001
- Loss function: Binary Crossentropy

## Results

| Evaluation | Accuracy |
|---|---:|
| Validation | 98.85% |
| Clean test images | 98.82% |
| Blurry test images | 97.94% |
| Pixelated test images | 89.40% |

## Conclusion

The MobileNetV2 transfer learning model achieved 98.82% accuracy on clean test images. It also demonstrated strong performance on blurry images, achieving 97.94% accuracy. Performance on pixelated images was lower at 89.40%, indicating that loss of image details makes classification more challenging.

The trained model was successfully saved as `cats_dogs_mobilenetv2_augmented.keras` and can be used to classify new cat and dog images.
