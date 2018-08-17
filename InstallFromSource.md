#### Ubuntu

1. Install required packages:

    ```
    sudo apt-get install -y cmake g++ make pkg-config libibus-1.0-dev libgtk-3-dev
    ```
2. Build & install

    ```
    mkdir build
    cd build
    cmake -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=release -DLIBEXECDIR=/usr/lib/ibus ..
    make
    sudo make install
    ```