# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
pkgname=antigravity
pkgver=2.43.0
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
  "Antigravity-${pkgver}-x86_64.tar.gz::https://storage.googleapis.com/antigravity-public/antigravity-hub/2.43.0-5263520628080640/linux-x64/Antigravity.tar.gz"
  'antigravity.desktop'
  'antigravity.png'
)
sha256sums=(
  '33bbb3033bc1eb97157d122200b7a6bfdf0b5fc50e0e55c5a3eca4b197f3b1f6'
  '0487541fc5345847f1967842f7e7ff57c91ce70293f17c81495d0bf3476e35a8'
  'b27f0e4a6f14f491ba31bb24533a1f43c677362b12a0744a53fdd09d7c785317'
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
