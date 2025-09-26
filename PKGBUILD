pkgname=libyuv
pkgver=r2881+5b22f31c
pkgrel=1
pkgdesc="Library for YUV scaling"
arch=('x86_64')
url="https://chromium.googlesource.com/libyuv/libyuv/"
license=('BSD-3-Clause')
depends=(
    'gcc-libs'
    'libjpeg-turbo'
)
makedepends=(
    'cmake'
    'git'
)
source=(git+ssh://git@github.com/lemenkov/libyuv.git#commit=5b22f31cb5d39c1309a589f148678c2a217e75db
    libyuv-5b22f31cb5d39c1309a589f148678c2a217e75db.patch)
sha256sums=(26c197412a2154c0a10c507786fe02dd94e86d90b087b810065ec57e38cdf557
    0ec2d8f0ac5e372410accbd000a8a0b5600f4f198c3ee03675ad144ca4931350)

pkgver() {
    cd ${pkgname}

    printf "r%s+%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}

prepare() {
    cd ${pkgname}

    patch -Np1 -i ${srcdir}/libyuv-5b22f31cb5d39c1309a589f148678c2a217e75db.patch
}

build() {
    cd ${pkgname}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D LIB_SUFFIX=64
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
