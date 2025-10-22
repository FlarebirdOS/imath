pkgname=imath
pkgver=3.2.2
pkgrel=2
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
sha256sums=(0f5a783b424f374e6f27ec8b0c73130e89b08814ac8fa2e84fd7fe0b05862c53)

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

