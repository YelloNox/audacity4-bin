# Maintainer: Ash <xash at riseup d0t net>
# Contributor: YelloNox <contact at yello d0t page>
pkgname=audacity4-bin
pkgver=4.0.2
pkgrel=3
pkgdesc="Audacity 4 (AppImage)"
arch=('x86_64')
url="https://github.com/audacity/audacity"
license=('GPL-3.0-or-later')
options=('!strip')
_upstream_ver=$(echo "Audacity-${pkgver//_/-}")
_upstream_pkg_ver=$(echo "audacity-linux-${pkgver//_/-}")
# Old SED: | sed 's/\.\([^.]*\)$/\1/')

_appimage="Audacity-${_upstream_ver}-$CARCH.AppImage"
source=("${_appimage}::https://github.com/audacity/audacity/releases/download/${_upstream_ver}/${_upstream_pkg_ver}-$CARCH.AppImage"
        "${pkgname}.desktop")
sha256sums=('a5f8787aa13cdb500a60fc013403b986776876b960cca962bc6e7fff066172f3' # Package
			'1ceef3dd89868978070bf2e111f3eb6734795cece147d72ec2739e86c5c7d996' # audacity4-bin.desktop
			)

package() {
	# Install AppImage
	install -Dm755 "$srcdir/${_appimage}" "$pkgdir/opt/$pkgname/audacity.AppImage"

	# Create /usr/bin symlink
	install -dm755 "$pkgdir/usr/bin"
	ln -s "/opt/$pkgname/audacity.AppImage" "$pkgdir/usr/bin/audacity4"

	# Install desktop file
	install -Dm644 "$srcdir/${pkgname}.desktop" "$pkgdir/usr/share/applications/${pkgname}.desktop"
}
