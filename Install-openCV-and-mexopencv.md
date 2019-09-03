# Introduction
This quick guide uses the MEX files for openCV from from https://kyamagu.github.io/mexopencv/

Download the following packages, making sure to use the correct openCV version supported by mexopencv. At the time of writing mexopencv supports openCV 3.4.1.

* https://github.com/opencv/opencv/releases/tag/3.4.1
* https://github.com/opencv/opencv_contrib/releases/tag/3.4.1
* https://github.com/kyamagu/mexopencv/archive/v3.4.1.zip

# Enable MEX compiler on MATLAB
## MacOS
Install XCode from the App Store first. Then, in the MATLAB Command Window type (if mex compiler is not configured

    mex -setup c++

## Linux (centoOS)
Install GCC > 6.3x as centOS is shipped with 4.8.* and MATLAB needs an up-to-date version to compile MEX files later

    sudo yum install devtoolset-6
    scl enable devtoolset-6 bash

In the MATLAB Command Window type (if mex compiler is not configured

    mex -setup c++

# Compile OpenCV
    tar xvzf opencv-3.4.1.tar opencv_contrib-3.4.1.zip
    cd opencv-3.4.1
    mkdir build
    cd build
    cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-3.4.1/modules -DWITH_MATLAB=ON -DBUILD_opencv_matlab=ON ..

    make -j7
    sudo make install

Test the installation

    pkg-config --modversion opencv
    pkg-config --cflags --libs opencv

The first command outputs the openCV version, the second one all the installed libraries. If the libraries are not found, proceed with the next section.

# Update PKG_CONFIG_PATH (optional)
You may need to update then `PKG_CONFIG_PATH` variable in case the libraries are not recognised by the system. Add path to pkg-config

    sudo ldconfig

for macOS

    export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:$PKG_CONFIG_PATH

on centOS

    export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig:$PKG_CONFIG_PATH

or copy the variable into /etc/environment

Test the installation

    pkg-config --modversion opencv
    pkg-config --cflags --libs opencv

The first command outputs the openCV version, the second one all the installed libraries.

# Compile MEX files for openCV and MATLAB

## MacOS
Type

    cd mexopencv
    make MATLABDIR=/Applications/MATLAB_R2018b.app PKG_CONFIG_MATLAB=opencv3 WITH_CONTRIB=true -j7 all contrib

Make sure to change the MATLAB path set by `MATLABDIR`.  

## Linux (centoOS)
Type

    unzip mexopencv-3.4.1.zip
    cd mexopencv
    make MATLABDIR=/usr/local/MATLAB/R2019a PKG_CONFIG_MATLAB=opencv3 WITH_CONTRIB=true -j7 all contrib

Make sure to change the MATLAB path set by `MATLABDIR`. 

To clean up the working directory (from a previously compiled code)

    make MATLABDIR=/usr/local/MATLAB/R2019a clean

## Test installation in MATLAB
In the MATLAB command window

    addpath('/path/to/mexopencv-3.4.1')
    cv.getBuildInformation()

# Troubleshooting
Use 

    lddconfig

to reload the library cache on Linux, if MATLAB does not find a library or return an undefined symbol error.

# General notes
  * Make sure to check that MEX files are compiled correctly and no error occured. If MEX files do not work in MATLAB, it is very likely that some of them did not compile correctly.
  * If you update MATLAB, you will need to recompile the MEX files
  * All MEX files are stored into the `+cv` folder in the `mexopencv` path