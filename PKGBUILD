# Maintainer: Ayush Kumar Gupta <gt-ayush@outlook.com>

pkgname=blackarts-sddm-theme
pkgver=$(date +"%Y%m%d")
pkgrel=1
pkgdesc="Blackarts SDDM login screen theme"
arch=('any')
url="https://github.com/gt-ayush/blackarts-sddm-theme"
license=('GPL3')
depends=('sddm')
source=("$pkgname::git+file://$PWD")
sha256sums=('SKIP')

package() {
    cd "$srcdir/$pkgname"
    install -dm755 "$pkgdir/usr/share/sddm/themes"
    cp -a blackarts "$pkgdir/usr/share/sddm/themes/"
}
