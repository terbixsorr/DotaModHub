pkgname=dotamodhub
pkgver=1.6.1
pkgrel=1
pkgdesc='Dota 2 mod catalog and desktop manager'
arch=('any')
license=('MIT')
depends=('electron43' 'procps-ng' 'libarchive')

package() {
  cd "$startdir"
  local dest="$pkgdir/usr/share/dotamodhub"
  install -d "$dest"
  cp -r assets audio data "$dest/"
  install -m644 package.json main.js preload.js app.js anime.min.js tailwind.cdn.js index.html style.css icon.jpg "$dest/"
  install -Dm755 arch/dotamodhub "$pkgdir/usr/bin/dotamodhub"
  install -Dm644 arch/dotamodhub.desktop "$pkgdir/usr/share/applications/dotamodhub.desktop"
}
