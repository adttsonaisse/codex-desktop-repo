# codex-desktop-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`codex-desktop-bin`** — hasil pengemasan ulang langsung dari paket `.deb` Linux resmi OpenAI (**ChatGPT / Codex Desktop** di [developers.openai.com/codex/app](https://developers.openai.com/codex/app)).

Paket ini mengambil langsung dari repository APT resmi OpenAI (`https://persistent.oaistatic.com/codex-app-prod/linux/deb`), memverifikasi tanda tangan PGP `InRelease` serta checksum SHA256 `Packages` dan `.deb`, lalu mengemas ulang isi `data.tar.*` menjadi `.pkg.tar.zst` tanpa kompilasi ulang dan tanpa `debtap`.

Satu workflow GitHub Actions berjalan setiap 4 jam (dan bisa dipicu manual lewat **Actions -> Build & publish codex-desktop-repo -> Run workflow**):

1. mengambil `InRelease` dan `dists/stable/main/binary-amd64/Packages` dari APT resmi OpenAI;
2. memverifikasi tanda tangan PGP `InRelease` memakai kunci publik resmi OpenAI (`3BFA0E4AE8B8CC16A2D9BA684A3B4A566C4660E4`) dan memeriksa SHA256 `Packages`;
3. kalau versinya berubah (atau asset/DB belum terbit), memperbarui `pkgver`, `source`, dan `sha256sums` di `PKGBUILD`;
4. build di container `archlinux:base-devel` sebagai user non-root;
5. membuat database `pacman` dengan `repo-add`;
6. mengubah symlink `.db` dan `.files` menjadi file biasa (GitHub Releases tidak menyimpan symlink);
7. mengunggah paket + database ke **satu tag tetap bernama `repo`**;
8. commit `PKGBUILD` ke branch `main`.

Karena tag-nya tetap, URL di `pacman.conf` tidak pernah berubah.

## Install

### 1. Tambahkan repo ke `/etc/pacman.conf`

Taruh di bagian bawah `/etc/pacman.conf`:

```ini
[codex-desktop-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/codex-desktop-repo/releases/download/repo
```

`SigLevel = Optional TrustAll` diperlukan karena database dan paket di repo ini tidak ditandatangani dengan kunci PGP.

### 2. Sinkronkan database dan install

```bash
sudo pacman -Syu codex-desktop-bin
```

> Hindari menjalankan `pacman -Sy` diikuti `pacman -S <paket>` secara terpisah dalam jangka panjang karena berisiko menyebabkan *partial upgrade*. Memakai `pacman -Syu` sekali jalan lebih aman.

### 3. Jalankan

```bash
codex-desktop
# atau
chatgpt
```

Atau lewat menu aplikasi (`ChatGPT`).

Paket ini hanya tersedia untuk arsitektur `x86_64` / `amd64`.

## Update

Workflow terjadwal otomatis mengecek rilis stable baru dari OpenAI setiap 4 jam. Untuk memperbarui paket di sistem kamu:

```bash
sudo pacman -Syu
```

## Build Lokal

Kalau ingin mencoba build paket secara manual di Arch Linux:

```bash
makepkg --noconfirm --clean --nodeps
```
