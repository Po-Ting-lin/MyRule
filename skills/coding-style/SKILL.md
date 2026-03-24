---
name: coding-style
description: >
  Apply when writing or reviewing any C++ or CUDA code.
  Use to enforce project coding standards.
context: always
---

## C++ Coding Style

### Naming Conventions
- **Functions**: `camelCase` with descriptive verb prefix — `runCPUSearch`
- **Variables**: `camelCase` — `searchDim`, `cropSize`, `width`, `height`
- **Macros**: `SCREAMING_SNAKE_CASE` — `CUDA_CHECK`, `MAX_BLOCK_SIZE`

### Function Signatures
- Output parameters passed by reference:
  ```cpp
  void runCPUSearch(...inputs..., float& maxMI, int& bestX, int& bestY, double& totalTime);
  ```
- If there are many parameters, do not make it in new line! This is prohibited:
  ```cpp
  void runCPUSearch(int a,
                    int b,
                    int c);
  ```

### Formatting
- 4-space indentation
- Opening brace on the same line for functions, loops, and conditionals
- One blank line between logical sections within a function
- No space between function name and `(`
- Space after keywords: `for (`, `if (`, `while (`
- Pointer/reference qualifier attached to type: `float&`, `const cv::Mat&`
  ```cpp
  void func(int a, int b){
      if (a > b){
          // logic  
      }
      for (int i = 0; i < a; i++){
          // logic
      }
  }
  ```

## CUDA Coding Style

### Naming Conventions
- **Kernels**: `camelCase` with `Kernel` suffix — `computeMIKernel`, `reduceSumKernel`
- **Launch wrappers**: `camelCase` — `computeMI`, `reduceSum`
- **Device pointers**: `d_` prefix — `d_input`, `d_output`, `d_miMap`
- **Host pointers** (when paired with device): `h_` prefix — `h_input`, `h_output`

### Function Signatures
The same as C++ Coding Style

### Formatting
The same as C++ Coding Style