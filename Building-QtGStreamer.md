To use Android Auto you will need to build and install QtGStreamer. QtGStreamer is used to embed gstreamer pipelines into Qt applications. It is unmaintained, however it works perfectly for our purposes as it is just a wrapper library for gstreamer functions and a QML module for displaying a video stream inside a QML component.

First clone the project from the gstreamer git repository and create your working dir

    git clone git://anongit.freedesktop.org/gstreamer/qt-gstreamer
    cd qt-gstreamer
    mkdir build
    cd build

Then run cmake with the following flags set:

    cmake .. -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_INSTALL_LIBDIR=lib/$(dpkg-architecture -qDEB_HOST_MULTIARCH) \
    -DCMAKE_INSTALL_INCLUDEDIR=include -DQT_VERSION=5 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS=-std=c++11

Then run make and install it on your system. Make sure that you change number after `-j` to the number of your systems processor cores + 1 

    cd src
    make -j4
    sudo make install
    sudo ldconfig