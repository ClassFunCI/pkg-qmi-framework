# Maintainer: Xilin Wu <sophon@radxa.com>

pkgname=qmi-framework
pkgver=0.1.3
pkgrel=1
pkgdesc='Qualcomm Messaging Interface (QMI) Framework libraries'
arch=('aarch64')
url='https://github.com/quic/qmi-framework'
license=('BSD-3-Clause')
depends=('glibc')
makedepends=('autoconf' 'automake' 'libtool' 'linux-api-headers' 'git')
conflicts=('qcom-qmi-framework-bin')
source=("$pkgname::git+https://github.com/quic/qmi-framework.git#tag=v$pkgver"
        'add-pkgconfig-support.patch')
sha256sums=('SKIP'
            '089e0bbd1d6f35b9162f9b5ac20758c84625af153ac79d00d74e03ba9139f2cc')

prepare() {
    cd "$pkgname"
    git reset --hard HEAD
    git clean -fd
    patch -Np1 -i "$srcdir/add-pkgconfig-support.patch"
}

build() {
    cd "$pkgname"
    sh autogen.sh
    ./configure --prefix=/usr --libdir=/usr/lib
    make
}

package() {
    cd "$pkgname"
    make DESTDIR="$pkgdir" install
    install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
