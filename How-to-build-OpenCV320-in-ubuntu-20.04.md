## step 1 (install depends lib & tools)
`sudo apt-get install build-essential git wget`

`sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev`

`sudo apt-get install libjpeg-dev libpng-dev libtiff-dev cmake cmake-qt-gui cmake-curses-gui`


## step 2 (download and extract)
`wget https://github.com/opencv/opencv/archive/refs/tags/3.2.0.tar.gz`

`tar -xvzf 3.2.0.tar.gz`

## step 3 (config cmake)
`mkdir build`

`cmake-gui`

if error with "CMake Error at 3rdparty/ippicv/downloader.cmake:73"

oepn file ./opencv-3.2.0/3rdparty/ippicv/downloader.cmake and replace

`set(OPENCV_ICV_URL "https://raw.githubusercontent.com/opencv/opencv_3rdparty/${IPPICV_BINARIES_COMMIT}/ippicv")`

with 

`set(OPENCV_ICV_URL "https://hub.gitmirror.com/https://raw.githubusercontent.com/opencv/opencv_3rdparty/${IPPICV_BINARIES_COMMIT}/ippicv")`

## step 4 (make and make install)
gedit ./opencv-3.2.0/modules/videoio/src/cap_ffmpeg_impl.hpp

replace CODEC_FLAG_GLOBAL_HEADER with AV_CODEC_FLAG_GLOBAL_HEADER

replace AVFMT_RAWPICTURE with AVFMT_NOFILE

`cd build`

`make && sudo make install`