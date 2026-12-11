# Pothole Detection and Severity Classification Using YOLOv8

An AI-based pothole detection system developed using **YOLOv8** to detect potholes in road images, estimate their severity, count detected potholes, and compare the performance of different YOLOv8 model variants.

## Project Overview

Road potholes are a major concern for road safety, vehicle maintenance, and transportation infrastructure. Manual road inspection is time-consuming and difficult to scale.

This project uses deep learning and computer vision to automate pothole detection using three YOLOv8 variants:

- YOLOv8n (Nano)
- YOLOv8s (Small)
- YOLOv8m (Medium)

The notebook covers model training, validation, detection, severity estimation, and comparative performance evaluation.

## Features

- Pothole detection using YOLOv8 object detection models.
- Comparison of YOLOv8n, YOLOv8s, and YOLOv8m.
- Automatic pothole counting.
- Severity classification into Low, Medium, and High.
- Confidence score generation for detected potholes.
- Bounding-box annotation of detected potholes.
- Color-coded severity visualization.
- Automatic saving of annotated output images.
- Model performance evaluation using Precision, Recall, mAP, and inference time.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| YOLOv8 | Object detection |
| Ultralytics | YOLOv8 implementation and training |
| OpenCV | Image processing and annotation |
| Roboflow | Dataset preparation and annotation |
| Google Colab | Model training and execution |
| Google Drive | Dataset and model storage |

## Dataset

**Dataset:** Pothole Detection v2 – Roboflow Universe

| Dataset Split | Number of Images |
|---|---:|
| Training | 1,037 |
| Validation | 296 |
| Testing | 149 |
| **Total** | **1,482** |

- Number of classes: 1
- Class name: Pothole
- Validation instances: 988

The dataset contains annotated road images used to train and evaluate the object detection models.

## Model Training Configuration

| Parameter | Configuration |
|---|---|
| Models | YOLOv8n, YOLOv8s, YOLOv8m |
| Epochs | 100 |
| Image Size | 640 × 640 |
| Framework | Ultralytics YOLOv8 |
| Environment | Google Colab |
| Task | Object Detection |

The models are initialized using pretrained YOLOv8 weights and fine-tuned on the pothole dataset using transfer learning.

## Model Performance

The following table presents the experimental results obtained from the three trained models.

| Evaluation Metric | YOLOv8n | YOLOv8s | YOLOv8m |
|---|---:|---:|---:|
| Precision | 87.03% | 87.10% | **88.47%** |
| Recall | 83.40% | **83.50%** | 82.69% |
| mAP@0.5 | 89.52% | 89.49% | **90.34%** |
| mAP@0.5:0.95 | 56.53% | **57.97%** | 57.50% |
| Inference Time | 207.31 ms | 600.19 ms | 1470.36 ms |

### Performance Analysis

- **YOLOv8n:** Fastest among the three models, making it suitable when computational efficiency is important.
- **YOLOv8s:** Provides a balanced performance across detection metrics and model speed.
- **YOLOv8m:** Achieves the highest Precision and mAP@0.5 among the evaluated models.

The results demonstrate the trade-off between detection performance and computational speed.

*Note: Inference time is dependent on the execution hardware and testing configuration.*

## Severity Classification

The system estimates pothole severity using the area of the detected bounding box.

Bounding-box area is calculated as:

```python
width = x2 - x1
height = y2 - y1
area = width * height
```

The classification thresholds used in the implementation are:

| Bounding Box Area | Severity | Display Color |
|---|---|---|
| Less than 5,000 pixels² | Low | Green |
| 5,000 to less than 15,000 pixels² | Medium | Yellow |
| 15,000 pixels² or above | High | Red |

**Important:** This is a heuristic size-based severity estimation. It does not directly measure the physical depth or actual road damage severity.

## Detection Configuration

The detection implementation uses:

```python
results = model(
    image_path,
    conf=0.6,
    iou=0.4
)
```

- `conf=0.6`: Filters predictions below the 60% confidence threshold.
- `iou=0.4`: Sets the IoU threshold used during Non-Maximum Suppression (NMS) to remove overlapping duplicate detections.

## Project Workflow

```text
Roboflow Dataset
       |
       v
Dataset Preparation
       |
       v
data.yaml Configuration
       |
       v
Initialize Pretrained YOLOv8 Models
       |
       v
Model Training
       |
       v
Model Validation
       |
       v
Save Best Model Weights
       |
       v
Performance Evaluation
       |
       v
Upload Road Image
       |
       v
Pothole Detection
       |
       v
Severity Classification
       |
       v
Pothole Counting
       |
       v
Annotated Output Generation
       |
       v
YOLOv8 Model Comparison
```

## How to Run the Notebook

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

### 2. Open Google Colab

Upload or open `Pothole_Detection_YOLOv8.ipynb` in Google Colab.

### 3. Install Required Libraries

```python
!pip install ultralytics opencv-python
```

### 4. Prepare the Dataset

Download or export the Roboflow Pothole Detection v2 dataset in YOLO format.

Make sure the dataset contains the training, validation, and testing image and label folders, along with the `data.yaml` configuration file.

### 5. Configure Google Drive

Mount Google Drive in Colab if your dataset and trained model weights are stored there.

```python
from google.colab import drive
drive.mount('/content/drive')
```

Update dataset and model paths according to your Google Drive directory structure.

### 6. Train the Models

Run the notebook cells to train YOLOv8n, YOLOv8s, and YOLOv8m using the configured dataset and training parameters.

### 7. Perform Detection

Load the trained `best.pt` weights, upload a road image, and execute the detection cells.

The notebook generates annotated images and displays model-wise pothole counts and severity classifications.

## Expected Output

For each uploaded road image, the system generates:

- Detected potholes with bounding boxes.
- Confidence scores.
- Severity labels (Low, Medium, High).
- Total pothole count.
- Severity-wise pothole counts.
- Annotated output images for all three YOLOv8 models.
- Final model-wise comparison table.

## Repository Structure

```text
Pothole-Detection-YOLOv8/
│
├── Pothole_Detection_YOLOv8.ipynb
├── README.md
│
├── results/
│   ├── yolov8n/
│   ├── yolov8s/
│   └── yolov8m/
│
└── requirements.txt
```

*The results folders and requirements file are optional repository additions.*

## Future Enhancements

- GPS-based pothole location tracking.
- Real-time pothole detection using video streams.
- Integration with a centralized road maintenance database.
- Improved severity estimation using depth information.
- Deployment through a mobile or web-based application.

## Project Objective

The primary objective is to develop an intelligent pothole detection framework that combines deep learning-based object detection with severity estimation and comparative model evaluation to support more efficient road inspection and maintenance.

## Author

**Amit Roy**

B.Tech – Information Technology

Techno International New Town

## Acknowledgements

- Ultralytics – YOLOv8
- Roboflow Universe – Pothole Detection Dataset
- OpenCV
- Google Colab

---

**If you find this project useful, consider giving the repository a star!**