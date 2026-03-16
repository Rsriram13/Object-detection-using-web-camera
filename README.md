# Object-detection-using-web-camera

## Overview

This project implements a real-time object detection system using the YOLOv4 deep learning model integrated with OpenCV’s DNN module. The system captures video from a webcam and performs real-time inference to detect and classify objects based on the COCO dataset (80 classes).

The model processes each frame, identifies objects, and draws bounding boxes with class labels and confidence scores. To improve detection accuracy, Non-Maximum Suppression (NMS) is applied to remove overlapping bounding boxes.

This implementation demonstrates how deep learning models can be integrated into real-time computer vision applications using Python.

## Key Features

Real-time object detection from webcam input

YOLOv4 deep learning architecture for high detection accuracy

Detection of 80 object classes from the COCO dataset

Bounding box visualization with class labels and confidence scores

Non-Maximum Suppression (NMS) to eliminate duplicate detections

Visualization using Matplotlib for interactive display

Lightweight implementation using OpenCV’s DNN module

## Technology Stack
Component	Technology
Programming Language	Python
Computer Vision	OpenCV
Deep Learning Model	YOLOv4
Numerical Computation	NumPy
Visualization	Matplotlib
Dataset	COCO (Common Objects in Context)

## System Workflow

Model Initialization:

Load YOLOv4 configuration and pre-trained weights using OpenCV's DNN module.

Class Label Loading:

Import object class labels from the COCO dataset.

Video Capture:

Access the system webcam using OpenCV.

Frame Preprocessing:

Convert frames into blobs suitable for YOLOv4 input.

Model Inference:

Run forward propagation through the YOLO network.

Object Detection Processing:

Extract bounding boxes, class IDs, and confidence scores.

Non-Maximum Suppression:

Remove overlapping boxes to keep only the most confident detections.

Visualization:

Draw bounding boxes and labels on detected objects.

##Future Enhancements

Potential improvements for this project include:

GPU acceleration using CUDA

Integration with YOLOv5 / YOLOv8 for improved performance

FPS monitoring for performance analysis

Video recording of detection output

Deployment as a web-based application

Integration with edge devices such as Raspberry Pi


## Output

When the application is executed, the system activates the webcam and processes each frame in real time using the YOLOv4 object detection model. The detected objects are displayed with bounding boxes, class labels, and confidence scores.
