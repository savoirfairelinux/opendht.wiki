### Install build tools
Build requirements are:
* GCC 4.8+ or Clang/LLVM
* Autotools or CMake

Build is currently tested on various GNU/Linux (including Ubuntu) and OS X.

## Install dependencies
OpenDHT dependencies are:
* msgpack-c 1.0+, used for data serialization.
* GnuTLS 3.1+, used for cryptographic operations.
* Nettle 2.4+, a GnuTLS dependency for crypto.
* Readline, an optional dependency for the DHT tools.
* Cython, an optional dependency for the Python bindings.

Follow these instructions to install OpenDHT dependencies depending on your system:

### Debian/Ubuntu
Msgpack-c is not packaged in Debian and Ubuntu so it has to be built separately.

Note that in Ubuntu 14.04, the GnutTLS 3.2 package name is libgnutls28.

Build were tested on:
* Ubuntu 14.04 LTS
* Kali2
* Elementary Os Freya
* Raspbian (Raspberry Pi - ARM)

```bash
# Install GnuTLS 3, Readline and Nettle, Ubuntu 14.10+
sudo apt-get install libreadline-dev nettle-dev libgnutls-dev
# Install GnuTLS 3, Readline and Nettle, Ubuntu 14.04
# sudo apt-get install libreadline-dev nettle-dev libgnutls28-dev

# Install python binding dependencies
sudo apt-get install cython3 python3-dev

# Build and install msgpack-c 1.2
sudo apt-get install cmake
wget https://github.com/msgpack/msgpack-c/releases/download/cpp-1.2.0/msgpack-1.2.0.tar.gz
tar -xzf msgpack-1.2.0.tar.gz
cd msgpack-1.2.0 && mkdir build && cd build
cmake -DMSGPACK_CXX11=ON -DMSGPACK_BUILD_EXAMPLES=OFF ..
make -j
sudo make install

#  Optional msgpack-c build instructions
sudo apt-get install build-essential libtool
git clone https://github.com/msgpack/msgpack-c.git
cd msgpack-c/
export CXXFLAGS="$CXXFLAGS -std=c++11"
./bootstrap
./configure
make
sudo make install
```

### Fedora
Msgpack-c 1.3 is currently available since **Fedora 23** in the updates-testing repo only.
For previous Fedora versions, refer to the above instructions for Debian to install msgpack-c.

```bash
# Enable the testing repo
sudo dnf config-manager --set-enabled updates-testing
# Install GnuTLS, Readline and msgpack-c
sudo dnf install readline-devel gnutls-devel msgpack-devel
# Install python binding dependencies
sudo dnf install python3-Cython python3-devel redhat-rpm-config
```

### OS X
Using CMake and a recent Clang/LLVM version is recommended on OS X.

```bash
brew install gnutls msgpack
```

## Build
### Using CMake

```bash
# clone the repo
git clone https://github.com/savoirfairelinux/opendht.git

# build and install
cd opendht
mkdir build && cd build
cmake -DOPENDHT_PYTHON=ON -DCMAKE_INSTALL_PREFIX=/usr ..
make -j
sudo make install
```
Python bindings can be disabled by running `cmake` with `-DOPENDHT_PYTHON=OFF` instead of `-DOPENDHT_PYTHON=ON`.

DHT Tools can be disabled by running `cmake` with `-DOPENDHT_BUILD_TOOLS=OFF`.

The `/usr` install prefix is optional, it helps to build projects with OpenDHT without having to add `/usr/local/lib` in `LD_LIBRARY_PATH`.

### Using Autotools

```bash
# clone the repo
git clone https://github.com/savoirfairelinux/opendht.git

# build and install
cd opendht
./autogen.sh && ./configure --prefix=/usr
make
sudo make install
```
Python bindings can be disabled by running `./configure` with the `--disable-python` option.

DHT Tools can be disabled by running `./configure` with the `--disable-tools` option.
