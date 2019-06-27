To use the DAB functionality (welle.io) you'll need to have QtCharts installed, however its not available all distribution so you will need to build it yourself.

Follow these steps to make and install QtCharts:

    git clone https://github.com/qt/qtcharts.git -b 5.7
    cd qtcharts/src
    git checkout tags/v5.7.1
    qmake CONFIG+=release
    make -j4
    make install