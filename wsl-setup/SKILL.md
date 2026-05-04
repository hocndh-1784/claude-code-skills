---
name: wsl-setup
description: WSL2 install and management via PowerShell. Use when installing/updating WSL, managing distros (list/import/export/unregister), configuring .wslconfig and /etc/wsl.conf, troubleshooting networking/DNS/clock skew, GPU/systemd/mirrored networking, sharing files between Windows and Linux, or bootstrapping a Linux dev environment from Windows. Triggers on "wsl install", "wsl --set-default", "ubuntu wsl", "wslconfig", "wsl không vào được mạng", "mirrored mode", "systemd wsl", "export wsl distro".
---

# WSL2 Setup & Management (PowerShell)

WSL2 yêu cầu Windows 10 build 19041+ hoặc Windows 11. Lệnh `wsl` chạy từ PowerShell hoặc cmd; **không** chạy `wsl` từ bên trong WSL (sẽ recurse).

## Install / Update

```powershell
# Lần đầu — tự bật Virtual Machine Platform + WSL feature, cài Ubuntu mặc định
wsl --install

# Chỉ cài WSL, không kèm distro
wsl --install --no-distribution

# Cài distro cụ thể
wsl --list --online
wsl --install -d Ubuntu-24.04
wsl --install -d Debian

# Update kernel (Microsoft Store version mới nhất)
wsl --update
wsl --version
```

Sau install lần đầu cần **reboot**. Nếu lỗi "WSL 2 requires an update to its kernel component", chạy `wsl --update` rồi `wsl --shutdown`.

## Distro management

```powershell
wsl -l -v                                # đã cài (version, state)
wsl -l -o                                # online catalog
wsl --set-default Ubuntu-24.04
wsl --set-default-version 2

wsl -d Ubuntu-24.04                      # mở shell distro cụ thể
wsl -d Ubuntu-24.04 -u root              # chạy với user root
wsl -d Ubuntu-24.04 -- bash -lc 'apt update && apt upgrade -y'

wsl --terminate Ubuntu-24.04             # kill 1 distro
wsl --shutdown                           # kill tất cả + VM (force reload .wslconfig)
```

### Backup / restore / clone

```powershell
# Export
wsl --export Ubuntu-24.04 D:\backup\ubuntu-2024.tar

# Import vào ổ khác (di chuyển khỏi C:)
wsl --import Ubuntu-Dev D:\WSL\Ubuntu-Dev D:\backup\ubuntu-2024.tar --version 2

# User mặc định sau import là root — set lại:
wsl -d Ubuntu-Dev -- bash -lc "echo -e '[user]\ndefault=hocndh' > /etc/wsl.conf"
wsl --terminate Ubuntu-Dev

# Xoá distro (mất dữ liệu — confirm với user trước)
wsl --unregister Ubuntu-OldName
```

## `.wslconfig` (Windows-side, áp dụng cho mọi distro WSL2)

Path: `$env:USERPROFILE\.wslconfig`. Sửa xong **bắt buộc** `wsl --shutdown` để reload.

```ini
[wsl2]
memory=12GB
processors=8
swap=4GB
localhostForwarding=true
nestedVirtualization=true

# Mirrored networking (Windows 11 22H2+) — distro share IP với host, fix nhiều vấn đề mạng
networkingMode=mirrored
dnsTunneling=true
firewall=true
autoProxy=true

[experimental]
sparseVhd=true                 # ext4.vhdx tự co lại khi xoá file
hostAddressLoopback=true
```

Tạo nhanh:

```powershell
@'
[wsl2]
memory=12GB
processors=8
networkingMode=mirrored
dnsTunneling=true

[experimental]
sparseVhd=true
'@ | Set-Content -Path "$env:USERPROFILE\.wslconfig" -Encoding utf8
wsl --shutdown
```

## `/etc/wsl.conf` (Linux-side, per-distro)

Chạy bên trong distro:

```bash
sudo tee /etc/wsl.conf > /dev/null <<'EOF'
[boot]
systemd=true

[user]
default=hocndh

[interop]
appendWindowsPath=false        # bỏ PATH Windows khỏi $PATH Linux (sạch hơn)

[automount]
enabled=true
options="metadata,umask=22,fmask=11"
EOF
```

