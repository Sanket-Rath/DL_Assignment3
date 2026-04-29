🤖 Multi-Task YOLO Vision System

# Check it out at:
https://huggingface.co/spaces/Aystar/yolo-vision-system

# Overview
This repository implements a Multi-Task Computer Vision System using Ultralytics YOLOv8 Nano models for four distinct vision tasks. The project is built around custom Roboflow-style datasets and includes training, validation, inference, and a local web deployment.

## Objectives
- Train YOLOv8 Nano / task-specific Nano models for four vision tasks
- Use pretrained YOLOv8 weights for transfer learning
- Evaluate models with mAP, accuracy, and pose/keypoint metrics
- Deploy prediction services locally via Flask
- Provide a unified codebase covering object detection, classification, pose estimation, and OBB detection

## Project Tasks
Part A — Object Detection
- Model: `yolov8n.pt`
- Dataset: `datasets/detection`
- Task: vehicle / object detection using YOLOv8 detection format

Part B — Image Classification
- Model: `yolov8n-cls.pt`
- Dataset: `datasets/classification`
- Task: multi-class image classification on folder-structured images

Part C — Pose Estimation
- Model: `yolov8n-pose.pt`
- Dataset: `datasets/pose`
- Task: human / object pose estimation with keypoints

Part D — Oriented Bounding Box (OBB) Detection
- Model: `yolov8n-obb.pt`
- Dataset: `datasets/obb`
- Task: rotated bounding box detection for angled objects

## Technologies Used
- Python 3.12+
- PyTorch
- Ultralytics YOLOv8
- Flask
- Pillow
- Roboflow dataset format

## System Configuration
- Local hardware training and inference
- CPU or CUDA GPU automatically selected if available
- No external cloud training platforms required

## Training Pipeline
This project uses the following scripts for each task:
- `part_a_detection.py`
- `part_b_classification.py`
- `part_c_pose.py`
- `part_d_obb.py`

Each script trains a YOLOv8 Nano variant using its dataset, then runs validation and inference.

## Results Summary
Model outputs are saved under the `runs/` folder for each task, including training logs, best weights, and inference visuals.

| Part | Task | Model | Output Folder |
|------|------|-------|---------------|
| A | Object Detection | `yolov8n.pt` | `runs/detect/` |
| B | Classification | `yolov8n-cls.pt` | `runs/classify/` |
| C | Pose Estimation | `yolov8n-pose.pt` | `runs/pose/` |
| D | OBB Detection | `yolov8n-obb.pt` | `runs/obb/` |

> Note: Exact metrics depend on dataset quality and training conditions. Run the validation stage in each script to obtain per-task metrics.

## Project Structure
```
Assignment_3/
├── datasets/
│   ├── classification/
│   ├── detection/
│   ├── obb/
│   └── pose/
├── deployment/
│   ├── app.py
│   └── templates/
├── frontend/
│   └── src/
├── runs/
│   ├── detect/
│   ├── classify/
│   ├── pose/
│   └── obb/
├── part_a_detection.py
├── part_b_classification.py
├── part_c_pose.py
├── part_d_obb.py
├── run_all.py
├── pyproject.toml
└── README.md
```

## Setup & Installation
```bash
git clone <your-repo-url>
cd Assignment_3
python -m venv venv
venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

> If `requirements.txt` is not present, use `pyproject.toml` to install dependencies with your preferred Python package manager.

## Training
Run one task at a time:
```bash
python part_a_detection.py
python part_b_classification.py
python part_c_pose.py
python part_d_obb.py
```

Or run all tasks sequentially:
```bash
python run_all.py
```

## Inference
Each task script saves inference results into `runs/<task>_inference/`. To run all task inference in one command:
```bash
python run_all.py
```

## Deployment
Start the Flask web app locally:
```bash
cd deployment
python app.py
```
Open: `http://127.0.0.1:5000`

The Flask backend loads the best trained weights from `runs/` and serves image prediction for:
- detection
- classification
- pose
- obb

## Notes
- Make sure each model has been trained before using deployment.
- `deployment/app.py` expects best weights under `runs/<task>/weights/best.pt`.
- Adjust `MODEL_PATHS` in `deployment/app.py` if your run directories differ.

## Future Improvements
- Add a dedicated Streamlit or React front-end for unified task selection
- Add single-image and batch inference UIs
- Add Docker support for reproducible deployment
- Expand dataset coverage for stronger generalization

## Author
This project demonstrates a complete, local multi-task vision pipeline with YOLOv8 Nano models, covering detection, classification, pose estimation, and oriented bounding boxes.
