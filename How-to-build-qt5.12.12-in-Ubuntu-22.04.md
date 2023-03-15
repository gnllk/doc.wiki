## step 1 
`sudo apt-get install build-essential git wget`

`wget https://download.qt.io/archive/qt/5.12/5.12.12/single/qt-everywhere-src-5.12.12.tar.xz`

`tar -xvf qt-everywhere-src-5.12.12.tar.xz`

## step 2
`mkdir build`

`cd build`

`gedit qt-config.sh`

`export PATH=$PATH:/home/[yourName]/Apps/gcc-linaro-7.5.0-2019.12-x86_64_aarch64-linux-gnu/bin`
`../qt-everywhere-src-5.12.12/configure -release -shared -opensource -confirm-license -make libs -optimized-qmake -pch -sql-sqlite -qt-libjpeg -qt-libpng -qt-zlib -no-sse2 -no-cups -no-glib -no-xcb -no-separate-debug-info -nomake examples -nomake tools -nomake tests -no-iconv -no-dbus -no-opengl -prefix ~/Apps/Qt5.12.12_gcc7.5.0_linux_arm64_shared -xplatform linux-aarch64-gnu-g++`

`./qt-config.sh `


if error: ‘numeric_limits’ is not a member of ‘std’

open relative file and add `#include \<limits\>`

## step 3
after config done and run:

`sudo ln -s /usr/bin/python3 /usr/bin/python`

`export PATH=$PATH:/home/[yourName]/Apps/gcc-linaro-7.5.0-2019.12-x86_64_aarch64-linux-gnu/bin`

`gmake  && gmake install`