Xong: từ PowerShell chạy `wsl --terminate <distro>` để reload.

## File system interop

| Hướng | Path |
|-------|------|
| Windows → Linux | `\\wsl$\Ubuntu-24.04\home\user\` hoặc `\\wsl.localhost\Ubuntu-24.04\...` |
| Linux → Windows | `/mnt/c/Users/<name>/` |

**Performance rule:** repo dev nên nằm **bên Linux** (`~/code/...`) khi chạy build từ WSL. File ở `/mnt/c/...` chậm hơn ~10x cho I/O nặng (node_modules, cargo, go modules). Mở từ VS Code: `code ~/code/myrepo` (cần extension WSL).

## Networking troubleshooting

```powershell
# Kiểm tra IP distro (chế độ NAT)
wsl hostname -I

# Mirrored mode: chia sẻ IP với host — localhost cả hai chiều
# NAT mode: distro có IP riêng; truy cập service Windows từ Linux qua $(ip route show | grep default | awk '{print $3}')

# DNS hỏng (NAT mode, hay gặp khi dùng VPN)
wsl --shutdown
# Bên Linux:
sudo rm /etc/resolv.conf
sudo bash -c 'echo "nameserver 1.1.1.1" > /etc/resolv.conf'
sudo bash -c 'echo -e "[network]\ngenerateResolvConf=false" >> /etc/wsl.conf'

# VPN làm rớt mạng WSL — chuyển sang mirrored mode (đã shown ở .wslconfig)
```

Clock skew (build fail vì cert expired): `sudo hwclock -s` trong distro.

## GPU / CUDA

WSL2 hỗ trợ GPU passthrough trên Windows 11 + driver NVIDIA mới:

```powershell
# Verify từ Windows
nvidia-smi
# Verify từ trong WSL (driver share từ host, không cài lại trong distro)
wsl -- nvidia-smi
```

Cài CUDA toolkit trong distro **không** kèm driver — driver lấy từ host:

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update && sudo apt install -y cuda-toolkit
```

## Bootstrap dev env trong distro

Một câu trong PowerShell để cài đầy đủ vào distro mặc định:

```powershell
wsl -- bash -lc @'
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential curl git unzip zsh tmux ripgrep fd-find jq
# Node qua fnm
curl -fsSL https://fnm.vercel.app/install | bash
# Rust
curl --proto "=https" --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
# uv (Python)
curl -LsSf https://astral.sh/uv/install.sh | sh
'@
```

## Docker

Dùng Docker Desktop với "Use the WSL 2 based engine" + bật integration cho distro → `docker` available trực tiếp trong distro, share daemon với Windows.

Nếu không muốn Docker Desktop: cài `docker-ce` thuần trong distro (cần `systemd=true`):

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
```

## Verify

```powershell
wsl --status
wsl -l -v
wsl --version
wsl -- uname -a
wsl -- df -h /
```

## Common gotchas

- **Sửa `.wslconfig` không có hiệu lực** → quên `wsl --shutdown`. Restart distro thường không đủ; phải shutdown VM.
- **`networkingMode=mirrored` cần Windows 11 22H2+** — Win10 sẽ ignore, vẫn ở NAT mode.
- **`appendWindowsPath=false` làm `code` command mất** — VS Code WSL extension xử lý; bật lại nếu cần `explorer.exe .`, `clip.exe`.
- **`ext4.vhdx` phình to không co lại** → bật `sparseVhd=true` trước khi tạo distro mới (không retroactive). Compact thủ công: `Optimize-VHD -Path ...\ext4.vhdx -Mode Full` (cần Hyper-V module).
- **Permission `/mnt/c/...` toàn 777** → set `metadata` trong automount options + `chmod` thật sự work.
- **`wsl --install` báo lỗi "Virtual Machine Platform"** → bật feature thủ công:
  ```powershell
  Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -NoRestart
  Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux -NoRestart
  ```
  Reboot rồi chạy lại `wsl --install`.
- **`systemd=true` không hiệu lực** → cần WSL >= 0.67.6 (`wsl --update`) và terminate distro sau khi sửa `/etc/wsl.conf`.
- **Mất kết nối SSH agent từ Windows sang WSL** → dùng `npiperelay.exe` + `socat`, hoặc đơn giản hơn: chạy `ssh-agent` riêng trong WSL.
