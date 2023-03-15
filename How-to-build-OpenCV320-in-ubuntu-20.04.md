## step 1 (install depends lib & tools)
`sudo apt-get install build-essential git wget`

`sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev`

`sudo apt-get install libjpeg-dev libpng-dev libtiff-dev cmake cmake-qt-gui cmake-curses-gui`


## step 2 (download and extract)
`wget https://github.com/opencv/opencv/archive/refs/tags/3.2.0.tar.gz`

`tar -xvzf 3.2.0.tar.gz`

## step 3 (config cmake)
`cmake-gui`

## step 4 (make and make install)
`mkdir build`

`cd opencv-3.2.0`

`make && make install`