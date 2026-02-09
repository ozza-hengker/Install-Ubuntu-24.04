# Ubuntu 24.04 Full Installation Guide

Panduan ini berisi langkah **instalasi lengkap Ubuntu 24.04 LTS** dari nol sampai siap dipakai untuk **developer / mahasiswa teknik / manusia yang ingin hidupnya sedikit lebih stabil**.

---

## 🔹 Spesifikasi Minimum

* CPU: 2 Core (64-bit)
* RAM: 4 GB (8 GB recommended)
* Storage: 25 GB kosong
* Internet: Iya, jangan sok offline

---

## 🔹 Persiapan Awal

### 1. Download Ubuntu 24.04 LTS

Unduh ISO resmi dari:
[https://ubuntu.com/download/desktop](https://ubuntu.com/download/desktop)

### 2. Buat Bootable USB

Gunakan salah satu:

* Rufus (Windows)
* Balena Etcher (Windows / Linux / macOS)

---

## 🔹 Instalasi Ubuntu (VMware)

### 0. Persiapan VMware

* Gunakan **VMware Workstation / Player**
* ISO: Ubuntu 24.04 LTS

**Recommended VM Specs:**

* CPU: 2–4 Core
* RAM: 4–8 GB
* Storage: 40 GB (Virtual Disk, Single File)
* Network: NAT

---

## 🔹 Instalasi Ubuntu

1. Boot dari USB
2. Pilih **Install Ubuntu**
3. Keyboard: sesuai kebutuhan
4. Update & Third-party software: **centang semua**
5. Installation type:

   * **Erase disk and install Ubuntu** (kalau mau hidup baru)
6. Zona waktu & user setup
7. Tunggu instalasi selesai

---

## 🔹 VMware Tools (WAJIB DI VM)

Install VMware Tools agar:

* Layar auto-resize
* Mouse tidak kerasukan
* Clipboard copy-paste jalan

```bash
sudo apt update
sudo apt install -y open-vm-tools open-vm-tools-desktop
sudo reboot
```

---

## 🔹 Post-Installation (WAJIB)

Update sistem:

```bash
sudo apt update && sudo apt upgrade -y
```

Install essential tools:

```bash
sudo apt install -y build-essential curl wget git unzip software-properties-common
```

---

## 🔹 Driver & Multimedia

```bash
sudo ubuntu-drivers autoinstall
sudo apt install -y ubuntu-restricted-extras
```

---

## 🔹 Development Environment

### Git

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### Python

```bash
sudo apt install -y python3 python3-pip python3-venv
```

### Node.js (LTS)

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
```

### Docker

```bash
sudo apt install -y docker.io
sudo systemctl enable docker
sudo usermod -aG docker $USER
```

---

## 🔹 Tools Tambahan (Opsional tapi Waras)

```bash
sudo snap install code --classic
sudo snap install postman
sudo snap install telegram-desktop
```

---

## 🔹 Power Management & Performance

```bash
sudo apt install -y tlp tlp-rdw
sudo systemctl enable tlp
```

---

## 🔹 Cleanup

```bash
sudo apt autoremove -y
sudo apt autoclean
```

---

## ✅ Selesai

Ubuntu 24.04 siap dipakai. Sistem bersih, developer-friendly, dan tidak banyak drama.

Kalau laptop masih lemot setelah ini, berarti masalahnya bukan di OS.

---

## 📌 Author

Ozza

## ⭐ Notes

Silakan fork, modify, dan pura-pura jago Linux.
