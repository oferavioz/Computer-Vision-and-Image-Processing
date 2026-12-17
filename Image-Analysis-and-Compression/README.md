# Image Analysis & Compression

## Project Overview

An academic project exploring classical computer vision
and digital image processing techniques, developed as
part of my B.Sc. in Computer Engineering at Ruppin
Academic Center.

The project focuses on template matching, computational
optimization, edge detection, and lossless image
compression through practical implementations and
comparative experiments.

## 1. Template Matching

Implementation and comparison of three template
matching algorithms using sliding-window operations.

| Method | Matching Criterion |
|---|---|
| SSD | Minimum Sum of Squared Differences |
| CC | Maximum Cross-Correlation |
| NCC | Maximum Normalized Cross-Correlation |

### Experimental Analysis

- Template localization using four different templates
- Robustness to salt-and-pepper noise
- Sensitivity to changes in pixel intensity
- Similarity score maps and detection visualization
- Runtime optimization and numerical validation

### Robustness to Noise

The algorithms were evaluated using noise levels
ranging from 1% to 50%.

| Noise Level | SSD | CC | NCC | NCC Score |
|---|---|---|---|---:|
| 1% | Correct | Incorrect | Correct | 0.9938 |
| 5% | Correct | Incorrect | Correct | 0.9782 |
| 10% | Correct | Incorrect | Correct | 0.9612 |
| 50% | Correct | Incorrect | Correct | 0.8154 |

SSD and NCC successfully localized the template
at all tested noise levels.

### Sensitivity to Intensity

A synthetic image containing identical objects
with different intensities was used to investigate
the behavior of each matching method.

| Method | Observed Behavior |
|---|---|
| SSD | Preferred the object with matching intensity |
| CC | Preferred the object with the highest intensity |
| NCC | Produced equal scores for all three objects |

### Computational Optimization

The original implementations were optimized by
replacing explicit spatial loops with filtering
operations and reusing shared mathematical
computations.

| Method | Original Runtime | Optimized Runtime | Speedup |
|---|---:|---:|---:|
| SSD | 16.0871 s | 0.0821 s | 195.87x |
| CC | 13.3921 s | 0.0231 s | 580.63x |
| NCC | 29.6250 s | 0.0827 s | 358.05x |

### Combined Optimization

| Implementation | Total Runtime |
|---|---:|
| Original implementations | 59.1042 s |
| Independently optimized | 0.1879 s |
| Combined optimization | 0.0867 s |

The combined implementation achieved a measured
speedup of approximately 681.5x in the benchmark,
while preserving numerically equivalent score maps
and identical matching locations.

Runtime results are specific to the recorded
experiment and execution environment.

## 2. Convolution & Edge Detection

Manual implementation of two-dimensional convolution,
including kernel flipping, zero padding, and support
for grayscale and color images.

### Edge Detection Methods

| Method | Principle | Implementation |
|---|---|---|
| Sobel | First-order spatial derivatives | Custom |
| Laplacian | Second-order spatial derivative | Custom |
| Canny | Multi-stage edge detection | OpenCV |

### Experimental Analysis

- Verification using identity and asymmetric kernels
- Horizontal and vertical gradient analysis
- Gradient magnitude calculation
- Threshold sensitivity analysis
- Visual comparison of edge detection methods
- Evaluation on synthetic shapes and real-world images

The experiments examined how different edge detection
methods respond to image complexity, texture, intensity
transitions, and threshold selection.

## 3. Lossless Image Compression

Comparison of two lossless compression approaches:

- Huffman coding using the dahuffman library
- Differential coding followed by Huffman coding

Differential coding was implemented to exploit spatial
redundancy between consecutive pixels and improve
compression efficiency.

### Compression Results

| Image | Raw Grayscale Size | Huffman | Differential + Huffman |
|---|---:|---:|---:|
| NY Skyline | 138,924 B | 120,918 B | 88,263 B |
| Scene | 7,884,864 B | 7,579,859 B | 3,413,575 B |

### Compression Ratio

| Image | Huffman | Differential + Huffman |
|---|---:|---:|
| NY Skyline | 1.15:1 | 1.57:1 |
| Scene | 1.04:1 | 2.31:1 |

### Storage Reduction

| Image | Huffman | Differential + Huffman |
|---|---:|---:|
| NY Skyline | 12.96% | 36.47% |
| Scene | 3.87% | 56.71% |

The reported compression sizes refer to the encoded
data, excluding codebook and image metadata overhead.

### Reconstruction Validation

Both compression approaches achieved exact
reconstruction for both test images.

- Pixel equality: 100%
- Maximum absolute pixel difference: 0

## Key Conclusions

- Normalized cross-correlation demonstrated robustness
  to intensity scaling in the synthetic experiment.
- Shared computations significantly improved template
  matching performance.
- Edge detection behavior depends on image characteristics
  and threshold selection.
- Differential coding improved Huffman compression while
  preserving every pixel of the original grayscale image.

## Technologies

Python | NumPy | OpenCV | Matplotlib | dahuffman |
Jupyter Notebook

## Project Presentations

- [Image Analysis & Compression – Full Presentation](./Image_Analysis_Presentation.pdf)
- [Lossless Image Compression – Detailed Presentation](./Lossless_Image_Compression_Part_C_Presentation.pdf)

## Download Complete Project

The complete project includes all three Jupyter
Notebooks, input images, presentations, and documentation.

[Download Complete Project (ZIP)](https://github.com/oferavioz/Computer-Vision-and-Image-Processing/releases/download/image-analysis-and-compression-v1.0/Image-Analysis-and-Compression.zip)

## Author

Ofer Avioz | Computer Engineering Student
Ruppin Academic Center
