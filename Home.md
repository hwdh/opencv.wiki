## Introduction
The purpose of this repo is to make OpenCV 3.4.1 compilable using Embarcadero C++ Builder 10.2 

## Instructions
Use CMake-GUI to configure and generate makefiles.

1. Create a `build` directory, change into it, and execute `cmake-gui.exe ..`
2. Click "Configure" and select "_Borland Makefiles_" as generator, select "_Specify native compilers_". 
   In the next step, set both C and C++ compiler to <code>C:\Program Files (x86)\Embarcadero\Studio\19.0\bin\bcc32c.exe</code> 
3. Disable



