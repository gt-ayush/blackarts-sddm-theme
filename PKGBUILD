# Maintainer: Ayush Kumar Gupta <gt-ayush@outlook.com>
pkgname=blackarts-sddm-theme
pkgver=$(date +"%Y%m%d")
pkgrel=1
pkgdesc="Blackarts SDDM login screen theme"
arch=('any')
url="https://github.com/gt-ayush/blackarts-sddm-theme"
license=('GPL3')
source=()
sha256sums=()

package() {
    install -dm755 "${pkgdir}/usr/share/sddm/themes"
    cp -a "$startdir/blackarts" "${pkgdir}/usr/share/sddm/themes/"
}
