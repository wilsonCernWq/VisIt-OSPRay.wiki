# Note for Installing VisIt 
## [Theta Supercomputer](https://www.alcf.anl.gov/theta)

Theta, a 11.69 petaflops system based on the second-generation Intel® Xeon Phi™ processor, is enabling breakthrough computational science and engineering research, while providing a platform to help ALCF users transition their applications to the new Intel Xeon Phi architecture.

Designed in collaboration with Intel and Cray, Theta serves as a stepping stone to the ALCF's next leadership-class supercomputer, Aurora. Theta is a massively parallel, many-core system based on Intel processors and interconnect technology, a new memory architecture, and a Lustre-based parallel file system, all integrated by Cray’s HPC software stack.

The system is equipped with 4,392 nodes, each containing a 64 core processor with 16 gigabytes (GB) of high-bandwidth in-package memory (MCDRAM), 192 GB of DDR4 RAM, and a 128 GB SSD. Theta’s initial parallel file system is 10 petabytes.

Theta has several features that allow scientific codes to achieve higher performance, including:
* High-bandwidth MCDRAM (300 - 450 GB/s depending on memory and cluster mode), with many applications running entirely in MCDRAM or using it effectively with DDR4 RAM
* Improved single thread performance
* Potentially much better vectorization with AVX-512
* Large total memory per node

## Theta System Configuration
| Item                       | Information                                   |
| -------------------------- |:---------------------------------------------:|
| Architecture               | Cray XC40                                     |
| Processor                  | 1.3 GHz Intel Xeon Phi 7230 SKU with 64 cores |
| Racks                      | 24                                            |
| Nodes                      | 4,392                                         |
| Cores/node                 | 64                                            |
| Total cores                | 281,088                                       |
| Memory/node                | 192 GB                                        |
| High bandwidth memory/node | 16 GB                                         |

## Setting the Environment

