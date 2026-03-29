# Signature Forgery Detection

A one-shot signature verification system that uses deep learning and computer vision to detect forged signatures with high accuracy.

## Overview

This project implements a strict signature verification system that combines:
- **MobileNetV2** CNN for visual feature extraction
- **ORB (Oriented FAST and Rotated BRIEF)** for geometric matching
- **Adaptive thresholding** for robust signature preprocessing
- **Multi-tier decision logic** for reliable authentication

## Features

- **Texture-Robust Preprocessing**: Handles various signature backgrounds (paper, whiteboard, chalkboard)
- **One-Shot Learning**: Requires only a single genuine signature for verification
- **Multi-Modal Analysis**: Combines geometric and visual similarity metrics
- **Tiered Verification**: Progressive decision logic from strict to lenient criteria
- **Visual Results**: Displays comparison and analysis for each verification

## Installation

```bash
pip install numpy opencv-python tensorflow scikit-learn matplotlib
```

### Google Colab Support

For use in Google Colab, the script automatically detects the environment and enables file upload functionality.

## Usage

### Basic Usage

```python
from main import StrictOneShotVerifier

# Initialize verifier
verifier = StrictOneShotVerifier()

# Set the genuine signature
verifier.set_genuine_signature("path/to/genuine_signature.png")

# Verify test signatures
result = verifier.verify_signature("path/to/test_signature.png")
print(result)  # {'status': '✓ GENUINE', 'confidence': 0.9, ...}
```

### In Google Colab

1. Run the script
2. Upload your genuine signature when prompted
3. Upload test signatures to verify
4. View results with visual comparisons

## Architecture

### Components

#### `StrictSignaturePreprocessor`
- Reads images and handles transparency
- Converts to grayscale
- Intelligently inverts if background is light
- Applies adaptive Gaussian thresholding
- Extracts ROI (Region of Interest)
- Normalizes to 224×224

#### `SignatureFeatureExtractor`
- Uses pretrained MobileNetV2
- Extracts 1280-dimensional feature vectors
- L2 normalizes embeddings

#### `StrictOneShotVerifier`
- Orchestrates preprocessing and feature extraction
- Performs ORB feature matching
- Computes CNN feature distance
- Applies multi-tier verification logic

## Verification Tiers

| Tier | Criteria | Confidence |
|------|----------|------------|
| **1** | ORB matches > 50 | 100% |
| **1.5** | ORB > 30 AND CNN distance < 0.65 | 90% |
| **2** | ORB > 15 AND CNN distance < 0.45 | 80% |
| **3** | CNN distance < 0.25 | Variable |
| **Forged** | Failed all tiers | Varies |

## Key Parameters

- **Target Size**: 224×224 pixels
- **ORB Features**: 2000 maximum features
- **ORB Threshold**: Hamming distance < 50
- **CNN Distance Thresholds**: 0.25, 0.45, 0.65
- **Adaptive Threshold**: Block size 11, constant 2

## Output

Each verification produces:
- **Status**: `✓ GENUINE` or `✗ FORGED`
- **Confidence**: 0.0 to 1.0
- **ORB Matches**: Number of geometric correspondences
- **CNN Distance**: Euclidean distance of feature vectors
- **Visual Report**: Side-by-side comparison with metrics

## Supported Input Formats

- PNG (with alpha channel)
- JPG/JPEG
- BMP
- TIFF

## Environment Variables

```bash
TF_CPP_MIN_LOG_LEVEL=3  # Suppress TensorFlow logging
```

## Requirements

- Python 3.7+
- TensorFlow 2.x
- OpenCV 4.x
- NumPy
- scikit-learn
- Matplotlib

## Notes

- The system is optimized for single verification tasks
- Texture variations are handled through robust preprocessing
- Results are most reliable when genuine and test signatures are in similar capture conditions
- The multi-tier approach balances security with usability

## License

MIT