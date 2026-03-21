# 🎯 Real-Time Object Detection System

A high-performance, production-ready real-time object detection application powered by **YOLOv8** and **OpenCV**. This project demonstrates advanced computer vision capabilities with live video processing, achieving real-time inference on standard hardware.

---

## ✨ Key Features

- **Real-Time Processing**: Process video streams at optimal frame rates with minimal latency
- **State-of-the-Art Detection**: Leverages YOLOv8 nano model for fast, accurate object detection
- **Live Webcam Integration**: Seamless integration with webcam input for immediate results
- **Annotated Output**: Visual annotations with bounding boxes and confidence scores
- **Lightweight Model**: Optimized nano model for deployment on edge devices
- **Easy-to-Use Interface**: Simple, clean codebase with clear implementation patterns

---

## 🛠️ Technology Stack

| Component | Technology |
|-----------|-----------|
| **Object Detection Model** | YOLOv8 (Nano) |
| **Computer Vision** | OpenCV 4.x |
| **ML Framework** | Ultralytics YOLOv8 |
| **Language** | Python 3.7+ |
| **Environment** | Jupyter Notebook |

---

## 📋 Prerequisites

Before running this project, ensure you have:

- Python 3.7 or higher
- Webcam/camera connected to your device
- pip package manager
- Jupyter Notebook or Jupyter Lab (recommended)

---

## 🚀 Installation

### 1. Clone the Repository
```bash
git clone https://github.com/rajpurohitmohit/object-detector.git
cd object-detector
```

### 2. Create Virtual Environment (Recommended)
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

Or install manually:
```bash
pip install ultralytics opencv-python jupyter
```

### 4. Download Pre-trained Model
The YOLOv8 nano model (`yolov8n.pt`) will be automatically downloaded on first run. If you prefer to download it manually:
```bash
from ultralytics import YOLO
model = YOLO("yolov8n.pt")
```

---

## 📖 Usage

### Option 1: Jupyter Notebook (Recommended for Development)
```bash
jupyter notebook main.ipynb
```
Then run each cell sequentially to start the real-time detection.

### Option 2: Python Script
```bash
python main.py
```

### Controls
- **ESC Key**: Exit the application and release camera resources

---

## 💡 How It Works

```
┌──────────────────────────────────────────────────────────┐
│                    Object Detection Pipeline             │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  📹 Webcam Input                                         │
│       ↓                                                  │
│  🔄 Frame Preprocessing                                 │
│       ↓                                                  │
│  🧠 YOLOv8 Inference                                    │
│       ↓                                                  │
│  📊 Object Detection & Classification                    │
│       ↓                                                  │
│  🎨 Annotation Rendering                                │
│       ↓                                                  │
│  📺 Real-Time Display                                   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Step-by-Step Breakdown

1. **Model Loading**: Initialize YOLOv8 nano model with pre-trained weights
2. **Video Capture**: Establish connection with default webcam (index 0)
3. **Frame Processing**: Capture frames and apply mirror transformation for intuitive display
4. **Inference**: Run YOLOv8 detection on each frame with optimized parameters
5. **Visualization**: Annotate detections with bounding boxes and confidence scores
6. **Display**: Show annotated frames in real-time window
7. **Cleanup**: Properly release camera resources and close windows

---

## 📊 Project Structure

```
object-detector/
├── main.ipynb              # Primary Jupyter notebook with implementation
├── yolov8n.pt             # Pre-trained YOLOv8 nano model weights
├── README.md              # Project documentation
└── requirements.txt       # Python dependencies
```

---

## ⚡ Performance Characteristics

| Metric | Value |
|--------|-------|
| **Model Size** | ~6.3 MB |
| **Inference Speed** | 10-30 FPS* |
| **Memory Usage** | ~300-500 MB (depending on resolution) |
| **Supported Classes** | 80 (COCO dataset) |
| **Input Resolution** | Variable (optimized at 640×640) |

*Performance varies based on hardware capabilities and video resolution

---

## 🎓 Supported Object Classes

The YOLOv8 model is trained on the COCO (Common Objects in Context) dataset and can detect **80 different object classes**, including:

- **People & Animals**: person, dog, cat, horse, cow, elephant, bear, zebra, etc.
- **Vehicles**: car, motorcycle, bicycle, truck, bus, train, airplane, boat, etc.
- **Household Items**: chair, table, desk, bed, laptop, backpack, umbrella, etc.
- **Sports & Recreation**: skis, snowboard, sports ball, baseball bat, skateboard, etc.
- **Food & Beverages**: apple, banana, orange, pizza, donut, cake, wine glass, etc.

And many more! For a complete list, refer to [COCO Classes Documentation](https://cocodataset.org/).

---

## 🔧 Customization & Extensions

### Using Different YOLOv8 Models
```python
from ultralytics import YOLO

