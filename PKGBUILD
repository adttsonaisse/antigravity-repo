# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
pkgname=antigravity
pkgver=2.42.0
pkgrel=1
pkgdesc='Google Antigravity 2.0 multi-agent orchestration platform'
arch=('x86_64')
url='https://antigravity.google/product/antigravity-2'
license=('LicenseRef-Google-Antigravity')
depends=(
  'alsa-lib'
  'at-spi2-core'
  'cairo'
  'dbus'
  'expat'
  'glib2'
  'glibc'
  'gtk3'
  'libcups'
  'libgcc'
  'libx11'
  'libxcb'
  'libxcomposite'
  'libxdamage'
  'libxext'
  'libxfixes'
  'libxkbcommon'
  'libxrandr'
  'mesa'
  'nspr'
  'nss'
  'pango'
  'systemd-libs'
)
options=('!strip' '!debug')
source=(
  "Antigravity-${pkgver}-x86_64.tar.gz::https://storage.googleapis.com/antigravity-public/antigravity-hub/2.42.0-6194469217894400/linux-x64/Antigravity.tar.gz"
  'antigravity.desktop'
  'antigravity.png'
)
sha256sums=(
  'SKIP'
  'SKIP'
  'SKIP'
)

package() {
  install -d "${pkgdir}/opt" "${pkgdir}/usr/bin" "${pkgdir}/usr/share/licenses/${pkgname}"
  cp -a "${srcdir}"/Antigravity-*/ "${pkgdir}/opt/Antigravity"
  ln -sfn /opt/Antigravity/antigravity-app "${pkgdir}/usr/bin/${pkgname}"
  ln -sfn /opt/Antigravity/LICENSE.electron.txt -t "${pkgdir}/usr/share/licenses/${pkgname}"
  ln -sfn /opt/Antigravity/LICENSES.chromium.html -t "${pkgdir}/usr/share/licenses/${pkgname}"
  install -Dm644 "${srcdir}/antigravity.desktop" "${pkgdir}/usr/share/applications/${pkgname}.desktop"
  install -Dm644 "${srcdir}/antigravity.png" "${pkgdir}/usr/share/pixmaps/${pkgname}.png"
}
