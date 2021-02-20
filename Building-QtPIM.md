You will need to build QtPIM to get the Phone plugin working. PIM stands for Personal Information Management and is used to manage the contact cards pulled from the phone.

Follow the these steps to build it:

    git clone https://code.qt.io/qt/qtpim.git
    cd qtpim
    git checkout 8fec622
    cd src
    qmake CONFIG+=release
    make -j4
    sudo make install
