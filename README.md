# Superpixel-Based Change Detection Between Video Frames

A Python notebook that detects changes between consecutive video frames using **SLIC superpixel segmentation** and **feature-based matching**.

## Overview

This project segments each frame into superpixels, extracts color/texture/position features from each region, and identifies changed areas by comparing feature vectors across frames using Euclidean distance.

## Pipeline

```
Frame t ──► SLIC Segmentation ──► Feature Extraction ──┐
                                                        ├──► Matching ──► Change Map
Frame t+1 ──► SLIC Segmentation ──► Feature Extraction ──┘
```

### Steps

1. **Segmentation** — SLIC algorithm partitions each image into compact superpixels.
2. **Feature Extraction** — For each superpixel: mean RGB color (3D), mean Sobel edge response (1D), and centroid position (2D) → 6D feature vector.
3. **Matching** — Euclidean distance between all superpixel feature pairs across frames. A superpixel is marked as *changed* if its nearest match exceeds a distance threshold.
4. **Visualization** — Changed superpixels are highlighted in green with boundary overlays.

## Requirements

- Python 3.8+
- NumPy
- Matplotlib
- scikit-image
- SciPy
- scikit-learn

Install dependencies:

```bash
pip install numpy matplotlib scikit-image scipy scikit-learn
```

## Usage

1. Open the notebook (`Untitled3 (2).ipynb`) in Jupyter or VS Code.
2. Update the image paths in the loading cells to point to your own consecutive frames.
3. Run all cells to see the change detection results.

### Key Parameters

| Parameter | Default | Effect |
|---|---|---|
| `n_segments` | 80 | Number of superpixels — higher values increase sensitivity but may add noise |
| `compactness` | 10 | Shape regularity of superpixels (higher = more square) |
| `threshold` | 30.0 | Distance above which a superpixel is considered changed |

## Notebook Structure

| Section | Description |
|---|---|
| **Part 1** | Imports and library setup |
| **Part 2** | SLIC-based image segmentation |
| **Part 3** | Multi-feature extraction (color, texture, position) |
| **Part 4** | Superpixel matching and change visualization |
| **Part 5** | End-to-end pipeline execution |
| **Part 6** | Experiment — effect of superpixel count on detection sensitivity |

## License

This project is provided for educational purposes.
