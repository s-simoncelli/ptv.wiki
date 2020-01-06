# Introduction
The `ptv` package uses the MEX interface for openCV available at https://github.com/opencv/opencv_contrib/releases/tag/3.4.1

First download the following tarball, making sure to use the correct openCV version supported by `mexopencv`. At the time of writing `mexopencv` supports openCV 3.4.1.

     wget https://github.com/kyamagu/mexopencv/archive/v3.4.1.zip
     unzip mexopencv-3.4.1.zip
     cd mexopencv-3.4.1

# MacOS
## Enable MEX compiler on MATLAB
Install XCode from the App Store first. Then, in the MATLAB Command Window type (if mex compiler is not already configured)

    mex -setup c++


## Install OpenCV via brew
Type

    brew install opencv@3

For the compiler to find opencv@3 you need to set

    export LDFLAGS="-L/usr/local/opt/opencv@3/lib"
    export CPPFLAGS="-I/usr/local/opt/opencv@3/include"

For pkg-config to find opencv@3 you need to set

    export PKG_CONFIG_PATH="/usr/local/opt/opencv@3/lib/pkgconfig"

## Compile MEX files for MATLAB
Type

    unzip mexopencv-3.4.1.zip
    cd mexopencv
    make MATLABDIR=/Applications/MATLAB_R2018b.app -j7 all

Make sure to change the MATLAB path of `MATLABDIR` where MATLAB is installed.

To clean up the working directory (from a previously compiled code) use

    make MATLABDIR=/Applications/MATLAB_R2018b.app clean

# Linux (centoOS)
## Enable MEX compiler on MATLAB
First install GCC > 6.3x as centOS is shipped with 4.8.* and MATLAB needs an up-to-date version to compile MEX files later

    sudo yum install devtoolset-6
    scl enable devtoolset-6 bash

In the MATLAB Command Window type (if mex compiler is not configured)

    mex -setup c++

## Compile OpenCV

    wget https://github.com/opencv/opencv/archive/3.4.1.zip
    unzip opencv-3.4.1.zip
    cd opencv-3.4.1
    mkdir build
    cd build
    cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local -DWITH_MATLAB=ON -DBUILD_opencv_matlab=ON ..

    make -j7
    sudo make install

Add the path to pkg-config

    sudo ldconfig
    export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig:$PKG_CONFIG_PATH

or copy the variable into /etc/environment

Test the installation

    pkg-config --modversion opencv
    pkg-config --cflags --libs opencv

The first command outputs the openCV version, the second one does all the installed libraries.

## Compile MEX files for openCV and MATLAB
Type

    unzip mexopencv-3.4.1.zip
    cd mexopencv
    make MATLABDIR=/usr/local/MATLAB/R2019a PKG_CONFIG_MATLAB=opencv3 -j7 all

Make sure to change the MATLAB path set by `MATLABDIR`. 

To clean up the working directory (from a previously compiled code)

    make MATLABDIR=/usr/local/MATLAB/R2019a clean

# Test installation in MATLAB
In the MATLAB command window type

    addpath('/path/to/mexopencv-3.4.1')
    cv.getBuildInformation()

# Troubleshooting
Use 

    lddconfig

to reload the library cache on Linux, if MATLAB does not find a library or return an undefined symbol error.

# General notes
  * Make sure to check that MEX files are compiled correctly and no error occured. If MEX files do not work in MATLAB, it is very likely that some of them did not compile correctly.
  * If you update MATLAB, you will need to recompile the MEX files
  * All MEX files are stored into the `+cv` folder in the `mexopencv` path.