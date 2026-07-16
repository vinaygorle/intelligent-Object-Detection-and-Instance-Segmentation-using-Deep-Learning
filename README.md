# Intelligent Object Detection and Instance Segmentation using Deep Learning

## Project Overview

This project implements and evaluates state-of-the-art deep learning models for object detection and instance segmentation using Facebook AI's Detectron2 framework. The objective is to compare the performance of multiple pretrained models on a custom COCO-format dataset containing four object categories: Person, Car, Dog, and Cake.

The project demonstrates the complete computer vision workflow, including dataset analysis, visualization, model configuration, inference, and comparative evaluation.

---

## Features

- Custom COCO dataset support
- Object detection and instance segmentation
- Dataset visualization and annotation analysis
- Bounding box statistics and class distribution analysis
- Performance comparison of multiple deep learning models
- Prediction visualization on unseen test images

---

## Models Used

- Mask R-CNN
- Faster R-CNN
- RetinaNet

All models are implemented using the Detectron2 framework with pretrained weights.

---

## Technologies Used

- Python
- PyTorch
- Detectron2
- OpenCV
- NumPy
- Matplotlib
- Google Colab
- COCO Dataset Format

---

## Dataset

The project uses a custom dataset in COCO JSON format consisting of the following object classes:

- Person
- Car
- Dog
- Cake

The dataset includes:

- Training Images
- COCO Annotation File
- Test Images

---

## Project Workflow

1. Install Detectron2 and required libraries
2. Load dataset and annotations
3. Analyze class distribution
4. Visualize annotated images
5. Configure pretrained models
6. Perform object detection inference
7. Filter predictions for target classes
8. Compare model outputs
9. Visualize prediction results

---

## Results

The project successfully compares the detection capabilities of Mask R-CNN, Faster R-CNN, and RetinaNet on a custom dataset. The generated visualizations and prediction outputs help evaluate each model's strengths in detecting and segmenting multiple object categories.

---

## Learning Outcomes

- Deep Learning for Computer Vision
- Object Detection
- Instance Segmentation
- Detectron2 Framework
- Transfer Learning
- COCO Dataset Handling
- Image Processing
- Model Evaluation and Visualization

---

## Future Enhancements

- Train models on a larger custom dataset
- Evaluate using mAP, Precision, Recall, and F1-score
- Hyperparameter optimization
- Real-time object detection using webcam or video streams
- Deploy the model as a web application using Flask or Streamlit

---

## Author

**Gorle Venkata Vinay Prem Chand**

MSc Data Science | Python | Machine Learning | Computer Vision | Data Analytics
