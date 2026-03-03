# VPS Hardening Checklist

> Langkah-langkah wajib pas pertama kali dapet akses IP Root dari VPS baru (DigitalOcean, Vultr, Linode, AWS EC2, dll) ber-OS Ubuntu. Jangan pernah jalanin production di root.

## 1. Initial Setup (Non-Root User)

Login sebagai `root` via SSH:

```bash
ssh root@<YOUR_VPS_IP>
```

Bikin user baru (misal: `diki`) dan masukkan ke grup `sudo`:

```bash
adduser diki
usermod -aG sudo diki
```

Copy SSH Key dari root ke user baru:

```bash
rsync --archive --chown=diki:diki ~/.ssh /home/diki
```

_Sekarang, LOGOUT dari root, dan login lagi pakai user `diki`._

```bash
ssh diki@<YOUR_VPS_IP>
```

## 2. SSH Hardening (Penting!)

Buka config SSH:

```bash
sudo nano /etc/ssh/sshd_config
```

Ubah baris ini (uncomment jika perlu):

```text
PermitRootLogin no        # Matikan akses root via SSH
PasswordAuthentication no # Wajib pakai SSH Key, ga bisa tebak password
X11Forwarding no          # Disable GUI forwarding
```

_(Opsional tapi disarankan)_ Ubah default port SSH dari 22 ke angka random (misal: 4321):

```text
Port 4321
```

Restart service SSH:

```bash
sudo systemctl restart sshd
```

> **Warning:** Jangan tutup terminal saat ini dulu! Buka tab baru dan test login SSH. Kalau sukses baru boleh di-close, biar ngga ke-lock dari server sendiri.

## 3. Firewall (UFW) Setup

Blokir semua port kecuali yang emang dipakai (SSH, HTTP, HTTPS).

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow OpenSSH       # ATAU: sudo ufw allow 4321/tcp (jika ganti port)
sudo ufw allow http          # Port 80
sudo ufw allow https         # Port 443

sudo ufw enable
```

Cek status: `sudo ufw status verbose`

## 4. Install Fail2Ban

Mencegah brute-force attack. Otomatis ban IP address yang gagal login berturut-turut.

```bash
sudo apt update
sudo apt install fail2ban -y
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

## 5. Security Updates (Unattended-Upgrades)

Biar server otomatis download patch security OS terbaru tanpa disuruh.

```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

Pilih "Yes" saat ada pop-up.

## 6. Fix Docker UFW Bypass (CRITICAL)

Docker memanipulasi `iptables` secara default untuk mengekspos port ke `0.0.0.0`, yang mana ini me-bypass aturan UFW UFW yang sudah kita set! Kita wajib menutup bypass ini dengan community patching bawaan `chaifeng/ufw-docker`.

Download dan Install:

```bash
sudo wget -O /usr/local/bin/ufw-docker https://github.com/chaifeng/ufw-docker/raw/master/ufw-docker
sudo chmod +x /usr/local/bin/ufw-docker
sudo ufw-docker install
```

Patching ini merubah config UFW (`/etc/ufw/after.rules`) supaya block semua port dari docker daemon yang tidak terdaftar spesifik.

> **Rules Exposing Ports:**
> Setelah kita install patch ini, docker-compose yang port-nya `8080:8080` otomatis TERBLOKIR internet luar.
> Kalau mau buka API spesifik (misal, cuma untuk API Nginx port 80 dan 443 yang dockerized):
>
> ```bash
> sudo ufw route allow proto tcp from any to any port 80
> sudo ufw route allow proto tcp from any to any port 443
> ```

## 7. Selesai!

Sekarang server lu udah cukup kebal buat dijadiin Docker Host atau production environment. Next: Install Docker sesuai `DOCKER_BASE.md`.
