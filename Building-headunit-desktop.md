# Installing dependencies Debian based systems

_The following commands are for Debian and its derivatives, some of the package names might be different on Ubuntu._

The minimum supported version of Qt is 5.7. You will need to install Qt and some of its modules first: 

    apt-get install qt5-default qml-module-qtquick2 qtdeclarative5-dev qtmultimedia5-dev libqt5multimedia5-plugins\ 
    qml-module-qtquick* qml-module-qtmultimedia qml-module-qt-labs-settings qml-module-qt-labs-folderlistmodel \
    libqt5xmlpatterns5-dev libqt5bluetooth5 qtconnectivity5-dev qml-module-qtbluetooth

Each module has its own dependencies, you will need to install the following libraries and tools to get everything working:

    apt-get install build-essential protobuf-compiler libusb-1.0-0-dev libssl-dev openssl libglib2.0-dev \
    libboost-dev libudev-dev libtag1-dev libprotobuf-dev libgstreamer1.0-dev gstreamer1.0-plugins-base-apps \
    gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-alsa libgstreamer-plugins-base1.0-dev \ 
    gstreamer1.0-pulseaudio libfaad-dev libfftw3-dev librtlsdr-dev libusb-1.0-0-dev mesa-common-dev \
    libglu1-mesa-dev zlib1g-dev  portaudio19-dev libsndfile1-dev libsamplerate0-dev ofono ofono-dev \ 
    ofono-phonesim pulseaudio bluez bluez-obexd pulseaudio-module-bluetooth qtconnectivity5-dev \ 
    qml-module-qtbluetooth libkf5bluezqt-dev qml-module-org-kde-bluezqt qtbase5-private-dev libcanberra-dev \ 
    libgconf2-dev libpulse-dev

The following libraries will also need to be installed, however they are not readily available on the current Debian repositories (some of them will be available on Ubuntu), so you will have to build them. Build instructions for these packages can be found in this wiki, please refer to the building additional dependencies page. The packages you will need are:

> [QtCharts](https://github.com/viktorgino/headunit-desktop/wiki/Building-QtCharts) [QtGStreamer](https://github.com/viktorgino/headunit-desktop/wiki/Building-QtGStreamer) qtpim [qofono](https://github.com/viktorgino/headunit-desktop/wiki/Building-qofono)

Debian Stretch comes with an outdated version of the bluetooth stack (ofono, bluez and pulseaudio) so you might want to get the latest versions of these libraries, to get the most out of HUD. You can skip these steps on latest Ubuntu variants as these packages are kept more up-to-date there.
