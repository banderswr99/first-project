AI-Based Afforestation Detection System

Overview

This project uses Artificial Intelligence to support afforestation analysis through a two-stage pipeline.

The system first classifies images into:

* Afforested
* Non-Afforested

Images classified as Non-Afforested are then passed to a YOLO object detection model, which identifies barren and non-afforested land areas suitable for afforestation.

Project Workflow

Stage 1: Image Classification

A classification model is used to determine whether an area is:

* Afforested
* Non-Afforested

Classification Model Accuracy: 99%

Stage 2: Land Detection using YOLO

Images classified as Non-Afforested are processed by a YOLO model to detect barren land regions that may be suitable for future afforestation projects.

Although the YOLO model is not as accurate as the classification model, it provides useful detection results and supports the overall decision-making process.

Technologies Used

* Python
* Google Colab
* YOLO
* Gradio
* OpenCV
* NumPy
* PyTorch

Features

* Automated afforestation assessment
* High-accuracy image classification
* Detection of barren land areas
* User-friendly interface using Gradio
* AI-assisted environmental analysis

Future Improvements

* Improve YOLO detection accuracy
* Expand the training dataset
* Support satellite imagery
* Deploy the system as a web application

Author

Bander Bader
