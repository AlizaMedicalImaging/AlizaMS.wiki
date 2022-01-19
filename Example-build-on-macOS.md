# Example build Aliza MS on macOS (native)

Requirements
* Xcode 12 or newer
* cmake


## Qt

Qt6 (6.2 or newer) is recommended.

## ITK

cd $HOME

mkdir itk

cd itk

git clone -b v5.2.1 https://github.com/InsightSoftwareConsortium/ITK

mkdir build

cd build

/Applications/CMake.app/Contents/bin/cmake -DBUILD_TESTING:BOOL=OFF -DCMAKE_BUILD_TYPE:STRING=Release ../ITK

make -j4

## Build Aliza MS

cd $HOME

mkdir alizams

cd alizams

git clone -b v1.7.4 https://github.com/AlizaMedicalImaging/AlizaMS.git

mkdir build

cd build

export PATH = _path to Qt6 bin folder_:$PATH

/Applications/CMake.app/Contents/bin/cmake -DALIZA_QT_VERSION:STRING=6 -DCMAKE_BUILD_TYPE:STRING=Release -DITK_DIR:PATH="/Users/_your user name_/itk/build" ../AlizaMS

make -j4

macdeployqt AlizaMS.app
