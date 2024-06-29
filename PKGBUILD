# Maintainer: Philip Müller <philm[at]manjaro[dog]org>
# Contributor: artoo <artoo@manjaro.org>
# Contributor: anex <assassin.anex[@]gmail.com>

pkgname=(
  'manjaro-live-base'
#  'manjaro-live-openrc'
  'manjaro-live-systemd'
  'manjaro-live-skel'
  'manjaro-live-portable-efi'
)
pkgbase=manjaro-live
pkgver=20240214
pkgrel=2
pkgdesc="Manjaro Linux live session"
arch=('any')
url="https://gitlab.manjaro.org/tools/development-tools/manjaro-tools-livecd"
license=('GPL-3.0-or-later')
makedepends=('git')
_commit=503a60fb5f022f9d9d78506f9f1bc0fad35dac31
source=("git+https://gitlab.manjaro.org/tools/development-tools/manjaro-tools-livecd.git#commit=${_commit}")
sha256sums=('70c78d437d3a7a1a5a61a483d6bffdcd4a07006304d4a8ffe9814c4a5f5cac36')

pkgver() {
  git show -s --date=format:'%Y%m%d' --format=%cd
}

build() {
  cd manjaro-tools-livecd
  make PREFIX='/usr'
}

package_manjaro-live-base() {
  pkgdesc="Manjaro Linux live base scripts"
  depends=('manjaro-tools-base')

  cd manjaro-tools-livecd
  make PREFIX='/usr' DESTDIR="${pkgdir}" install_base
}

package_manjaro-live-openrc() {
  pkgdesc="Manjaro Linux live openrc init scripts"
  depends=('openrc' 'manjaro-live-base')

  cd manjaro-tools-livecd
  make PREFIX='/usr' DESTDIR="${pkgdir}" install_rc
}

package_manjaro-live-systemd() {
  pkgdesc="Manjaro Linux live systemd units"
  depends=('systemd' 'manjaro-live-base')

  cd manjaro-tools-livecd
  make PREFIX='/usr' DESTDIR="${pkgdir}" install_sd
}

package_manjaro-live-skel() {
  pkgdesc="Manjaro Linux live session autostart items"

  cd manjaro-tools-livecd
  make PREFIX='/usr' DESTDIR="${pkgdir}" install_xdg
}

package_manjaro-live-portable-efi() {
  pkgdesc="Manjaro Linux live session portable efi settings"
  depends=('grub')

  cd manjaro-tools-livecd
  make PREFIX='/usr' DESTDIR="${pkgdir}" install_portable_efi
}
