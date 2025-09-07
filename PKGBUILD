pkgname=xcb-util-cursor
pkgver=0.1.5
pkgrel=1
pkgdesc="XCB cursor library"
arch=('x86_64')
url="https://cgit.freedesktop.org/xcb/util-cursor"
license=('X11-distribute-modifications-variant')
depends=(
    'glibc'
    'libxcb'
    'xcb-util-image'
    'xcb-util-renderutil'
)
makedepends=('xorgproto')
source=(https://xorg.freedesktop.org/archive/individual/lib/${pkgname}-${pkgver}.tar.xz)
sha256sums=(0caf99b0d60970f81ce41c7ba694e5eaaf833227bb2cbcdb2f6dc9666a663c57)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}

