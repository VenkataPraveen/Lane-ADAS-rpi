# Lane Changing Algo ADAS on Raspberry Pi 5

A lane detection and lane change planning project built in C++ using OpenCV, Eigen3, and CMake for Raspberry Pi ARM64.

** this emulates a real world Automotive Scenario **

## Features
- Lane detection using OpenCV
- Lane change planning
- Kalman-based lane tracking
- Cross-compilation for Raspberry Pi

# Steps to BUILD initially
# Step 1:
    ## Build
    ```bash
    cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=arm64.cmake -GNinja
    cmake --build build

    # Step 2:

    ## 6. Stage all files
    ```bash
    git add .