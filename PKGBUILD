pkgname=imath
pkgver=3.2.1
pkgrel=1
pkgdesc="A C++ and python library of 2D and 3D vector, matrix, and math operations for computer graphics"
arch=('x86_64')
url="https://www.openexr.com"
license=('BSD-3-Clause')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=(
    'boost'
    'cmake'
    'python'
    'python-numpy'
)
source=(https://github.com/AcademySoftwareFoundation/Imath/releases/download/v${pkgver}/Imath-${pkgver}.tar.gz)
sha256sums=(8e016fd33f240acacd457fcf9a2a0473e68aed57897fa4e27bc02a278aab23f8)

build() {
    cd Imath-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D PYTHON=ON
        -D PYTHON_INSTALL_DIR=$(python3 -c "import sysconfig; print(sysconfig.get_paths()['purelib'])")
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd Imath-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

