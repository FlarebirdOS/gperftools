pkgname=gperftools
pkgver=2.17.2
pkgrel=1
pkgdesc="Fast, multi-threaded malloc and nifty performance analysis tools"
arch=('x86_64')
url="https://github.com/gperftools/gperftools"
license=('BSD-3-Clause')
depends=(
    'gcc-libs'
    'glibc'
    'libunwind'
)
makedepends=(
    'asciidoctor'
    'git'
)
source=(git+ssh://git@github.com/gperftools/gperftools.git#tag=${pkgname}-${pkgver})
sha256sums=(e70ae03c0f4f3d564077720a7758fe86e3d26e632ec8261dd8a24f1c3d8bda1f)

prepare() {
    cd ${pkgname}

    autoreconf -fi
}

build() {
    cd ${pkgname}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --enable-frame-pointers
        --enable-libunwind
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install
}
