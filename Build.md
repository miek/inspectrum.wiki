# Build instructions

### Building on Debian-based distros

    sudo apt-get install qt5-default libfftw3-dev cmake pkg-config libliquid-dev
    mkdir build
    cd build
    cmake ..
    make
    sudo make install

### Building on Linux Mint 18.03
    Installing Inspectrum on Ubuntu is troublesome as `libliquid-dev` is not available for many variants. Hence the following is hack. You may try on Ubuntu as your own risk.

    sudo apt-get update -y
    echo "deb http://cz.archive.ubuntu.com/ubuntu artful main universe" | sudo tee -a /etc/apt/sources.list.d        /temp.list
    sudo apt-get update -y
    sudo apt-get install libliquid-dev -y
    sudo rm -f /etc/apt/sources.list.d/temp.list
    sudo apt-get update -y #Top important! Otherwise system can break. We only take libliquid-dev from this repo.
    sudo apt-get install qt5-default libfftw3-dev cmake pkg-config -y
    git clone https://github.com/miek/inspectrum
    cd inspectrum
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
