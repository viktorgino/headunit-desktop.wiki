You will need to build libqofono for getting the Phone plugin working. This package is part of the Mer core project, which is the base for Sailfish OS. This package can be built on its own and it provides an easy way to access the ofono daemon from QML.

Follow the these steps to build it:

    git clone https://git.merproject.org/mer-core/libqofono.git
    cd libqofono/src
    qmake -config release
    make -j4
    sudo make install
    cd ../plugin
    qmake -config release
    make -j4
    sudo make install