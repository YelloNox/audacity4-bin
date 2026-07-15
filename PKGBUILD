# Maintainer: Ash <xash at riseup d0t net>
# Contributor: YelloNox <contact at yello d0t page>
pkgname=audacity4-bin
pkgver=4.0.0_beta.2
pkgrel=1
pkgdesc="Audacity 4 Beta 2 (AppImage)"
arch=('x86_64')
url="https://github.com/audacity/audacity"
license=('GPL-3.0-or-later')
options=('!strip')
_upstream_ver=$(echo "Audacity_${pkgver//_/-}" | sed 's/\(.*\)\./\1-/')
_upstream_pkg_ver=$(echo "Audacity_${pkgver//_/-}" | sed 's/\.\([^.]*\)$/\1/')
_appimage="Audacity-${_upstream_ver}-$CARCH.AppImage"
source=("${_appimage}::https://github.com/audacity/audacity/releases/download/${_upstream_ver}/${_upstream_pkg_ver}-$CARCH.AppImage"
        "${pkgname}.desktop")
sha256sums=('1cbe9ca78593ba3b2f29066f4cae5b85d871cfefb3cb3bae912b7d236a071ac4' # Package
			'2311ca5215264c312404414f4240182c1000d44d78723e8494cd2d47bb5e425d' # audacity4-beta-bin.desktop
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
