## Introduction
The purpose of this repo is to make OpenCV 3.4.1 compilable using Embarcadero C++ Builder 10.2.2

## Instructions
Use CMake-GUI to configure and generate makefiles.

1. Create a `build` directory, change into it, and execute `cmake-gui.exe ..`
2. Click "Configure" and select "_Borland Makefiles_" as generator, select "_Specify native compilers_". 
   In the next step, set both C and C++ compiler to <code>C:\Program Files (x86)\Embarcadero\Studio\19.0\bin\bcc32c.exe</code> 
3. Disable the following options
 * BUILD_IPP_IW
 * BUILD_ITT
 * BUILD_JASPER
 * BUILD_JAVA
 * BUILD_PERF_TESTS
 * BUILD_PROTOBUF
 * BUILD_TBB
 * BUILD_WEBP
 * BUILD_opencv_java_bindings_generator
 * BUILD_opencv_python_bindings_generator
 * WITH_1394
 * WITH_CUBLAS
 * WITH_CUDA
 * WITH_CUFFT
 * WITH_EIGEN
 * WITH_FFMPEG
 * WITH_GSTREAMER
 * WITH_IPP
 * WITH_ITT
 * WITH_JASPER
 * WITH_LAPACK
 * WITH_MATLAB
 * WITH_NVCUVID
 * WITH_OPENCL
 * WITH_OPENCLAMDBLAS
 * WITH_OPENCL_AMDFFT
 * WITH_OPENEXR
 * WITH_PROTOBUF
 * WITH_VTK
 * WITH_WEBP
 * Disable one of BUILD_opencv_calib3d or BUILD_opencv_features2d (when both enabled, linking issues occur)
4. Click "Generate"
5. Build via `make`

