# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands for Development

### Building the Project
- Configure CMake: `cmake -S . -B build`
- Build with CMake: `cmake --build build`
- Build with specific options:
  - Enable testing: `cmake -DBUILD_TESTING=ON ..`
  - Enable examples: `cmake -DBUILD_EXAMPLES=ON ..`
  - Enable Python bindings: `cmake -DBUILD_PYTHON_BINDINGS=ON ..`
  - Enable benchmarking: `cmake -DBUILD_BENCHMARKING=ON ..`
  - Enable cppcheck: `cmake -DENABLE_CPPCHECK=ON ..`

### Running Tests
- Run all C++ tests: `cd build && ctest`
- Run a specific C++ test: `cd build && ./test/<test_executable>`
- Run Python tests: After building with Python bindings, run `python -m pytest test/python/`
- Run cppcheck: `make run-cppcheck` (after enabling ENABLE_CPPCHECK)
- Run Valgrind memory checks: `ctest -T memcheck` (after enabling ENABLE_VALGRIND)

### Python Package Management
- Install Python package: `pip install .`
- Install in development mode: `pip install -e .`
- The Python bindings are built using pybind11 and CMake via cmake-build-extension

## High-Level Architecture

### Overall Structure
This is a header-only C++11 library with Python 3 wrappers for Lie theory operations in robotics applications. The library provides various Lie groups (SO(2), SE(2), SO(3), SE(3), etc.) with analytic Jacobian computation.

### Key Components
- **include/manif**: Main header files containing the Lie group implementations
- **python/**: Python bindings using pybind11
- **test/**: Unit tests using Google Test framework
- **examples/**: Example code demonstrating library usage
- **benchmark/**: Performance benchmarking code
- **external/**: External dependencies (tl-optional library)

### Core Design Patterns
1. **Template-based Lie Groups**: Each Lie group (SE3, SO3, etc.) is implemented as a template class with specialized operations.
2. **Tangent Space Representation**: Favors Cartesian representations of tangent spaces as vectors in ℝⁿ.
3. **Jacobian Computation**: Implements right Jacobians differentiated with respect to local tangent space perturbations.
4. **Header-only Design**: The entire library is header-only, with implementation in the headers.
5. **Python Bindings**: Uses pybind11 to create Python wrappers that mirror the C++ API.

### Key Dependencies
- **Eigen3**: Linear algebra library used throughout the codebase
- **pybind11**: For creating Python bindings
- **tl-optional**: Provides std::optional-like functionality for C++11
- **Google Test**: Testing framework for C++ unit tests
- **Ceres Solver**: Optional dependency for advanced optimization tests
- **autodiff**: Optional dependency for automatic differentiation tests

### Testing Strategy
The project uses a comprehensive testing approach:
- **C++ Tests**: Extensive unit tests in the test/ directory organized by Lie group type
- **Python Tests**: Integration tests in test/python/ that verify the Python bindings
- **Cross-Validation**: Tests ensure consistency between C++ and Python implementations
- **Optional Advanced Tests**: Ceres and autodiff tests are conditionally compiled based on available dependencies

### Build System
The project uses CMake as its build system with the following key features:
- **Modular Structure**: Separate CMakeLists.txt files for different components
- **Conditional Compilation**: Features can be enabled/disabled via CMake options
- **External Dependency Management**: Handles Eigen3, tl-optional, and other dependencies
- **Installation Support**: Proper CMake package configuration for downstream users

### Important Implementation Details
- All operations provide analytical Jacobians
- Jacobians are differentiated with respect to local tangent space perturbations
- The library supports auto-differentiation libraries like ceres::Jet, autodiff::Dual, and autodiff::Real
- Tangent space elements are represented as Cartesian vectors in ℝⁿ with specific ordering that affects Jacobian and covariance matrices