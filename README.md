# Animal and Human Detection System

## 1. Project Overview

The **Animal and Human Detection System** is a Computer Vision-based application designed to detect and classify humans and animals in images and video streams using two separate deep learning models.

The system consists of two independent stages:

1. **Object Detection Model:** Detects and localizes objects (humans and animals) within an image or video frame using bounding boxes.
2. **Classification Model:** Classifies each detected object into one of two categories: `Human` or `Animal`.

The application provides an automated video inference pipeline that monitors a designated directory (`test_videos/`), processes newly uploaded videos, and generates annotated output videos containing bounding boxes and classification labels.

### Key Features

- Human and animal detection using deep learning.
- Separate object detection and classification models.
- Custom dataset preparation and preprocessing.
- Model training and fine-tuning using Hugging Face.
- Training metrics visualization and experiment tracking using Weights & Biases (W&B).
- Automated video processing pipeline.
- Bounding box visualization with class labels and confidence scores.
- Support for multiple video formats.
- Automatic output generation.

---

## 2. Project Architecture

The system follows a two-stage object detection and classification architecture.

```text
                Input Image / Video
                        |
                        v
              Video Frame Extraction
                        |
                        v
             Object Detection Model
                        |
                        v
              Detected Bounding Boxes
                        |
                        v
              Crop Detected Objects
                        |
                        v
             Classification Model
                        |
               +--------+--------+
               |                 |
               v                 v
             Human             Animal
               |                 |
               +--------+--------+
                        |
                        v
             Annotated Video Output
                        |
                        v
                  outputs/
```

### Model 1: Object Detection

**Objective:** Identify and localize humans and animals in images and video frames.

Expected outputs:
- Bounding box coordinates (x1, y1, x2, y2).
- Detection confidence score.
- Detected object regions.

### Model 2: Binary Classification

**Objective:** Classify each detected object into one of the following categories:

| Class ID | Class Name |
|---|---|
| 0 | Human |
| 1 | Animal |

Expected outputs:
- Predicted class.
- Classification confidence score.

---

## 3. Dataset Selection

The project uses a dataset that contains human and animal annotations and is independent of COCO and ImageNet.

### Dataset Selection Criteria

The dataset is selected based on:

- Availability of human and animal images.
- Bounding box annotation quality.
- Diversity of animal species.
- Variations in lighting, background, scale, and viewpoints.
- Suitability for object detection and binary classification.
- Availability for research and model training.

### Candidate Datasets

Potential datasets include:

| Dataset | Purpose |
|---|---|
| Open Images Dataset | Human and animal object detection |
| AnimalWeb | Animal image classification and recognition |
| Custom Dataset | Task-specific human and animal detection |

**Selected Dataset:** To be finalized based on annotation availability and suitability.

### Dataset Preprocessing

The dataset will be prepared separately for both models.

**For Object Detection:**
- Load images and bounding box annotations.
- Filter relevant human and animal categories.
- Convert annotations into the selected model's required format.
- Remove invalid or duplicate annotations.
- Resize and normalize images.
- Split data into training, validation, and testing sets.

**For Classification:**
- Extract object crops using ground-truth bounding boxes.
- Assign binary labels: Human or Animal.
- Resize images to the classifier's input dimensions.
- Apply data augmentation.
- Normalize image tensors.
- Split the cropped dataset into training, validation, and testing sets.

### Dataset Split

| Dataset | Percentage |
|---|---:|
| Training | 70% |
| Validation | 20% |
| Testing | 10% |

*The final split will be adjusted according to dataset size and class distribution.*

---

## 4. Model Selection

Two separate models will be selected from Hugging Face for the proposed architecture.

### 4.1 Object Detection Model

**Candidate Architecture:** DETR / YOLO / Faster R-CNN

Purpose:
- Detect humans and animals.
- Generate bounding boxes.
- Predict detection confidence scores.
- Support fine-tuning on the selected dataset.

Selection considerations:
- Detection accuracy.
- Inference speed.
- Ease of fine-tuning.
- Model size and computational requirements.
- Compatibility with the Hugging Face Transformers ecosystem.

**Selected Model:** To be finalized.

### 4.2 Classification Model

**Candidate Architecture:** ResNet / EfficientNet / Vision Transformer (ViT)

Purpose:
- Receive cropped object images from the detection model.
- Classify each crop as Human or Animal.
- Generate class probabilities and confidence scores.

Selection considerations:
- Classification accuracy.
- Computational efficiency.
- Transfer learning support.
- Model complexity.
- Generalization across different animal species and human appearances.

**Selected Model:** To be finalized.

---

## 5. Model Training

Both models will be trained independently using the prepared dataset.

### Object Detection Training

Training workflow:
1. Load the detection dataset.
2. Initialize the pretrained detection model.
3. Configure the detection classes.
4. Prepare image and bounding box annotations.
5. Fine-tune the model.
6. Evaluate on the validation dataset.
7. Log training and validation metrics.
8. Save the best-performing model.

**Evaluation Metrics:**
- Training Loss.
- Validation Loss.
- Precision.
- Recall.
- mAP@0.5.
- mAP@0.5:0.95.

### Classification Training

Training workflow:
1. Load the cropped object dataset.
2. Initialize the pretrained classification model.
3. Configure the two output classes.
4. Apply image preprocessing and augmentation.
5. Fine-tune the classification model.
6. Evaluate on the validation dataset.
7. Log training and validation metrics.
8. Save the best-performing model.

