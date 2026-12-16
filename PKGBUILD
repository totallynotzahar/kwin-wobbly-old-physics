# Based on Arch Linux kwin PKGBUILD
# _mode: "old" (revert ef71b9fe, 6.8.3 feel) or "interpolate" (fixed 10ms step + lerp)
_mode=${_mode:-old}

pkgname=kwin
pkgver=6.8.4
_dirver=$(echo $pkgver | cut -d. -f1-3)
pkgrel=2.1
pkgdesc='An easy to use, but flexible, Wayland compositor (with wobblywindows high-refresh patch)'
arch=(x86_64)
url='https://kde.org/plasma-desktop/'
license=(LGPL-2.0-or-later)
depends=(
  aurorae
  breeze
  glibc
  iio-sensor-proxy
  plasma-activities
  kauth
  kcmutils
  kcolorscheme
  kconfig
  kcoreaddons
  kcrash
  kdbusaddons
  kdeclarative
  kdecoration
  kglobalaccel
  kglobalacceld
  kguiaddons
  ki18n
  kidletime
  kirigami
  kitemmodels
  knewstuff
  knighttime
  knotifications
  kpackage
  kquickcharts
  krunner
  kscreenlocker
  kservice
  ksvg
  kwayland
  kwidgetsaddons
  kwindowsystem
  kxmlgui
  lcms2
  libcanberra
  libdisplay-info
  libdrm
  libei
  libepoxy
  libevdev
  libgcc
  libinput
  libpipewire
  libqaccessibilityclient-qt6
  libstdc++
  libxcb
  libxcvt
  libxkbcommon
  mesa
  milou
  pipewire-session-manager
  libplasma
  qt6-5compat
  qt6-base
  qt6-declarative
  qt6-svg
  qt6-tools
  systemd-libs
  vulkan-icd-loader
  wayland
  xcb-util-keysyms
  xcb-util-wm
)
makedepends=(
  cmake
  extra-cmake-modules
  kdoctools
  krunner
  ninja
  plasma-wayland-protocols
  python
  vulkan-headers
  wayland-protocols
  xorg-xwayland
)
optdepends=(
  'plasma-keyboard: virtual keyboard'
)
groups=(
  plasma
)
source=(
  https://download.kde.org/stable/plasma/$_dirver/$pkgname-$pkgver.tar.xz
  https://invent.kde.org/plasma/kwin/-/commit/610e4f3b0fa4c97838f28c981321e8ec2068aef2.patch
  wobblywindows-old-physics-6.8.4.patch
  wobblywindows-interpolate-6.8.4.patch
)
sha256sums=(
  'f5aab060c861f0961b747585da631d7bd781052d5096335af2afbec535daad2b'
  '82e522e47e8eb316a6a4c75c602c32226687678d21267889bf6066900022c8f2'
  'ca255356a64bd015c7ad3bc77ee60a9e36830938642149a9651ebca574c80574'
  'b627706a6d3114ace7207f176d048c4968fc59e75857ede9bd3a835d56f8526e'
)

prepare() {
  cd $pkgname-$pkgver
  patch -Np1 -i "$srcdir/610e4f3b0fa4c97838f28c981321e8ec2068aef2.patch" # Fix screencasting regression (Arch 6.8.4-2)
  if [[ "$_mode" == "interpolate" ]]; then
    patch -Np1 -i "$srcdir/wobblywindows-interpolate-6.8.4.patch"
  else
    patch -Np1 -i "$srcdir/wobblywindows-old-physics-6.8.4.patch"
  fi
}

build() {
  cmake -G Ninja -B build -S $pkgname-$pkgver \
    -DKDE_INSTALL_LIBEXECDIR=lib \
    -DBUILD_TESTING=OFF
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
