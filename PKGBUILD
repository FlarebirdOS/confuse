pkgname=confuse
pkgver=3.3
pkgrel=1
pkgdesc="C-library for parsing configuration files"
arch=('x86_64')
url="https://github.com/libconfuse/libconfuse"
license=('ISC')
depends=('glibc')
options=('!emptydirs')
source=(https://github.com/libconfuse/libconfuse/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(3a59ded20bc652eaa8e6261ab46f7e483bc13dad79263c15af42ecbb329707b8)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --enable-shared
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
