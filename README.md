
# Skylark Drones - GCP Marker Detection and Classification

## Overview

This project addresses the Skylark Drones assignment of detecting Ground Control Point (GCP) markers in aerial imagery. The objective is to:

1. Predict the pixel coordinates (x, y) of the center of a GCP marker.
2. Classify the marker shape into one of the following categories:

   * Cross
   * Square
   * L-Shape

## Dataset

The dataset consists of aerial drone images along with annotations containing:

* Marker center coordinates (x, y)
* Marker shape labels
* High-resolution RGB imagery

During exploratory analysis, a small number of samples with missing shape annotations were identified and removed from training.

### Dataset Statistics

* Total annotated images: 1000
* Valid training samples: 996
* Classes:

  * Cross
  * Square
  * L-Shape

## Approach

### Data Preparation

The provided annotations contain only center coordinates. Since YOLO requires bounding boxes, synthetic bounding boxes were generated around each annotated center point.

Steps performed:

1. Loaded and validated annotation JSON.
2. Removed samples with missing shape labels.
3. Converted center points into fixed-size bounding boxes.
4. Generated YOLO-format labels.
5. Created train and validation datasets.

### Model

* Framework: Ultralytics YOLOv8
* Model: YOLOv8n
* Task: Object Detection + Shape Classification

### Training Configuration

* Image Size: 640 × 640
* Epochs: 15
* Batch Size: 16
* Optimizer: AdamW
* Classes: 3

## Inference

The trained model predicts:

* Bounding box around GCP marker
* Marker class
* Marker center coordinates computed from the predicted bounding box

Predictions are exported in JSON format.

## Output Format

```json
{
  "image_name.jpg": {
    "mark": {
      "x": 1234.56,
      "y": 789.12
    },
    "verified_shape": "Cross"
  }
}
```

## Files

* `best.pt` – Trained model weights
* `predictions.json` – Predictions generated on test dataset
* `dataset.yaml` – YOLO dataset configuration
* `notebook.ipynb` – Training and inference notebook

## Challenges

* Small target size relative to image dimensions
* Missing annotations in a few samples
* Runtime and GPU limitations during experimentation

## Future Improvements

* Keypoint regression for more accurate center localization
* Multi-stage detection and refinement pipeline
* Higher-capacity YOLO models
* Data augmentation focused on small-object detection

## Author

Kushwant Beesu
