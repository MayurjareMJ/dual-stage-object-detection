Animal and Human Detection Model
Task Description
Candidates must develop a system that detects and classifies animals and humans in images or
videos using two distinct models:
1. Object Detection Model: To identify and localize humans and animals in an image or
video frame.
2. Classification Model: To classify detected objects as either "human" or "animal."
The system should be trained on a dataset of the candidate's choice (excluding COCO, ImageNet,
etc.), and training metrics (e.g., loss, accuracy, mAP) must be logged using wandb or a similar
tool. For testing, candidates must provide a script that automatically processes any video uploaded
to a designated directory (./test_videos/) and outputs the results (e.g., annotated video with
bounding boxes and labels).
Requirements  Dataset:

o Select a dataset (e.g., Open Images, AnimalWeb, or a custom dataset) that is not
COCO, ImageNet, or similar widely-used datasets.
o Justify the choice based on availability, annotation quality, and relevance to the
task.
o Preprocess the dataset for both detection (e.g., bounding box annotations) and
classification (e.g., human/animal labels).  Models:
o Option 1 : Create your own custom CNN or any other Neural Network
o Option 2 :  Use two models from Hugging Face:  Detection Model: E.g., DETR, YOLO, or Faster R-CNN for
detecting humans and animals.  Classification Model: E.g., ResNet, EfficientNet, or ViT for
classifying detected objects as human or animal.

o Provide a clear explanation of why each model was chosen, considering factors like
performance, ease of fine-tuning, and suitability for the task.  Training:
o Train both models on the chosen dataset.
o Log training metrics (e.g., loss, accuracy for classification, mAP for detection)
using wandb or a similar tool.
o Save the trained models for inference.  Inference Pipeline:
o Implement a script that monitors a directory (./test_videos/) for new video files.
o Automatically process any uploaded video to detect and classify humans and
animals, outputting results (e.g., an annotated video) to an outputs/ directory.
o Ensure the pipeline is user-friendly: the interviewer should only need to upload a
video to the directory to test the model.

 Deliverables:
o A Python script (animal_human_detection.py) containing:  Commented sections with step-by-step instructions (no actual code, only
comments describing each step).  Explanation of dataset and model choices.  Discussion of challenges faced and potential improvements.
o Saved models in a models/ directory.
o A sample output video demonstrating the inference pipeline.
o A directory structure as follows:
o project/
o ├── datasets/ # Dataset storage
o ├── models/ # Saved models
o ├── test_videos/ # Upload test videos here
o ├── outputs/ # Output results (e.g., annotated videos)
o └── animal_human_detection.py # Python script with comments

Candidate Instructions
1. Dataset Selection:
o Choose a suitable dataset and justify your choice in the script.
o Ensure the dataset includes annotations for both detection (bounding boxes) and
classification (human/animal labels).

2. Model Selection:
o Select two models from Hugging Face (one for detection, one for classification).
o Explain the logic behind your choices, including architectural advantages and
suitability for the task.

3. Training:
o Preprocess the dataset for both models.
o Train the detection and classification models, logging metrics to wandb.
o Save the trained models.
4. Inference:
o Implement a script to monitor the test_videos/ directory and process new videos.
o Output annotated videos with bounding boxes and classification labels to the
outputs/ directory.

5. Documentation:
o In the Python script, provide commented sections describing each step (e.g., dataset
loading, preprocessing, training, inference).
o Include a section explaining your dataset and model choices.
o Discuss any challenges encountered and suggest potential improvements.

Evaluation Criteria  Technical Competence:

o Correct implementation of dataset preprocessing, model training, and inference
pipeline.

o Appropriate use of Hugging Face models and wandb for logging.  Code Organization:
o Clear, well-commented steps in the script.
o Logical directory structure and user-friendly inference pipeline.

 Decision-Making:
o Sound justification for dataset and model choices.
o Ability to address challenges and propose improvements.  Output Quality:
o Accurate detection and classification in the sample output video.
o Robustness of the inference pipeline (e.g., handles various video formats).
Submission  Submit the Python script, saved models, and a sample output video.  Provide instructions for testing the inference pipeline (e.g., how to upload a video and view
results).  Ensure the script includes all required explanations and comments.
