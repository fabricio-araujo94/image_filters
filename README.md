# Image Processor

A lightweight, interactive, high-performance image processor built entirely in C. This project implements classic Computer Vision and signal processing algorithms from scratch, directly manipulating memory via pointer arithmetic for maximum efficiency.

## Features and Filters

The system features an interactive CLI menu and supports native reading and writing for multiple image formats (JPG, PNG, and PGM). The following filters are implemented:

* **Point Filters (In-place):**
    * **Negative:** Color inversion.
    * **Brightness and Contrast:** Linear adjustments with anti-overflow clamping.
    * **Thresholding:** Image binarization based on a cutoff threshold value.
* **Neighborhood Filters (Convolution):**
    * **Average Blur (3x3):** Basic smoothing.
    * **Parameterized Separable Blur:** Optimized $O(2N)$ implementation that separates the 2D Kernel into two 1D passes, drastically reducing computational complexity for large matrices (e.g., 15x15).
    * **Sobel Filter:** Edge detection using gradient operators $G_x$ and $G_y$.
* **Non-Linear Filters:**
    * **Median Filter:** Salt-and-pepper noise removal, optimized with an embedded *Insertion Sort* specifically tuned for 9-element arrays.

## Technical Highlights

This project was designed to bypass hardware constraints through software optimizations:
* **Memory Management:** Direct manipulation of contiguous memory blocks (`uint8_t*`) using pointers, avoiding the overhead of index-based 2D array lookups.
* **No Heavy Framework Dependencies:** All mathematical image processing algorithms were written completely from scratch.
* **Header-only Libraries:** Leverages the well-established `stb_image.h` and `stb_image_write.h` libraries for image decoding and encoding, ensuring portability without complex external dependencies.
* **Modular Compilation:** Clean structure with a `Makefile` that isolates the compilation of STB libraries from the core source code, enabling near-instant builds during development.

## Directory Structure

```text
/image-filters-c
├── Makefile
├── include/
│   ├── image.h              # Struct definitions and I/O function prototypes
│   ├── filters.h            # Filter prototypes
│   ├── stb_image.h          # Decoder (JPG, PNG, etc.)
│   └── stb_image_write.h    # Encoder
├── src/
│   ├── main.c               # Entry point and CLI menu
│   ├── stb_load.c           # Isolated image loading implementation
│   ├── stb_write.c          # Isolated image saving implementation
│   ├── pgm_io.c             # Custom PGM P5 reader/writer
│   └── filters.c            # Mathematical filter logic
└── assets/                  # Sample test images and outputs
```

## Getting Started

**Prerequisites:** `gcc` and `make` installed.

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/repository-name.git
   cd repository-name
   ```

2. Compile and run the project automatically using Make:
   ```bash
   make run
   ```

3. Follow the CLI menu instructions. Enter the path to your image (e.g., `assets/input.jpg`), apply your desired filters sequentially, and choose option `0` to save. The resulting file will be automatically exported with an `_edited.jpg` suffix in the same directory as the original image.

To clean the compiled object files and binary:
```bash
make clean
```
