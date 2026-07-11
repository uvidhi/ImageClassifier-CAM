# Image Classification with Grad-CAM Explainability

## Overview

This project demonstrates an **Image Classification** system using the **MobileNetV2** deep learning model with **Grad-CAM (Gradient-weighted Class Activation Mapping)** for visual explainability. The model classifies an input image using pre-trained ImageNet weights and generates a heatmap highlighting the regions that most influenced its prediction.

By combining image classification with Explainable AI (XAI), this project helps users understand how deep learning models make decisions instead of treating them as black boxes.

---

## Features

- Classifies images using the pre-trained MobileNetV2 model
- Generates visual explanations using Grad-CAM
- Highlights important regions contributing to predictions
- Displays the original image alongside the Grad-CAM heatmap
- Predicts ImageNet class labels with confidence
- Easy-to-use implementation in Google Colab

---

## Technologies Used

- Python
- TensorFlow
- Keras
- MobileNetV2
- OpenCV
- NumPy
- Matplotlib
- Google Colab

---

## Project Workflow

1. Load the pre-trained MobileNetV2 model.
2. Upload an input image.
3. Preprocess the image for prediction.
4. Classify the image using the trained model.
5. Compute Grad-CAM heatmap using feature maps and gradients.
6. Overlay the heatmap on the original image.
7. Display the predicted class and visualization.

---

## Project Structure

```
Image-Classification-GradCAM/
│
├── Image_Classification_GradCAM.ipynb
├── sample_images/
├── output/
├── README.md
```

---

## Sample Output

**Input:** Uploaded Image

**Predicted Class:**
```
Persian_cat
```

**Output:**
- Original Image
- Grad-CAM Heatmap highlighting the regions responsible for the prediction

---

## Applications

- Medical Image Diagnosis
- Wildlife Species Classification
- Autonomous Vehicles
- Object Detection Research
- Explainable Artificial Intelligence (XAI)
- Computer Vision Applications

---

## Key Learning Outcomes

- Transfer Learning with MobileNetV2
- Convolutional Neural Networks (CNNs)
- Image Classification
- Explainable AI (Grad-CAM)
- Deep Learning using TensorFlow
- Image Processing with OpenCV

---

## Future Enhancements

- Support batch image classification
- Fine-tune the model on custom datasets
- Add confidence score visualization
- Implement Grad-CAM++ for improved explainability
- Deploy the application using Streamlit or Flask

---

## Author

**Vidhi Upadhyay**

Data Science Enthusiast | Python Developer | Machine Learning | Deep Learning | Computer Vision
