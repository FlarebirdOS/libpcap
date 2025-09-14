pkgname=libpcap
pkgver=1.10.5
pkgrel=1
pkgdesc="A system-independent interface for user-level packet capture"
arch=('x86_64')
url="https://www.tcpdump.org"
license=('BSD-3-Clause')
depends=(
    'bash'
    'glibc'
    'libnl'
)
makedepends=(
    'bluez'
    'dbus'
)
source=(https://www.tcpdump.org/release/${pkgname}-${pkgver}.tar.gz)
sha256sums=(37ced90a19a302a7f32e458224a00c365c117905c2cd35ac544b6880a81488f0)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --enable-ipv6
        --enable-bluetooth
        --enable-usb
        --with-libnl
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    sed -i '/INSTALL_DATA.*libpcap.a\|RANLIB.*libpcap.a/ s/^/#/' Makefile

    make DESTDIR=${pkgdir} install
}

