# antigravity-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`antigravity`** (Google Antigravity 2.0 multi-agent orchestration platform) dari [https://antigravity.google/product/antigravity-2](https://antigravity.google/product/antigravity-2).

Workflow GitHub Actions berjalan otomatis setiap 4 jam untuk mengecek versi stable terbaru upstream, memperbarui `PKGBUILD`, build `.pkg.tar.zst` di container `archlinux:base-devel`, dan menerbitkan ke tag tetap **`repo`**.

## Install

Tambahkan ke bagian bawah `/etc/pacman.conf`:

```ini
[antigravity-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/antigravity-repo/releases/download/repo
```

Lalu sinkronkan dan install:

```bash
sudo pacman -Syu antigravity
```
