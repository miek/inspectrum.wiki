# Build instructions

### Building on Debian-based distros

    sudo apt-get install qt5-default libfftw3-dev cmake pkg-config libliquid-dev
    mkdir build
    cd build
    cmake ..
    make
    sudo make install


### Building on OSX - Homebrew

    brew install qt5 fftw cmake pkg-config liquid-dsp
    mkdir build
    cd build
    CMAKE_PREFIX_PATH=$(brew --prefix qt5)/lib/cmake cmake .. -DCMAKE_CXX_FLAGS:STRING=-I/usr/local/opt/qt5/include ..
    make install

### Building on OSX - Macports

    sudo port install qt5 fftw-3-single cmake pkgconfig liquid-dsp
    mkdir build
    cd build
    cmake ..
    make
    sudo make install
