# Nike vs Adidas Shoe Classification Using MobileNetV2

## Project Overview
This project focuses on classifying shoe images into two categories: Nike and Adidas using Deep Learning and Transfer Learning.

The project uses the MobileNetV2 pre-trained convolutional neural network (CNN) architecture to extract image features and classify shoe images accurately.

## Technologies Used
- Python
- TensorFlow
- Keras
- MobileNetV2
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Dataset
The dataset contains images of Nike and Adidas shoes divided into training, validation, and testing sets.

Image preprocessing and data augmentation techniques are applied to improve model generalization.

## Model Architecture
- MobileNetV2 Transfer Learning
- Image resizing to 160 × 160 pixels
- Image preprocessing
- Data augmentation
- Fine-tuning of pre-trained layers
- Fully connected classification layer
- Binary classification using Softmax

## Project Workflow
1. Dataset preparation and organization
2. Image preprocessing
3. Data augmentation
4. Loading the MobileNetV2 pre-trained model
5. Transfer learning
6. Model fine-tuning
7. Model evaluation
8. Confusion matrix and classification report
9. Grad-CAM visualization
10. Model saving and reloading

## Model Performance
Final model accuracy: 84.21%

The model was evaluated using a separate test dataset.

## Explainable AI
Grad-CAM (Gradient-weighted Class Activation Mapping) was implemented to visualize important image regions influencing the model's predictions.

## Project Structure
```text
Nike-Adidas-Shoe-Classification/
│
├── Nike_Adidas_Classification.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run
1. Download or clone this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Upload or connect the required dataset.
4. Run the notebook cells sequentially.

## Conclusion
This project demonstrates the application of Transfer Learning using MobileNetV2 for image classification, along with model fine-tuning and Grad-CAM-based explainability.