Theta is a [Cray XC40](https://www.alcf.anl.gov/user-guides/xc40-machine-overview) and consists of several types of nodes with different architectures: **login nodes** (Intel Haswell E5-2698 v3) for editing code, building code, and submitting jobs; **mom nodes** (Intel Broadwell E5-2695 v4) for runing the Cobalt scheduler and executing the user batch scripts; **compute node** (Intel Knights Landing 7230) for running jobs. Because the client-server mode of VisIt allows users to launch **mdserver** on login nodes and **engine** on compute nodes, we need to either compile them separately using different profiles or we force the nodes to use the same profile everywhere. For the sake of simplicity, we choose the second method and simply run everytime before everything:
```bash
module unload craype-mic-knl 
module load   craype-haswell
```

Then we need to switch the programming environment to GNU
```bash
module unload PrgEnv-cray
module unload PrgEnv-intel
module load   PrgEnv-gnu
module load   gcc 
```

After that we can load some extra libraries for example CMake, ISPC and embree
```bash
module load   cmake/3.9.1
module load   ispc
source /home/qiwu/software/embree-2.15.0.x86_64.linux/embree-vars.sh
```

Finally we must fix some environmental variables because Theta uses Cray Wrappers for compilation 
```bash
export CRAYPE_LINK_TYPE=dynamic
export MPICH_MAX_THREAD_SAFETY=multiple
export CC=$(which cc)
export CXX=$(which CC)
export FC=$(which ftn)
export PAR_INCLUDE="-I/opt/cray/pe/mpt/7.6.3/gni/mpich-gnu/5.1/include"
export PAR_COMPILER=cc
export PAR_COMPILER_CXX=CC
```

In this note I also want to define the installing directory for all the third-party libraries for future usages
```bash
export VISIT_LOCAL_THIRDPARTY=$HOME/software/VisIt/theta/visit
export VISIT_LOCAL_ARCH=linux-x86_64_cc
```

The complete file can be found here. We need to source this file everytime we compile VisIt or related third-party libraries.

## Manually Compile Third-Party Libraries
In order to make MPI jobs being executed correctly, we need to force libraries to be compiled with the Cray compiler wrappers. Therefore we have to manually configure some third-party libraries for VisIt. However we can use the `build_visit` script to download all the source codes first
```bash
# setup environment
source ${ROOT}/../theta/setenv.theta.sh
# get building script
wget -O build_visit http://visit.ilight.com/svn/visit/trunk/src/svn_bin/build_visit
# download thirdparty libraries
bash ./build_visit --no-visit                           \
    --makeflags -j24 --cc ${CC} --cxx ${CXX} --fc ${FC} \
    --slivr --parallel --fortran --mesa                 \
    --thirdparty-path $(pwd)/visit --download-only --no-hostconf
```

### CMake (Optional) ###
We can install a CMake in the third-party directory following the documentation provided by Cray.
```bash
#!/bin/sh
source $HOME/software/VisIt/theta/setenv.theta.sh
INSTALLDIR=$VISIT_LOCAL_THIRDPARTY/cmake/3.8.1/$VISIT_LOCAL_ARCH
echo "Install Directory: $INSTALLDIR"
tar zxf cmake-$VERSION.tar.gz
cd cmake-$VERSION
CC=gcc CXX=g++ ./bootstrap --prefix=$INSTALLDIR
gmake -j24 install
```

### Mesa ###
Assuming we already have the Mesa source code downloaded, we can just install mesa using the following script:
```bash
#!/bin/bash
# Setup Environment
source $HOME/software/VisIt/theta/setenv.theta.sh
# Extract Source Code
INSTALLDIR=$VISIT_LOCAL_THIRDPARTY/mesa/7.10.2/$VISIT_LOCAL_ARCH
tar xzf MesaLib-7.10.2.tar.gz
# Configure Mesa
cd Mesa-$VERSION
./configure cross_compiling=yes CC=cc CXX=CC FTN=ftn \
    CFLAGS=" -O2  -m64 -fPIC  -fPIC -DGLX_USE_TLS"   \
    CXXFLAGS=" -O2  -m64 -fPIC -fPIC -DGLX_USE_TLS"  \
    --prefix=$INSTALLDIR                             \
    --without-demos --with-driver=osmesa             \
    --disable-gallium --with-max-width=16384         \
    --with-max-height=16384 --enable-glx-tls         \
    --disable-glw --disable-glu --disable-egl
# Install
make -j24
make install
```

### IceT ###
We can use `build_visit` script to compile IceT. However we need to modify the `bv_support/bv_icet.sh` a little bit. For example I added an `ICET_EXTRA_ARGS` for providing extra CMake arguments.
```diff
diff bv_support/bv_icet.sh scripts/bv_icet.sh 
260c260
<         -DBUILD_TESTING:BOOL=OFF\
---
>         -DBUILD_TESTING:BOOL=OFF ${ICET_EXTRA_ARGS} \
```

Then we can run the following commands to install IceT,
```bash
#!/bin/bash
# Setup Environment
source $HOME/software/VisIt/theta/setenv.theta.sh
# Compile IceT
export MESA_FILE=MesaLib-7.10.2.tar.gz
export MESA_VERSION=7.10.2
export MESA_BUILD_DIR=Mesa-7.10.2
export ICET_EXTRA_ARGS=${ICET_EXTRA_ARGS}" -DBUILD_SHARD_LIBS=ON"
export ICET_EXTRA_ARGS=${ICET_EXTRA_ARGS}" -DCMAKE_CXX_COMPILER=CC -DCMAKE_C_COMPILER=cc"
export ICET_EXTRA_ARGS=${ICET_EXTRA_ARGS}" -DMPI_CXX_COMPILER=CC   -DMPI_C_COMPILER=cc "
bash ./build_visit --no-visit --no-thirdparty --stdout         \
    --makeflags -j24 --cc cc --cxx CC --fortran --cmake --icet \
    --no-hostconf --thirdparty-path $VISIT_LOCAL_THIRDPARTY
```

### VTK ###
We can also use `build_visit` script to install VTK. Because we want to link our VTK to the Mesa we built, we have to always build Mesa before VTK.

```bash
#!/bin/bash

source $HOME/software/VisIt/theta/setenv.theta.sh

TOOLDIR=$(pwd)/VTK-6.1.0-build
INSTALLDIR=$VISIT_LOCAL_THIRDPARTY/vtk/6.1.0/$VISIT_LOCAL_ARCH

mkdir -p VTK-6.1.0-build
cp VTK-6.1.0-CompileTools/* VTK-6.1.0-build

export MESA_FILE=MesaLib-7.10.2.tar.gz
export MESA_VERSION=7.10.2
export MESA_BUILD_DIR=Mesa-7.10.2
export VTK_EXTRA_OPTIONS=" "\
" -DCMAKE_CXX_COMPILER=CC "\
" -DCMAKE_C_COMPILER=cc "\
" -DMPI_CXX_COMPILER=CC "\
" -DMPI_C_COMPILER=cc "\
" -DVTKCompileTools_DIR:PATH=${TOOLDIR} "

bash ./build_visit --no-visit --stdout \
    --makeflags -j24 --cc cc --cxx CC  \
    --vtk --mesa --cmake               \
    --no-hostconf                      \
    --thirdparty-path $VISIT_LOCAL_THIRDPARTY
```

### QT ###
Similarly we can build Qt using the same way. 
```bash
#!/bin/bash

source $HOME/software/VisIt/theta/setenv.theta.sh

export MESA_FILE=MesaLib-7.10.2.tar.gz
export MESA_VERSION=7.10.2
export MESA_BUILD_DIR=Mesa-7.10.2

module unload craype-mic-knl 
module load   craype-haswell
bash ./build_visit --no-visit --no-thirdparty --stdout \
    --makeflags -j24 --cc cc --cxx CC                  \
    --fortran --cmake                                  \
    --qt                                               \
    --no-hostconf --thirdparty-path $VISIT_LOCAL_THIRDPARTY
```

### Python ###
Finally we need to build Python without `xalt`
```bash
#!/bin/bash

source $HOME/software/VisIt/theta/setenv.theta.sh

VERSION=2.7.11
INSTALLDIR=$VISIT_LOCAL_THIRDPARTY/python/$VERSION/$VISIT_LOCAL_ARCH

export MESA_FILE=MesaLib-7.10.2.tar.gz
export MESA_VERSION=7.10.2
export MESA_BUILD_DIR=Mesa-7.10.2

module unload xalt
bash ./build_visit --no-visit --no-thirdparty  \
    --stdout --makeflags -j24 --cc cc --cxx CC \
    --fortran --cmake                          \
    --python                                   \
    --no-hostconf --thirdparty-path $VISIT_LOCAL_THIRDPARTY
module load xalt
```

### Generate Configure File ###
Finally after all the libraries are installed, we can generate the host-config file using
```
#!/bin/bash

ROOT=$(pwd)
BUILDDIR=${ROOT}/thirdparty
INSTALLDIR=${ROOT}/visit

mkdir -p ${BUILDDIR}
cd ${BUILDDIR}

# setup environment
source ${ROOT}/setenv.theta.sh
bash ./build_visit --no-visit \
    --makeflags -j24 --cc ${CC} --cxx ${CXX} --fc ${FC} \
    --slivr --parallel --fortran --mesa \
    --thirdparty-path ${INSTALLDIR};

mv $(hostname).cmake theta.cmake
```
## Compile OSPRay
```bash

#!/bin/bash

module unload craype-haswell
module load   craype-mic-knl 

mkdir -p /home/qiwu/software/ospray/build/theta
cd /home/qiwu/software/ospray/build/theta

cmake \
    -DCMAKE_CXX_COMPILER=CC \
    -DCMAKE_C_COMPILER=cc \
    -DMPI_CXX_COMPILER=CC \
    -DMPI_C_COMPILER=cc \
    -DOSPRAY_MODULE_MPI=ON \
    -DOSPRAY_MODULE_VISIT=ON \
    -Dembree_DIR=/home/qiwu/software/embree-2.15.0.x86_64.linux \
    -DTBB_ROOT=/home/qiwu/software/tbb2017_20170412oss \
    -DCMAKE_INSTALL_PREFIX=/home/qiwu/software/ospray/install/theta \
    -DOSPRAY_ENABLE_APPS=OFF \
    -DOSPRAY_MODULE_VISIT_APPS=OFF \
    /home/qiwu/software/ospray/src

make -j24 install

module unload craype-mic-knl 
module load   craype-haswell
```

## Compile VisIt
If you are normally building VisIt, there are only two things you need to modify. First in the generated hist-config file, you need to add `VISIT_OPTION_DEFAULT(VISIT_USE_GLEW OFF TYPE BOOL)` to disable GLEW. Second you need to run CMake for VisIt with extra arguments
```bash
cmake \
    -DCMAKE_BUILD_TYPE:STRING="Release" \
    -DCMAKE_C_COMPILER=$(which cc) \
    -DCMAKE_CXX_COMPILER=$(which CC) \
    -DMPI_C_COMPILER=$(which cc) \
    -DMPI_CXX_COMPILER=$(which CC) \
    -DTEST_BIG_ENDIAN=0 \
    -DVISIT_CXX_COMPILER:FILEPATH="CC" \
    -DVISIT_CXX_FLAGS:STRING="" \
    -DVISIT_C_COMPILER:FILEPATH="cc" \
    -DVISIT_C_FLAGS:STRING="" \
    -DVISIT_INSTALL_THIRD_PARTY:BOOL="ON" \
    -DVISIT_PARALLEL:BOOL="ON" \
    -DVISIT_SLIVR:BOOL="ON" \
    -DVISIT_CONFIG_SITE=${ROOT}/thirdparty/theta.modified.cmake \
    ${ROOT}/visit-trunk/src && make -j24
```

If you want to build VisIt with OSPRay, you can download this repository in for example `/home/qiwu/software/VisIt/changes` and run the following script

```bash
#!/bin/bash

source $HOME/software/VisIt/theta/setenv.theta.sh

ROOT=$(pwd)

# --- Download visit source (to be done)
# mkdir ${ROOT}/visit-trunk
# cd ${ROOT}/visit-trunk
# svn co http://visit.ilight.com/svn/visit/trunk/src/ src-theta
# svn up -r31812

# --- Patch config file
cp ${ROOT}/thirdparty/theta.cmake \
    ${ROOT}/thirdparty/theta.modified.cmake
cat >> ${ROOT}/thirdparty/theta.modified.cmake << EOF
##
## Special
##
VISIT_OPTION_DEFAULT(VISIT_USE_GLEW              OFF TYPE BOOL)
##
## OSPRay
## -- VTK 6.1.0 forces to use python 2.7.6, need to manually change it
## -- recommend to remove tbb libraries inside embree and ospray binary folder
##                                                                             
SET(OSPRAY_USE_EXTERNAL_EMBREE ON)
SET(ospray_DIR /home/qiwu/software/ospray/install/theta/lib64/cmake/ospray-1.4.1)
SET(embree_DIR /home/qiwu/software/embree-2.15.0.x86_64.linux)
VISIT_OPTION_DEFAULT(VISIT_OSPRAY ON TYPE BOOL)
##
## PIDX
##
SET(PIDX_DIR /home/qiwu/software/PIDX/install/theta)
EOF

# --- Download visit patch file
# cd ${ROOT}
# git clone https://bitbucket.org/WilsonOverCloud/visit-pascal-volumerendering.git changes 

# --- Apply patch
CHANGEDIR=/home/qiwu/software/VisIt/changes
cd ${CHANGEDIR}
git checkout trunk
git pull origin trunk
cd ${ROOT}
bash ${CHANGEDIR}/deploy.sh ${ROOT}/visit-trunk/src "source"
bash ${CHANGEDIR}/deploy.sh ${ROOT}/visit-trunk/src "cmake"
# cp -v /home/qiwu/software/VisIt/changes/exclude/diff/theta/pidx_idx_io.cpp \
#     ${ROOT}/visit-trunk/src/databases/IDX

# --- Make visit
mkdir -p ${ROOT}/visit-trunk/build
cd ${ROOT}/visit-trunk/build
rm -fr CMakeCache.txt CMakeFiles/
cmake \
    -DCMAKE_BUILD_TYPE:STRING="Release" \
    -DCMAKE_C_COMPILER=$(which cc) \
    -DCMAKE_CXX_COMPILER=$(which CC) \
    -DMPI_C_COMPILER=$(which cc) \
    -DMPI_CXX_COMPILER=$(which CC) \
    -DTEST_BIG_ENDIAN=0 \
    -DVISIT_CXX_COMPILER:FILEPATH="CC" \
    -DVISIT_CXX_FLAGS:STRING="" \
    -DVISIT_C_COMPILER:FILEPATH="cc" \
    -DVISIT_C_FLAGS:STRING="" \
    -DVISIT_INSTALL_THIRD_PARTY:BOOL="ON" \
    -DVISIT_PARALLEL:BOOL="ON" \
    -DVISIT_SLIVR:BOOL="ON" \
    -DVISIT_CONFIG_SITE=${ROOT}/thirdparty/theta.modified.cmake \
    ${ROOT}/visit-trunk/src && make -j24 -B || exit

# add customer launcher
cp -v /home/qiwu/software/VisIt/changes/exclude/diff/theta/customlauncher ${ROOT}/visit-trunk/build/bin
```
### Running VisIt

Every time we run VisIt, we also need to setup some environmental variables

If you are not using the OSPRay renderer, you can simply run the following commands
```bash
    # fix library pathes
    export LIBRARY_PATH=${LIBRARY_PATH}:/home/qiwu/software/VisIt/theta/visit/vtk/6.1.0/linux-x86_64_cc/lib:/home/qiwu/software/PIDX/install/theta/lib
    export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/home/qiwu/software/VisIt/theta/visit/vtk/6.1.0/linux-x86_64_cc/lib:/home/qiwu/software/PIDX/install/theta/lib
    # setup environment for VisIt
    module swap craype-mic-knl craype-haswell
    module swap PrgEnv-intel PrgEnv-gnu
    export CRAYPE_LINK_TYPE=dynamic
    export MPICH_MAX_THREAD_SAFETY=multiple
```

If you are using OSPRay, you might need some extra commands
```bash
    module load ispc
    source /home/qiwu/software/embree-2.15.0.x86_64.linux/embree-vars.sh 
    export I_MPI_PIN_DOMAIN=omp
    export KMP_AFFINITY=verbose,granularity=core,compact,1,0
    export CRAY_OMP_CHECK_AFFINITY=TRUE
    export OMP_NUM_THREADS=256
    export OSPRAY_THREADS=64
```

### Custom-Launcher
In order to run the client-server mode currently, we need to put a `customlauncher` file in the `bin` directory of VisIt. A modified [`customlauncher`](https://github.com/wilsonCernWq/VisIt-OSPRay/blob/master/exclude/diff/theta/customlauncher) has already been provided.