# GPU-Accelerated Batch Image Processing Using CUDA – Sobel Edge Detection

This project is a GPU-accelerated batch image processing application developed using C/C++ and NVIDIA CUDA.

It implements the Sobel Edge Detection algorithm to identify edges, boundaries, and important features in digital images.

By utilizing GPU parallel processing, multiple image pixels can be processed simultaneously using CUDA threads, improving computational efficiency compared to traditional CPU-based processing.

The project demonstrates the practical application of parallel computing in image processing and computer vision.

## Features :sparkles:

**Features:**

+ **GPU Acceleration:** Uses NVIDIA CUDA to accelerate image processing operations.
+ **Sobel Edge Detection:** Identifies edges and boundaries using horizontal and vertical gradient calculations.
+ **Grayscale Conversion:** Converts input images into grayscale before edge detection.
+ **Batch Processing:** Designed to process multiple images efficiently.
+ **Parallel Execution:** Distributes pixel-processing operations across multiple CUDA threads.
+ **Performance Evaluation:** Supports CPU and GPU execution-time comparison.
+ **Memory Management:** Demonstrates GPU memory allocation and CPU-GPU data transfers.

## Technologies Used :computer:

+ C/C++
+ NVIDIA CUDA
+ CUDA Toolkit
+ GPU Parallel Computing
+ Sobel Edge Detection
+ Git and GitHub

## Working Methodology :gear:

The application follows these processing steps:

1. **Image Loading:** Loads input images into CPU memory.
2. **GPU Memory Allocation:** Allocates memory on the GPU for image data.
3. **Data Transfer:** Transfers image data from CPU memory to GPU memory.
4. **Grayscale Conversion:** Converts images into grayscale format.
5. **Sobel Processing:** Executes CUDA kernels to calculate horizontal and vertical gradients.
6. **Edge Detection:** Combines gradient values to identify image edges.
7. **Data Retrieval:** Transfers processed image data back to CPU memory.
8. **Output Generation:** Saves the resulting edge-detected images.

## Sobel Edge Detection Algorithm :mag:

The Sobel operator detects edges by calculating intensity changes in horizontal and vertical directions.

**Horizontal Sobel Kernel (Gx):**

```text
-1   0   1
-2   0   2
-1   0   1
```

**Vertical Sobel Kernel (Gy):**

```text
-1  -2  -1
 0   0   0
 1   2   1
```

The final gradient magnitude is calculated using:

```cpp
G = sqrt(Gx * Gx + Gy * Gy);
```

Higher gradient values represent stronger edges in the image.

## CUDA Parallel Processing :rocket:

CUDA enables multiple GPU threads to process image pixels simultaneously.

The implementation demonstrates:

+ **Threads:** Each CUDA thread processes individual image pixels.
+ **Blocks:** Threads are grouped into blocks for efficient execution.
+ **Grid:** Multiple blocks are organized into a grid to process the complete image.
+ **GPU Memory:** Stores image data during processing.
+ **CUDA Kernels:** Perform grayscale conversion and Sobel edge detection.
+ **Memory Transfers:** Transfer image data between CPU and GPU memory.

## Project Structure :file_folder:

```text
CUDA-Sobel-Edge-Detection/
│
├── src/
│   ├── main.cu
│   ├── sobel.cu
│   └── sobel.h
│
├── input/
│   └── Input images
│
├── output/
│   └── Processed images
│
├── results/
│   └── Performance results
│
├── README.md
└── Makefile
```

*Note: Update the folder structure according to the actual files in the repository.*

## Requirements :clipboard:

**Hardware:**

+ NVIDIA GPU with CUDA support.

**Software:**

+ NVIDIA CUDA Toolkit.
+ CUDA-compatible NVIDIA drivers.
+ C/C++ compiler.
+ Linux or Windows development environment.

## Compiling :hammer:

To compile the CUDA application, run:

```bash
nvcc src/main.cu src/sobel.cu -o sobel
```

Make sure the source file paths match your project directory.

## Running :running:

Run the compiled application using:

```bash
./sobel
```

The application processes the input images and generates edge-detected output images.

*Note: Update the execution command if your application requires command-line arguments.*

## Performance Evaluation :chart_with_upwards_trend:

The project evaluates the performance of GPU-based image processing compared to traditional CPU-based processing.

The evaluation considers:

+ CPU execution time.
+ GPU execution time.
+ Input image dimensions.
+ Number of images processed.
+ GPU memory transfer overhead.
+ Overall processing efficiency.

## Expected Results :camera:

The application generates edge-detected images that highlight object boundaries, shapes, and important visual features.

The GPU implementation demonstrates how parallel computing can accelerate image-processing operations.

You can add original and processed image comparisons here:

```markdown
![Original Image](input/sample.png)
![Sobel Edge Detection](output/sample_sobel.png)
```

## Learning Outcomes :books:

Through this project, I gained practical experience in:

+ NVIDIA CUDA programming.
+ GPU parallel computing.
+ CUDA threads, blocks, and grids.
+ GPU memory allocation and data transfers.
+ Image processing fundamentals.
+ Sobel Edge Detection.
+ CPU and GPU performance analysis.

## Future Improvements :bulb:

+ Implement additional edge detection algorithms such as Canny Edge Detection.
+ Optimize memory access using CUDA shared memory.
+ Experiment with different thread block configurations.
+ Support additional image formats.
+ Improve batch processing for large image datasets.
+ Implement detailed CPU-versus-GPU benchmarking.
+ Improve error handling and input validation.

## Conclusion :trophy:

This project demonstrates the use of NVIDIA CUDA for accelerating batch image processing through GPU parallel computing.

By implementing the Sobel Edge Detection algorithm, it explores how multiple GPU threads can process image pixels simultaneously and improve computational efficiency.

The project provides practical experience in CUDA kernel development, GPU memory management, parallel execution, and performance evaluation.

Overall, it highlights the importance of GPU acceleration in modern image processing and computer vision applications.

---

**Project Domain:** Parallel Computing and Image Processing

**Programming Language:** C/C++

**Technology:** NVIDIA CUDA

**Algorithm:** Sobel Edge Detection
