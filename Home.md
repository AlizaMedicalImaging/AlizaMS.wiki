# Example how to build Aliza MS on Linux


Requirements: git, cmake, C++ compiler (e.g. GCC), make, Qt, ITK, MDCM
To use Qt4 edit CMakeLists.txt and set USE_QT_V_5 to false, Qt5 is default.


## ITK

cd $HOME

mkdir itk

cd itk

git clone https://github.com/InsightSoftwareConsortium/ITK.git

mkdir build

cd build

cmake -DBUILD_TESTING:BOOL=OFF -DCMAKE_BUILD_TYPE:STRING=Release ../ITK

make


## MDCM


cd $HOME

mkdir mdcm

cd mdcm

git clone https://github.com/AlizaMedicalImaging/MDCM.git

mkdir build

cd build

cmake -DCMAKE_BUILD_TYPE:STRING=Release ../MDCM

make


## Qt5

If Qt is from distribution (look for development packages) nothing special should be done usually, otherwise check Qt web-sites for instructions
how to install binary version or build Qt from source. If using custom Qt set PATH to Qt's bin folder and evtl. LD_LIBRARY_PATH to Qt's lib folder
before running cmake for Aliza MS.

## Aliza MS

cd $HOME

mkdir alizams

cd alizams

git clone hhttps://github.com/AlizaMedicalImaging/AlizaMS.git

mkdir build

cd build

cmake -DCMAKE_BUILD_TYPE:STRING=Release -DCMAKE_SKIP_RPATH:BOOL=ON -DITK_DIR:STRING=/home/r/itk/build -DMDCM_DIR:STRING=/home/r/mdcm/build ../AlizaMS/alizams

make





Note: it is also possible to use cmake GUI 'cmake-gui' (without arguments)

Note: may be -DCMAKE_SKIP_RPATH:BOOL=ON option is required for distribution and might be better to skip for local build

Note: 'make' accepts -j<threads> argument to build using several cores, e.g. 'make -j4'
