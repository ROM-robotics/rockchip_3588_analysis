# Filesystem (Root Filesystem / OS Image) ကို Build ပြီး Install လုပ်နည်း — ROCK 5B (RK3588)

> **ကိုးကား (Reference):**
> - Radxa image builder `rbuild`: [github.com/radxa-repo/rbuild](https://github.com/radxa-repo/rbuild)
> - Radxa new SDK `rsdk`: [github.com/RadxaOS-SDK/rsdk](https://github.com/RadxaOS-SDK/rsdk)
> - Radxa BSP: [github.com/radxa-repo/bsp](https://github.com/radxa-repo/bsp)

ဒီ document မှာ ROCK 5B အတွက် **root filesystem (rootfs)** — ဆိုလိုသည်မှာ
Operating System ရဲ့ ဖိုင်စနစ်တစ်ခုလုံး (Debian/Ubuntu) — ကို build လုပ်ပြီး
SD card / eMMC ထဲ install လုပ်နည်းကို ဖော်ပြထားပါတယ်။

- **နည်းလမ်း A — Radxa `rbuild`** (full OS image `.img` ထုတ်၊ Recommended)
- **နည်းလမ်း B — `debootstrap` ဖြင့် manual rootfs** (သင်ယူရန်)

> **rootfs ဆိုတာ ဘာလဲ?** Boot ပြီးနောက် Linux kernel က mount လုပ်တဲ့ `/` (root)
> directory တစ်ခုလုံး — `/bin`, `/etc`, `/usr`, `/home` စသဖြင့်။ ဒီထဲမှာ system
> ရဲ့ program, library, config အားလုံး ပါဝင်ပါတယ်။

---

## ၁။ OS Image တစ်ခုရဲ့ အစိတ်အပိုင်းများ

ROCK 5B အတွက် ပြီးပြည့်စုံတဲ့ bootable `.img` တစ်ခုမှာ အောက်ပါတို့ ပါဝင်ပါတယ်:

```mermaid
flowchart LR
    subgraph IMG["OS Image (.img)"]
        direction TB
        BL[Bootloader<br/>idbloader + u-boot.itb<br/>seek 64 / 16384]
        BOOT[boot partition<br/>Image + dtb + extlinux.conf]
        ROOT[rootfs partition<br/>Debian/Ubuntu /]
    end
    BL --> BOOT --> ROOT
```

| အပိုင်း | အကြောင်းအရာ |
|--------|-------------|
| **Bootloader** | U-Boot (idbloader + u-boot.itb) — image အစ offset မှာ |
| **boot partition** | kernel `Image`, `*.dtb`, `extlinux.conf` |
| **rootfs partition** | Debian/Ubuntu filesystem တစ်ခုလုံး |

---

## နည်းလမ်း A — Radxa `rbuild` (Recommended)

`rbuild` က bootloader + kernel + rootfs အားလုံးကို ပေါင်းစပ်ပြီး bootable `.img`
တစ်ခု အလိုအလျောက် ထုတ်ပေးပါတယ်။

> **မှတ်ချက်:** `rbuild` က **x86_64 host** ပေါ်မှာသာ run ပါတယ် (debos/KVM လို)။
> Radxa က ယခု `rbuild` ကို maintenance mode ထားပြီး အသစ်ဖြစ်တဲ့ `rsdk` ကို
> အသုံးပြုရန် အကြံပြုထားပါတယ်။

### အဆင့် ၁ — Dependencies install (Debian 12 / Ubuntu 22.04)

```bash
sudo apt update
sudo apt install -y git

# Podman (recommend)
sudo apt install -y podman podman-docker
sudo touch /etc/containers/nodocker
# Docker အသုံးပြုလိုလျှင်
# sudo apt install -y docker.io
# sudo adduser $USER docker && sudo reboot
```

### အဆင့် ၂ — Source ယူ

```bash
git clone https://github.com/radxa-repo/rbuild.git
cd rbuild
```

### အဆင့် ၃ — Image build

```bash
# ရရှိနိုင်တဲ့ options အားလုံး ကြည့်ရန်
./rbuild

# ROCK 5B + Debian (default Bullseye) + CLI flavor
./rbuild rock-5b

# Desktop (KDE) လိုချင်ရင်
./rbuild rock-5b kde

# Image ကို compress + partition shrink လုပ်ချင်ရင်
./rbuild --shrink --compress rock-5b
```

ပြီးရင် လက်ရှိ folder ထဲမှာ `rock-5b_debian_bullseye_*.img` (သို့ `.img.xz`) ထွက်လာပါမယ်။

### အဆင့် ၄ — SD card / eMMC ထဲ install (write)

```bash
# /dev/sdX ကို သင့် SD card device အမည်နဲ့ အစားထိုးပါ (သတိ: မှားရင် data ပျက်)
sudo dd if=rock-5b_debian_bullseye_cli.img of=/dev/sdX bs=16M conv=fsync status=progress
sync

# compressed (.img.xz) ဖြစ်ရင်
# xzcat rock-5b_*.img.xz | sudo dd of=/dev/sdX bs=16M conv=fsync status=progress
```

> `rbuild` ကိုယ်တိုင်ကလည်း write လုပ်ပေးနိုင်:
> `sudo ./rbuild write-image <image.img> /dev/sdX`

### Default account (rbuild image)

- User / password: `radxa` / `radxa` (sudo group ထဲ ပါ)
- SSH က default ပိတ်ထား (ပထမ boot မှ host key generate)
- ပထမ boot မှာ rootfs partition က storage အပြည့် auto-expand ဖြစ်

---

## နည်းလမ်း B — `debootstrap` ဖြင့် Manual Rootfs

Debian rootfs ကို အခြေခံကနေ တည်ဆောက်ပုံ နားလည်ချင်သူများအတွက်။

### အဆင့် ၁ — Tools install

```bash
sudo apt update
sudo apt install -y debootstrap qemu-user-static binfmt-support
```

### အဆင့် ၂ — Base rootfs (arm64) တည်ဆောက်

```bash
mkdir -p rootfs

# ပထမအဆင့် — base system download (arm64)
sudo debootstrap --arch=arm64 --foreign bookworm rootfs http://deb.debian.org/debian

# qemu ကို ထည့်ပြီး chroot ထဲမှာ second stage run
sudo cp /usr/bin/qemu-aarch64-static rootfs/usr/bin/
sudo chroot rootfs /debootstrap/debootstrap --second-stage
```

### အဆင့် ၃ — Basic config (chroot ထဲမှာ)

```bash
sudo chroot rootfs /bin/bash
# --- chroot ထဲ ---
passwd root                      # root password သတ်မှတ်
echo "rock-5b" > /etc/hostname
apt update && apt install -y systemd-sysv network-manager openssh-server
# kernel module တွေက kernel build ကနေ ဒီ rootfs ထဲ /lib/modules သို့ ထည့်ရမယ်
exit
```

### အဆင့် ၄ — SD card ထဲ install

```bash
# 1) SD card ကို partition (boot + rootfs) — ဥပမာ /dev/sdX
sudo parted /dev/sdX mklabel gpt
sudo parted /dev/sdX mkpart boot fat32 16MiB 528MiB
sudo parted /dev/sdX mkpart rootfs ext4 528MiB 100%

# 2) Format
sudo mkfs.vfat /dev/sdX1
sudo mkfs.ext4 -L rootfs /dev/sdX2

# 3) rootfs ကို ကူး
sudo mount /dev/sdX2 /mnt
sudo cp -a rootfs/* /mnt/
sudo umount /mnt

# 4) bootloader + kernel ကို 02/03 docs အတိုင်း ထည့်
```

> Bootloader ကို [02_bootloader_compile.md](02_bootloader_compile.md) အတိုင်း `dd seek=64`
> ဖြင့်၎င်း၊ kernel + dtb + `extlinux.conf` ကို
> [03_kernel_compile.md](03_kernel_compile.md) အတိုင်း၎င်း ထည့်ပါ။

---

## ၂။ ပြီးပြည့်စုံတဲ့ Build Pipeline (၃ ပိုင်း ပေါင်းစပ်)

```mermaid
flowchart TD
    A[02 — Bootloader<br/>U-Boot build] --> D[OS Image .img]
    B[03 — Kernel<br/>Image + dtb + modules] --> D
    C[04 — Rootfs<br/>Debian/Ubuntu] --> D
    D --> W[SD / eMMC ထဲ dd ဖြင့် write]
    W --> BOOT([ROCK 5B boot])
```

| အဆင့် | Document | ထွက်လာတဲ့ output |
|------|----------|------------------|
| 1 | [02_bootloader_compile.md](02_bootloader_compile.md) | `u-boot-rockchip.bin` |
| 2 | [03_kernel_compile.md](03_kernel_compile.md) | `Image`, `*.dtb`, modules |
| 3 | ဒီ document | rootfs / full `.img` |

> **အလွယ်ဆုံးနည်း:** `rbuild` (နည်းလမ်း A) တစ်ခုတည်းနဲ့ အပေါ်က ၃ ပိုင်းလုံးကို
> ပေါင်းစပ်ပြီး bootable `.img` ထုတ်ပေးတာကြောင့်၊ သီးခြား build မလုပ်ဘဲ
> တစ်ခါတည်း ရနိုင်ပါတယ်။

---

## ၃။ သတိပြုရန်များ

- `dd` သုံးတဲ့အခါ **device အမည် သေချာ စစ်ပါ** (`lsblk` နဲ့ စစ်) — မှားရင် PC disk ပျက်။
- `debootstrap` rootfs မှာ kernel module (`/lib/modules/`) နဲ့ firmware မပါသေးလို့၊
  kernel build ကနေ ထည့်ပေးမှ hardware (WiFi, GPU စသည်) အလုပ်လုပ်ပါမယ်။
- Production / အလွယ်ဆုံးအတွက် Radxa `rbuild`/`rsdk` ကို သုံးပါ — vendor driver,
  firmware, config အားလုံး ပါပြီးသား ဖြစ်ပါတယ်။
