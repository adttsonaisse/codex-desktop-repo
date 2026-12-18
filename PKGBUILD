# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari .deb resmi OpenAI (ChatGPT / Codex Desktop untuk Linux).
# Tidak memakai debtap dan tidak build dari source.

pkgname=codex-desktop-bin
pkgver=26.1215.22330
pkgrel=1
pkgdesc='OpenAI Codex / ChatGPT Desktop for Linux (repack dari .deb resmi OpenAI)'
arch=('x86_64')
url='https://developers.openai.com/codex/app'
license=('LicenseRef-OpenAI-Terms')
provides=('codex-desktop' 'chatgpt')
conflicts=(
  'codex-desktop'
  'codex-desktop-git'
  'codex-desktop-linux'
  'openai-codex-desktop'
  'chatgpt-desktop-bin'
)
depends=(
  'alsa-lib'
  'at-spi2-core'
  'cairo'
  'dbus'
  'expat'
  'gcc-libs'
  'gdk-pixbuf2'
  'glib2'
  'glibc'
  'gtk3'
  'hicolor-icon-theme'
  'libcups'
  'libdrm'
  'libglvnd'
  'libnotify'
  'libusb'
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
  'openssl'
  'pango'
  'systemd-libs'
  'tpm2-tss'
  'xdg-utils'
  'xz'
)
optdepends=(
  'git: integrasi Git dan worktree'
  'vulkan-icd-loader: akselerasi Vulkan'
  'apparmor: profil AppArmor bawaan untuk binary ChatGPT'
)
backup=('etc/apparmor.d/chatgpt')
options=('!strip' '!debug')
noextract=("chatgpt_${pkgver}_amd64.deb")
source=(
  "chatgpt_${pkgver}_amd64.deb::https://persistent.oaistatic.com/codex-app-prod/linux/deb/pool/main/c/chatgpt/chatgpt_26.1215.22330_amd64.deb"
  "LicenseRef-OpenAI-Terms"
)
sha256sums=(
  '68c9d606cca4a5e961b46f9014e2675012b8fa13d73d15761d7184db125e149a'
  'ef8c2b36e6c28e95b97a5e416efcce88b45ee341074be1c8c9ebb7617515bf4c'
)

_deb="chatgpt_${pkgver}_amd64.deb"

prepare() {
  cd "$srcdir"

  # File .deb adalah arsip ar. Keluarkan control.tar.* dan data.tar.*
  bsdtar -xf "$_deb"
}

package() {
  cd "$srcdir"

  if ! compgen -G 'data.tar.*' > /dev/null; then
    echo 'data.tar.* tidak ditemukan setelah ekstraksi .deb' >&2
    return 1
  fi

  # Isi data.tar.* langsung dipindahkan ke pkgdir
  bsdtar -xf data.tar.* -C "$pkgdir"

  # Bersihkan file khusus Debian/APT jika suatu saat disertakan upstream
  rm -rf "$pkgdir/etc/apt" "$pkgdir/etc/cron.daily"

  # Semua direktori bisa dibaca/dilalui
  find "$pkgdir" -type d -exec chmod 755 {} +

  # Aset statis tidak perlu bit executable
  find "$pkgdir" -type f \( \
    -name '*.png' -o -name '*.svg' -o -name '*.desktop' -o -name '*.json' \
    -o -name '*.ico' -o -name '*.html' -o -name '*.dat' -o -name '*.pak' \
    -o -name '*.yml' -o -name '*.txt' -o -name '*.xml' \
  \) -exec chmod 644 {} +

  # Hilangkan write bit untuk group/other pada non-symlink
  find "$pkgdir" ! -type l -exec chmod go-w {} +

  # Arch Linux mendukung unprivileged user namespaces secara default,
  # jadi chrome-sandbox cukup 0755 (tanpa SUID).
  find "$pkgdir/usr/lib/chatgpt" -maxdepth 2 -type f -name 'chrome-sandbox' -exec chmod 755 {} + 2>/dev/null || true

  # Pastikan binary utama dan tools bawaan executable
  local bin
  for bin in \
    "$pkgdir/usr/lib/chatgpt/ChatGPT" \
    "$pkgdir/usr/lib/chatgpt/resources/codex" \
    "$pkgdir/usr/lib/chatgpt/resources/rg" \
    "$pkgdir/usr/lib/chatgpt/resources/codex-code-mode-host"; do
    if [[ -f "$bin" ]]; then
      chmod 755 "$bin"
    fi
  done

  if [[ ! -x "$pkgdir/usr/lib/chatgpt/ChatGPT" ]]; then
    echo 'Binary /usr/lib/chatgpt/ChatGPT tidak ditemukan di dalam paket' >&2
    return 1
  fi

  mkdir -p "$pkgdir/usr/bin"
  if [[ ! -e "$pkgdir/usr/bin/chatgpt" && ! -L "$pkgdir/usr/bin/chatgpt" ]]; then
    ln -sfn /usr/lib/chatgpt/ChatGPT "$pkgdir/usr/bin/chatgpt"
  elif [[ -f "$pkgdir/usr/bin/chatgpt" && ! -L "$pkgdir/usr/bin/chatgpt" ]]; then
    chmod 755 "$pkgdir/usr/bin/chatgpt"
  fi

  # Sediakan juga alias perintah codex-desktop
  ln -sfn /usr/bin/chatgpt "$pkgdir/usr/bin/codex-desktop"

  # Pasang pemberitahuan lisensi OpenAI
  install -Dm644 "$srcdir/LicenseRef-OpenAI-Terms" \
    "$pkgdir/usr/share/licenses/${pkgname}/LicenseRef-OpenAI-Terms"
}
