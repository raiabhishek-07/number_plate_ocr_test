# Automatic Number Plate Recognition (ANPR) System

## Overview
This application uses **YOLOv5/YOLOv8** for license plate detection and **EasyOCR** for optical character recognition to automatically read vehicle number plates from images.

## How It Works: Complete Step-by-Step Process

### 1. Image Upload
- User uploads a vehicle image through the Streamlit web interface
- Supported formats: JPG, JPEG, PNG
- Image is loaded into memory as a NumPy array using OpenCV

### 2. Image Deskewing (`deskew_plate` function)
**Purpose**: Correct tilted or skewed license plates for better detection and OCR accuracy

**Process**:
- Convert image to grayscale
- Calculate the skew angle using the `deskew` library
- Compute rotation matrix based on the detected angle
- Apply affine transformation to straighten the image
- Return the deskewed image

**Why**: Skewed plates reduce detection accuracy and make OCR difficult

### 3. License Plate Detection (`detect_objects` function)
**Purpose**: Locate the license plate region in the image

**Process**:
- Load either YOLOv5 or YOLOv8 model (user selectable)
  - **YOLOv5**: Uses `torch.hub.load()` from Ultralytics
  - **YOLOv8**: Uses `YOLO()` from Ultralytics package
- Run inference on the deskewed image
- Extract bounding box coordinates (x1, y1, x2, y2) for detected plates
- Filter detections based on confidence threshold (default: 0.5)
- Return list of detected plate regions with their confidence scores

**Models Used**:
- `models/anpr_v5.pt`: Pre-trained YOLOv5 model for license plate detection
- `models/anpr_v8.pt`: Pre-trained YOLOv8 model for license plate detection

### 4. Image Preprocessing (`preprocess_image` function)
**Purpose**: Enhance the cropped license plate image for optimal OCR performance

**Process**:
1. **Resize**: Scale image by 1.5x width and 1.2x height using cubic interpolation
   - Enlarges small text for better recognition
   
2. **Grayscale Conversion**: Convert from BGR to grayscale
   - Reduces complexity and focuses on text intensity
   
3. **Binarization**: Apply Otsu's thresholding
   - Converts to pure black and white
   - Automatically determines optimal threshold
   - Separates text from background
   
4. **Morphological Operations**: Apply closing operation with 3x3 kernel
   - Fills small gaps in characters
   - Connects broken character segments
   - Reduces noise
   
5. **Gaussian Blur**: Apply minimal smoothing (1x1 kernel)
   - Reduces remaining noise
   - Smooths edges slightly

**Why Each Step**:
- Resizing: Makes small text readable
- Grayscale: OCR works better on single-channel images
- Thresholding: Creates high contrast for character recognition
- Morphology: Improves character continuity
- Blur: Final noise reduction

### 5. Optical Character Recognition (`text` function)
**Purpose**: Extract alphanumeric text from the preprocessed plate image

**Process**:
- Initialize EasyOCR reader with English language support
- Run OCR with restricted character set: `.-0123456789ABCDEFGHJKLMNPQRSTUVWXYZ`
  - Excludes easily confused characters (I, O) to reduce errors
  - Includes numbers, uppercase letters, dots, and hyphens
- Concatenate all detected text segments
- Return the recognized license plate number

**Why EasyOCR**:
- Deep learning-based OCR (more accurate than traditional methods)
- Handles various fonts and styles
- Works well with preprocessed images
- Supports character whitelisting

### 6. Result Visualization
**Process**:
- Draw white rectangle over detected plate region
- Overlay recognized text on the image
- Display both the processed plate and final annotated image
- Show detection confidence score

## Architecture

```
User Upload → Deskew → YOLO Detection → Crop Plate → Preprocess → EasyOCR → Display Result
```

### File Structure
```
├── app.py                  # Main Streamlit application
├── v5.py                   # YOLOv5 model wrapper class
├── v8.py                   # YOLOv8 model wrapper class
├── models/
│   ├── anpr_v5.pt         # YOLOv5 weights
│   └── anpr_v8.pt         # YOLOv8 weights
├── static/
│   └── banner_top.png     # UI banner image
├── requirements.txt        # Python dependencies
└── README.md              # This file
```

## Installation

### Prerequisites
- Python 3.10
- pip package manager

### Setup Steps

1. **Clone or download this repository**

2. **Install dependencies**:
```bash
pip install -r requirements.txt
```

3. **Verify models exist**:
Ensure `models/anpr_v5.pt` and `models/anpr_v8.pt` are present

## Usage

### Running the Application
```bash
streamlit run app.py
```

The application will open in your default browser at `http://localhost:8501`

### Using the Interface
1. **Select Model**: Choose between YOLOv5 or YOLOv8 from the sidebar
2. **Adjust Confidence**: Set detection confidence threshold (0.0 - 1.0)
3. **Upload Image**: Click "Upload an image to process" and select a vehicle image
4. **View Results**: 
   - Uploaded image appears in sidebar
   - Detected plates shown with confidence scores
   - Final image displays with recognized text overlay

## Technical Details

### Key Libraries
- **Streamlit**: Web interface framework
- **Ultralytics**: YOLO model implementation
- **EasyOCR**: Optical character recognition
- **OpenCV**: Image processing operations
- **PyTorch**: Deep learning backend
- **deskew**: Image alignment correction

### Performance Notes
- **GPU Acceleration**: Automatically uses CUDA if available (significantly faster)
- **CPU Mode**: Falls back to CPU processing (slower but functional)
- **Processing Time**: Varies based on image size and hardware (typically 1-5 seconds)

### Accuracy Factors
- **Image Quality**: Higher resolution images yield better results
- **Lighting**: Well-lit plates are easier to read
- **Angle**: Front-facing plates work best (deskewing helps with minor angles)
- **Plate Condition**: Clean, undamaged plates are more accurate
- **Font Style**: Standard license plate fonts work best

## Troubleshooting

### Common Issues

**Issue**: Low detection confidence  
**Solution**: Adjust confidence threshold slider or try different YOLO model

**Issue**: Incorrect character recognition  
**Solution**: Ensure good image quality, proper lighting, and clear plate visibility

**Issue**: No plates detected  
**Solution**: 
- Lower confidence threshold
- Ensure plate is visible and not too small in image
- Try uploading a higher resolution image

**Issue**: Application runs slowly  
**Solution**: 
- Use GPU-enabled system if possible
- Reduce image size before uploading
- Close other resource-intensive applications

## Model Training (Optional)

The included models (`anpr_v5.pt` and `anpr_v8.pt`) are pre-trained. To train custom models:

1. Collect dataset of vehicle images with license plate annotations
2. Format annotations in YOLO format (class, x_center, y_center, width, height)
3. Train using Ultralytics YOLO framework
4. Replace model files in `models/` directory

## Comparison: YOLOv5 vs YOLOv8

| Feature | YOLOv5 | YOLOv8 |
|---------|--------|--------|
| Speed | Fast | Faster |
| Accuracy | High | Higher |
| Model Size | Moderate | Optimized |
| Recommended For | General use | Best accuracy |

## License
This project uses open-source libraries. Ensure compliance with respective licenses.

## Credits
- **YOLO**: Ultralytics (https://github.com/ultralytics/ultralytics)
- **EasyOCR**: JaidedAI (https://github.com/JaidedAI/EasyOCR)
- **Streamlit**: Streamlit Inc.
