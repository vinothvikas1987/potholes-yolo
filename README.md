# Pothole & Road Distress Detection

YOLOv8s model for detecting 5 types of road surface distress from drone and dashcam imagery.

![Label Distribution](./assets/labels.jpg)

## Model Performance

| Class | mAP50 | Precision | Recall |
|-------|-------|-----------|--------|
| Longitudinal Crack | 0.571 | 0.618 | 0.537 |
| Transverse Crack | 0.562 | 0.631 | 0.521 |
| Alligator Crack | 0.671 | 0.663 | 0.639 |
| Pothole | **0.782** | **0.706** | **0.740** |
| Other | 0.494 | 0.628 | 0.451 |
| **Overall** | **0.629** | **0.662** | **0.583** |

## Classes

```
0: Longitudinal Crack    1: Transverse Crack
2: Alligator Crack       3: Pothole
4: Other (manholes, patches, markings)
```

## Usage

```python
from ultralytics import YOLO

model = YOLO("best.pt")
results = model.predict("image.jpg", conf=0.25, save=True)
```

```bash
yolo predict model=best.pt source=video.mp4 conf=0.25
```

## Files

| File | Description |
|------|-------------|
| `best.pt` | YOLOv8s PyTorch weights (67 MB) |
| `best.onnx` | ONNX export (45 MB) |
| `best.torchscript` | TorchScript export (45 MB) |
| `inference.py` | Quick inference script |
| `data.yaml` | Class definitions |

## Limitations

- Trained on daytime, fair-weather data only
- Weak on thin hairline cracks vs distinct potholes
- "Other" class is unreliable — best ignored for production use

## Hugging Face

Model also available on HF: https://huggingface.co/vinothvikas1987/pothole-detection-yolov8

## License

Apache 2.0