**Evaluation Metrics:**
- Training Loss.
- Validation Loss.
- Accuracy.
- Precision.
- Recall.
- F1-Score.
- Confusion Matrix.

### Experiment Tracking

Training experiments will be tracked using **Weights & Biases (W&B)**.

Metrics to be logged:

| Detection Model | Classification Model |
|---|---|
| Training Loss | Training Loss |
| Validation Loss | Validation Loss |
| Precision | Accuracy |
| Recall | Precision |
| mAP@0.5 | Recall |
| mAP@0.5:0.95 | F1-Score |

W&B will help monitor training progress, compare experiments, and identify the best model checkpoints.

---

## 6. Project Directory Structure

```text
animal-human-detection/
│
├── datasets/
│   ├── detection/
│   │   ├── images/
│   │   └── annotations/
│   │
│   └── classification/
│       ├── train/
│       │   ├── human/
│       │   └── animal/
│       │
│       ├── val/
│       │   ├── human/
│       │   └── animal/
│       │
│       └── test/
│           ├── human/
│           └── animal/
│
├── models/
│   ├── detection_model/
│   └── classification_model/
│
├── test_videos/
│   └── sample_video.mp4
│
├── outputs/
│   └── annotated_video.mp4
│
├── logs/
│
├── animal_human_detection.py
│
├── requirements.txt
│
└── README.md
```

---

## 7. Inference Pipeline

The application provides an automated video inference pipeline.

### How It Works

1. The application monitors the `test_videos/` directory.
2. When a new video is uploaded, the application detects the new file.
3. The video is opened and frames are extracted.
4. Each frame is passed to the object detection model.
5. The detection model identifies humans and animals and generates bounding boxes.
6. Detected regions are cropped from the original frame.
7. Each crop is passed to the classification model.
8. The classification model predicts Human or Animal.
9. Bounding boxes, predicted labels, and confidence scores are drawn on the original frame.
10. Processed frames are combined into an output video.
11. The annotated video is saved in the `outputs/` directory.

### Expected Output

The output video will contain:

- Bounding boxes around detected objects.
- Human or Animal labels.
- Detection confidence scores.
- Classification confidence scores.

---

## 8. Installation and Setup

### Prerequisites

- Python 3.9+
- pip
- Git
- CUDA-enabled GPU (recommended, but not mandatory)
- Weights & Biases account

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd animal-human-detection
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux/macOS:**
```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Weights & Biases

```bash
wandb login
```

Authenticate using your W&B API key.

---

## 9. Running the Application

### Step 1: Prepare Trained Models

Ensure the trained detection and classification models are available in:

```text
models/
```

### Step 2: Upload a Video

Place any supported video file inside:

```text
test_videos/
```

Example:

```text
test_videos/
    sample_video.mp4
```

### Step 3: Start the Inference Pipeline

```bash
python animal_human_detection.py
```

The application will monitor the directory and automatically process newly uploaded videos.

### Step 4: View Results

After processing, the annotated video will be available in:

```text
outputs/
```

Example:

```text
outputs/
    sample_video_annotated.mp4
```

---

## 10. Challenges and Limitations

Potential challenges during development include:

1. **Dataset Imbalance:** Unequal numbers of human and animal samples may affect model performance.
2. **Occlusion:** Partially visible humans and animals may be difficult to detect.
3. **Small Objects:** Objects appearing at a distance may be missed.
4. **Lighting Variations:** Low-light and overexposed conditions may reduce detection accuracy.
5. **Similar Visual Features:** Different animal species and human appearances may introduce classification challenges.
6. **Inference Speed:** Running two separate models can increase processing latency.
7. **False Positives:** Background objects may sometimes be incorrectly detected.
8. **Domain Generalization:** Performance may decrease on environments not represented in the training dataset.

---

## 11. Potential Improvements

Future improvements may include:

- Expanding the dataset with more animal species and diverse human appearances.
- Applying advanced augmentation techniques.
- Experimenting with different detection architectures.
- Using knowledge distillation for lightweight models.
- Applying model quantization for faster inference.
- Optimizing video frame processing.
- Implementing object tracking to maintain consistent IDs across frames.
- Adding real-time webcam and CCTV stream support.
- Implementing confidence threshold optimization.
- Deploying the application using Docker.
- Building a web-based interface for video uploads and result visualization.

---

## 12. Deliverables

The project submission will include:

| Deliverable | Description |
|---|---|
| `animal_human_detection.py` | Main Python script with documented implementation steps |
| `models/` | Trained object detection and classification models |
| `datasets/` | Dataset storage and preprocessing structure |
| `test_videos/` | Directory for uploading test videos |
| `outputs/` | Generated annotated videos |
| `requirements.txt` | Project dependencies |
| `README.md` | Project documentation |
| Sample Output Video | Demonstration of the complete inference pipeline |
| W&B Dashboard | Training metrics and experiment tracking |

---

## 13. Conclusion

This project demonstrates an end-to-end Computer Vision pipeline combining object detection and image classification to identify humans and animals in video streams.

By separating localization and classification into two independent models, the architecture provides flexibility for experimentation, model comparison, and future improvements.

The final objective is to develop a robust, automated, and user-friendly application that can process uploaded videos and generate annotated results without requiring manual intervention.

**Technologies:**
- Python
- PyTorch
- Hugging Face Transformers
- OpenCV
- Weights & Biases
- NumPy
- Torchvision

**Project Status:** In Development