# Options: yolov8n, yolov8s, yolov8m, yolov8l, yolov8x
# n = nano (fastest), x = extra-large (most accurate)
model = YOLO("yolov8m.pt")  # Medium model for better accuracy
```

### Adjusting Confidence Threshold
```python
results = model(frame, conf=0.5)  # Default is 0.25, increase for fewer detections
```

### Save Detections to Video File
```python
fourcc = cv2.VideoWriter_fourcc(*'mp4v')
out = cv2.VideoWriter('output.mp4', fourcc, 30.0, (width, height))
out.write(annotated)
```

---

## 🚨 Troubleshooting

| Issue | Solution |
|-------|----------|
| **"Unable to open camera"** | Ensure webcam is connected and not in use by another app |
| **Low FPS/Slow Performance** | Switch to nano model or reduce input resolution |
| **Model Download Issues** | Check internet connection and disk space |
| **No Detections on Objects** | Increase lighting, improve angle, or use larger YOLOv8 model |

---

## 📈 Future Enhancements

- [ ] Multi-camera support
- [ ] GPU acceleration (CUDA/OpenCL)
- [ ] Custom model training capability
- [ ] Detection statistics and analytics dashboard
- [ ] REST API for cloud deployment
- [ ] Real-time person detection and counting
- [ ] Object tracking across frames
- [ ] Configurable confidence thresholds via UI

---

## 📚 Learning Resources

- **YOLOv8 Documentation**: [Ultralytics YOLOv8 Docs](https://docs.ultralytics.com/models/yolov8/)
- **OpenCV Tutorials**: [OpenCV Python Tutorials](https://docs.opencv.org/master/d9/df8/tutorial_root.html)
- **Object Detection Basics**: [Stanford CS231n - Detection](http://cs231n.github.io/detection/)
- **COCO Dataset**: [COCO Dataset Overview](https://cocodataset.org/)

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit changes (`git commit -m 'Add improvement'`)
4. Push to branch (`git push origin feature/improvement`)
5. Submit a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** - see the LICENSE file for details.

---

## 🙋 FAQ

**Q: Can I use this for commercial purposes?**  
A: Yes! The YOLOv8 model and OpenCV are open-source. Ensure you comply with their respective licenses.

**Q: Does it work on GPU?**  
A: Yes! The ultralytics library automatically detects and uses GPU if CUDA is installed. No code changes needed.

**Q: Can I detect custom objects?**  
A: Absolutely! You can train YOLOv8 on your custom dataset. See the [official guide](https://docs.ultralytics.com/modes/train/).

**Q: What's the difference between YOLOv8 variants?**  
A: Nano (n) is fastest with lower accuracy; Extra-Large (x) is slowest but most accurate. Choose based on your speed/accuracy needs.

---

## 🙏 Acknowledgments

- **Ultralytics** for the fantastic YOLOv8 implementation
- **OpenCV** community for the powerful computer vision library
- **COCO Dataset** authors for the comprehensive training data
- **Open-source community** for continuous support and innovation

---

<div align="center">

**⭐ If you find this project useful, please consider giving it a star!**

Made by Mohit Rajpurohit

</div>
