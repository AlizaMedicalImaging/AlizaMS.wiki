#WIP

# Example how to build Aliza MS on macOS

Requirements
* XCode 12 or newer
* cmake


## Qt

## ITK

cd $HOME

mkdir itk

cd itk

git clone -b v5.2.1 https://github.com/InsightSoftwareConsortium/ITK

(or download a release)

mkdir build

cd build

cmake -DBUILD_TESTING:BOOL=OFF -DCMAKE_BUILD_TYPE:STRING=Release -DITK_USE_SYSTEM_ZLIB:BOOL=ON ../ITK

make

_Note: make -jN (N = number or threads) e.g. make -j4 can be used._

## Build Aliza MS

cd $HOME

mkdir alizams

cd alizams

git clone https://github.com/AlizaMedicalImaging/AlizaMS.git

(or download latest release and extract)

mkdir build

cd build

cmake -DCMAKE_BUILD_TYPE:STRING=Release -DALIZA_QT_VERSION:STRING=6 -DITK_DIR:STRING=$HOME/itk/build ../AlizaMS

make

_Note: make -jN (N = number or threads) e.g. make -j4 can be used._