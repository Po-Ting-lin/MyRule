---
name: cuda-kernel
description: >
  Use when starting a new CUDA kernel implementation. Triggers automatically when user mention writing, optimizing, refactoring CUDA/GPU kernel.
allowed-tools: Read, Write, Bash, Glob
---


# CUDA Kernel Development Guidelines

## Before You Start

Verify the environment:
```bash
nvcc --version
nvidia-smi
```

Check the target GPU's compute capability (determines available features):
```bash
nvidia-smi --query-gpu=compute_cap --format=csv,noheader
```

## General Rule
- use async stream unless the user tell you not to use.

## Standard File Structure

For each new kernel, create:
- `kernelName.cu`      — kernel implementation
- `kernelName.h`       — kernel declarations

## Code Templates

Please follow the coding style as below.

### Header (`kernelName.h`)
```cpp
#pragma once
#include 

// Error-check macro — wrap every CUDA API call with this, but if there is existing cuda error-check marco, then use that.
#define CUDA_CHECK(call)                                                \
  do {                                                                  \
    cudaError_t err = (call);                                           \
    if (err != cudaSuccess) {                                           \
      fprintf(stderr, "CUDA error at %s:%d — %s\n",                   \
              __FILE__, __LINE__, cudaGetErrorString(err));             \
      exit(EXIT_FAILURE);                                               \
    }                                                                   \
  } while (0)

inline int iDivUp(int a, int b) {
    return (a % b != 0) ? (a / b + 1) : (a / b);
}

void myAlgoName(/* params */, cudaStream_t stream = 0);
```

### Implementation (`kernelName.cu`)
```cpp
#include "kernelName.h"
#define BLOCK_SIZE 512

// write a command that shows the grid and block for this kernel
// block(BLOCK_SIZE)
// grid(iDivUp(n, BLOCK_SIZE))
__global__ void myAlgoNameKernel(/* params */) {
    // logic
}

// always wrap the cuda kernel call in a c++ function, including block, grid config
void myAlgoName(/* params */, cudaStream_t stream) {
    dim3 block(BLOCK_SIZE);
    dim3 grid(iDivUp(n, BLOCK_SIZE)); // try to use iDivUp
    myAlgoNameKernel<<<grid, block, 0, stream>>>(/* params */);
    CUDA_CHECK(cudaGetLastError());  // always check after every launch
}
```

## Common Pitfalls

1. **Missing bounds check** — out-of-range threads corrupt memory if not returned early
2. **Missing `__syncthreads()`** — required before and after shared memory use
3. **Dereferencing a device pointer on the host** — causes a segfault
4. **Missing `cudaDeviceSynchronize()` before timing** — async kernels give wrong measurements