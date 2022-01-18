# Build Aliza MS on macOS (native)

Requirements
* XCode 12 or newer
* cmake


## Qt

Qt6 (6.2 or newer) is recommended. Download and install (easy) or build.

## ITK

cd $HOME

mkdir itk

cd itk

git clone -b v5.2.1 https://github.com/InsightSoftwareConsortium/ITK

(or download a release and extract)

mkdir build

cd build

/Applications/CMake.app/Contents/bin/cmake -DBUILD_TESTING:BOOL=OFF -DCMAKE_BUILD_TYPE:STRING=Release ../ITK

make -j4

## Build Aliza MS

cd $HOME

mkdir alizams

cd alizams

git clone -b v1.7.4 https://github.com/AlizaMedicalImaging/AlizaMS.git

(or download a release and extract)

mkdir build

cd build

export PATH = path to Qt6 bin folder:$PATH

/Applications/CMake.app/Contents/bin/cmake -DALIZA_QT_VERSION:STRING=6 -DCMAKE_BUILD_TYPE:STRING=Release -DITK_DIR:PATH="/Users/your_user_name/itk/build" ../AlizaMS

make

_Note: make -jN (N = number or threads) e.g. make -j4 can be used._

Optionally run

macdeployqt AlizaMS.app

