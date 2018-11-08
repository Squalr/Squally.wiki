grab a copy of https://github.com/ValveSoftware/steam-runtime
```
cd /tmp;
git clone git@github.com:ValveSoftware/steam-runtime.git
cd steam-runtime;
git clone --recurse-submodules git@github.com:zcanann/Squally.git
./setup_chroot.sh --i386
./setup_chroot.sh --amd64
```
Install a newer version of cmake
```
schroot --chroot steamrt_scout_i386
version=3.12
build=3
wget https://cmake.org/files/v$version/cmake-$version.$build.tar.gz --no-check-certificate
tar -xzvf cmake-$version.$build.tar.gz
cd cmake-$version.$build/
./bootstrap
make -j4
sudo make install
cmake --version

```
```
schroot --chroot steamrt_scout_amd64
version=3.12
build=3
wget https://cmake.org/files/v$version/cmake-$version.$build.tar.gz --no-check-certificate
tar -xzvf cmake-$version.$build.tar.gz
cd cmake-$version.$build/
./bootstrap
make -j4
sudo make install
cmake --version

```
Build Squally executable
```
cd ../Squally
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX=/tmp/steam-runtime/Squally/

```



