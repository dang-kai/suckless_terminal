# Maintainer: Kai Dang
pkgname=st-dk
pkgver=0.9.2
pkgrel=2
pkgdesc='st is a simple terminal implementation for X.'
arch=('i686' 'x86_64' 'armv7h' 'aarch64')
url='http://https://st.suckless.org/'
license=('MIT')
depends=('ttf-inconsolata' 'ttf-inconsolata-go-nerd' 'ttf-adobe-chinese-fonts' 'fontconfig' 'freetype2' 'libxft')
source=(README.terminfo.rst arg.h config.mk Makefile st.c st.info win.h config.def.h LICENSE README st.1 st.h x.c)
sha256sums=('95be3197f7de77a0fe2e4f527202e17e910ee24e1ed6bc39beb320a1304bb7e1' 'SKIP' 'SKIP' 'SKIP' 'SKIP' 'SKIP' 'SKIP' 'SKIP' 'SKIP' 'SKIP' 'SKIP' 'SKIP' 'SKIP')
provides=('st')
conflicts=('st')

build()
{
    make clean
    make X11INC=/usr/include/X11 X11LIB=/usr/lib/X11
}

package()
{
    local shrdir="$pkgdir/usr/share"
    make PREFIX=/usr DESTDIR="$pkgdir" install
    install -D -m 0644 -t "$shrdir/licenses/$pkgname" "LICENSE"
    install -D -m 0644 -t "$shrdir/doc/$pkgname" "README" README.terminfo.rst
    install -D -m 0644 -t "$shrdir/$pkgname" "st.info"
}
