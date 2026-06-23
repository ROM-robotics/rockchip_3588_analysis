# Linux Kernel ကို Build ပြီး Install လုပ်နည်း — ROCK 5B (RK3588)

> **ကိုးကား (Reference):**
> - Radxa BSP builder: [github.com/radxa-repo/bsp](https://github.com/radxa-repo/bsp)
> - Radxa kernel source: [github.com/radxa/kernel](https://github.com/radxa/kernel)
> - Radxa overlays: [github.com/radxa/overlays](https://github.com/radxa/overlays)

ဒီ document မှာ ROCK 5B အတွက် Linux kernel ကို source ကနေ build လုပ်ပြီး install
လုပ်နည်းကို နှစ်နည်း ဖော်ပြထားပါတယ်:

- **နည်းလမ်း A — Radxa `bsp` builder** (Debian `.deb` package ထုတ်၊ Recommended)
- **နည်းလမ်း B — Manual cross-compile** (Image + dtb + modules တိုက်ရိုက်)

---

## ၁။ Kernel Build Output အစိတ်အပိုင်းများ

| ဖိုင် | အကြောင်းအရာ |
|------|-------------|
| **`Image`** | Compress မလုပ်ထားတဲ့ ARM64 kernel binary (`arch/arm64/boot/Image`) |
| **`*.dtb`** | Device Tree Blob — hardware ကို kernel သိအောင် ဖော်ပြတဲ့ ဖိုင် (ဥပမာ `rk3588-rock-5b.dtb`) |
| **`*.ko` (modules)** | Kernel module များ (driver များ) |
| **`*.dtbo`** | Device Tree Overlay — hardware feature တွေ ဖွင့်/ပိတ် ပြောင်းရန် |

---

## နည်းလမ်း A — Radxa `bsp` builder (Recommended)

### အဆင့် ၁ — Dependencies install

```bash
sudo apt update
sudo apt install -y git qemu-user-static binfmt-support
# Podman (recommend)
sudo apt install -y podman podman-docker
sudo touch /etc/containers/nodocker
```

### အဆင့် ၂ — Source ယူ

```bash
git clone --recurse-submodules https://github.com/radxa-repo/bsp.git
cd bsp
```

### အဆင့် ၃ — Kernel build

```bash
# ROCK 5B အတွက် Linux kernel build (rockchip fork)
./bsp linux rock-5b
```

- Source ကို `radxa/kernel` ကနေ ဆွဲယူ patch လုပ်ပြီး container ထဲမှာ build လုပ်ပါတယ်။
- ပြီးရင် လက်ရှိ folder ထဲမှာ အောက်ပါ `.deb` package တွေ ထွက်လာပါမယ်:
  - `linux-image-*-rock-5b_*.deb` — kernel + dtb + modules
  - `linux-headers-*-rock-5b_*.deb` — module ပြင်ပ build အတွက် header

### အဆင့် ၄ — Install (board ပေါ်မှာ)

`.deb` တွေကို ROCK 5B ပေါ်သို့ ကူးပြီး:

```bash
sudo dpkg -i linux-image-*-rock-5b_*.deb linux-headers-*-rock-5b_*.deb

# boot config (extlinux) ကို update — Radxa image မှာ u-boot-update ပါ
sudo u-boot-update

sudo reboot
```

---

## နည်းလမ်း B — Manual Cross-compile

### အဆင့် ၁ — Dependencies install

```bash
sudo apt update
sudo apt install -y gcc-aarch64-linux-gnu build-essential \
    bison flex libssl-dev bc device-tree-compiler \
    libncurses-dev git rsync kmod cpio
```

### အဆင့် ၂ — Kernel source ယူ

```bash
# Radxa kernel fork (ROCK 5B ပံ့ပိုးထားတဲ့ branch)
git clone --depth 1 -b linux-6.1-stan-rkr1 https://github.com/radxa/kernel.git
cd kernel
```

### အဆင့် ၃ — Config + Build

```bash
# Cross-compile environment
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-

# ROCK 5B / RK3588 defconfig (branch အလိုက် အမည် ကွဲနိုင်)
make rockchip_linux_defconfig

# (Optional) feature ပြင်ချင်ရင်
# make menuconfig

# Kernel Image + DTB + modules build
make -j$(nproc) Image dtbs modules
```

Build ပြီးရင် output:

- `arch/arm64/boot/Image`
- `arch/arm64/boot/dts/rockchip/rk3588-rock-5b.dtb`
- modules (`*.ko`)

### အဆင့် ၄ — Install

#### (က) Module များ install (target rootfs သို့)

```bash
# rootfs ကို mount ထားတဲ့ path ကို INSTALL_MOD_PATH အဖြစ် ပေး
sudo make ARCH=arm64 INSTALL_MOD_PATH=/mnt/rootfs modules_install
```

#### (ခ) Kernel + DTB ကို boot partition သို့ ကူး

```bash
# boot partition ကို /mnt/boot မှာ mount ထားတယ်ဆိုပါစို့
sudo cp arch/arm64/boot/Image /mnt/boot/
sudo mkdir -p /mnt/boot/dtbs/rockchip
sudo cp arch/arm64/boot/dts/rockchip/rk3588-rock-5b.dtb /mnt/boot/dtbs/rockchip/
```

#### (ဂ) Bootloader (extlinux) ကို kernel အသစ် သိအောင် ပြင်

`/mnt/boot/extlinux/extlinux.conf` ထဲမှာ:

```text
label kernel-6.1
    kernel /Image
    fdt /dtbs/rockchip/rk3588-rock-5b.dtb
    append earlycon console=ttyS2,1500000 root=/dev/mmcblk1p2 rw rootwait
```

> `root=` value ကို သင့် rootfs partition နဲ့ ကိုက်အောင် ပြောင်းပါ။
> ROCK 5B ရဲ့ serial console က `ttyS2` baud `1500000` ဖြစ်ပါတယ်။

---

## ၂။ Build → Install Flow

```mermaid
flowchart TD
    SRC[radxa/kernel source] --> CFG[make defconfig<br/>menuconfig]
    CFG --> BUILD[make Image dtbs modules<br/>ARCH=arm64 CROSS_COMPILE=...]
    BUILD --> IMG[Image]
    BUILD --> DTB[rk3588-rock-5b.dtb]
    BUILD --> MOD[modules .ko]
    IMG --> BOOT[/boot partition/]
    DTB --> BOOT
    MOD --> ROOT[/rootfs: /lib/modules/]
    BOOT --> EXT[extlinux.conf update]
    EXT --> RUN([Reboot — kernel အသစ် တက်])
    ROOT --> RUN
```

---

## ၃။ သတိပြုရန်များ

- Module version (`uname -r`) နဲ့ `/lib/modules/<version>/` folder အမည် ကိုက်ညီဖို့ လို —
  မကိုက်ရင် driver တွေ load မဖြစ်ပါ။
- DTB မှားရင် board boot မတက် (display/network/storage မရ) နိုင်လို့ ROCK 5B အတွက်
  သင့်တော်တဲ့ `rk3588-rock-5b.dtb` ကိုသာ သုံးပါ။
- Production အတွက် `bsp` (နည်းလမ်း A) ကို သုံးတာ အကောင်းဆုံး — version, header,
  overlay တွေ အလိုအလျောက် ကိုက်ညီအောင် စီစဉ်ပေးပါတယ်။
