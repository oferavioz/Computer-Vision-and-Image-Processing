# Image Processing Fundamentals

An academic project exploring fundamental digital image processing
techniques, interactive image transformations, geometric mapping,
image alignment, and computational optimization.

## Download Project

[Download Complete Project (ZIP)](https://github.com/oferavioz/Computer-Vision-and-Image-Processing/releases/download/image-processing-fundamentals-v1.0/Image-Processing-Fundamentals.zip)

Includes all three Jupyter Notebooks, input images,
project documentation, and presentation.

## Part A – Grayscale Conversion and Downsampling

- RGB to grayscale conversion
- Mean and weighted grayscale methods
- Subsampling and block averaging
- Aliasing and information loss
- Spatial resolution and memory efficiency

## Part B – Intensity Transformations

- Brightening and darkening
- Gamma correction
- Sigmoid transformation
- Logarithmic and exponential transformations
- Piecewise contrast stretching
- Histogram analysis
- Dynamic range compression and restoration
- Interactive parameter adjustment

## Part C – Image Rotation and Alignment

- Forward and reverse mapping
- Nearest-neighbor interpolation
- Mean Squared Error (MSE)
- Coarse-to-fine rotation angle estimation
- Multi-resolution search
- Brent's optimization method

## Optimization Results

| Image | Original Search | Optimized Search | Time Reduction |
|---|---:|---:|---:|
| Einstein | 1.2240 s | 0.3591 s | 70.66% |
| Scene | 24.25 s | 6.73 s | 72.26% |

The optimized approach reduces computation time while
maintaining comparable image alignment accuracy.

## Project Presentation

[View Project Presentation](./Computer%20Vision%20and%20Image%20Processing%20Presentation.pdf)

## Technologies

- Python
- NumPy
- Matplotlib
- Pillow
- SciPy
- ipywidgets
- Jupyter Notebook

## Getting Started

Install the required libraries:

```bash
pip install numpy matplotlib pillow scipy ipywidgets notebook
```

Keep all image files alongside the notebooks.
Open the desired Jupyter Notebook and run the cells sequentially.

## Author

Ofer Avioz | Computer Engineering Student

Ruppin Academic Center
