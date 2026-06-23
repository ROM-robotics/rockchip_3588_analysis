# Bootloader (U-Boot) ကို Build ပြီး Install လုပ်နည်း — ROCK 5B (RK3588)

> **ကိုးကား (Reference):**
> - Radxa BSP builder: [github.com/radxa-repo/bsp](https://github.com/radxa-repo/bsp)
> - Radxa SPI install: [wiki.radxa.com/Rock5/install/spi](https://wiki.radxa.com/Rock5/install/spi)
> - U-Boot Rockchip docs: [docs.u-boot-project.org/.../rockchip](https://docs.u-boot-project.org/en/latest/board/rockchip/rockchip.html)
> - Trusted Firmware-A: [github.com/TrustedFirmware-A](https://github.com/TrustedFirmware-A/trusted-firmware-a)

ဒီ document မှာ ROCK 5B အတွက် bootloader (U-Boot) ကို source ကနေ build လုပ်ပြီး၊
SD card / eMMC / SPI NOR flash ထဲ install လုပ်နည်းကို နှစ်နည်း ဖော်ပြထားပါတယ်:

- **နည်းလမ်း A — Radxa `bsp` builder** (Radxa က တရားဝင် ထောက်ပံ့၊ အလွယ်ဆုံး)
- **နည်းလမ်း B — Mainline U-Boot manual build** (သင်ယူရန်အတွက် အသေးစိတ်)

> Boot chain နဲ့ U-Boot ဆိုတာ ဘာလဲ ဆိုတာ မသိသေးရင် အရင်ဆုံး
> [01_how_to_boot.md](01_how_to_boot.md) ကို ဖတ်ပါ။

---

## ၁။ Bootloader ရဲ့ အစိတ်အပိုင်းများ (Build output)

RK3588 bootloader က အပိုင်းများစွာ ပေါင်းစပ်ထားတာ ဖြစ်ပါတယ်:

| ဖိုင် | အကြောင်းအရာ |
|------|-------------|
| **`idbloader.img`** | TPL (DDR init) + SPL ပေါင်းထားတဲ့ first-stage loader |
| **`u-boot.itb`** | U-Boot proper + ATF/BL31 (trusted firmware) FIT image |
| **`u-boot-rockchip.bin`** | SD/eMMC အတွက် idbloader + u-boot.itb ပေါင်းထားတဲ့ single image |
| **`u-boot-rockchip-spi.bin`** | SPI NOR flash အတွက် single image |
| **`rkboot.bin` / loader** | Maskrom mode မှာ USB ကနေ download လုပ်ဖို့ helper |

RK3588 အတွက် အရေးကြီးတဲ့ prebuilt binary နှစ်ခု (Rockchip `rkbin` repo ကနေ):

- **`ROCKCHIP_TPL`** — DDR (RAM) ကို init လုပ်တဲ့ blob (ဥပမာ `rk3588_ddr_lp4_2112MHz_lp5_2736MHz_v1.xx.bin`)
- **`BL31`** — ARM Trusted Firmware (ဥပမာ `rk3588_bl31_v1.xx.elf`)

---

## နည်းလမ်း A — Radxa `bsp` builder (Recommended)

Radxa ရဲ့ `bsp` (Board Support Package) builder က source download, patch, TPL/BL31
ပေါင်းစပ်ခြင်း အားလုံးကို အလိုအလျောက် လုပ်ပေးပြီး၊ နောက်ဆုံးမှာ `.deb` package အဖြစ်
ထုတ်ပေးပါတယ်။

### အဆင့် ၁ — Dependencies install

Debian 12 / Ubuntu 22.04 (x86_64 host) မှာ:

```bash
sudo apt update
sudo apt install -y git qemu-user-static binfmt-support

# Podman (Radxa recommend) — container ထဲမှာ build လုပ်ရန်
sudo apt install -y podman podman-docker
sudo touch /etc/containers/nodocker

# (Optional) Docker သုံးချင်ရင်
# sudo apt install -y docker.io
```

### အဆင့် ၂ — Source code ယူ

`bsp` က git submodule သုံးတဲ့အတွက် `--recurse-submodules` နဲ့ clone လုပ်ပါ:

```bash
git clone --recurse-submodules https://github.com/radxa-repo/bsp.git
cd bsp
```

### အဆင့် ၃ — U-Boot ကို build

```bash
# ROCK 5B အတွက် U-Boot build (rockchip fork သုံး)
./bsp u-boot rock-5b
```

- ပထမဆုံး run ရင် container image ကို pull လုပ်ပြီး container ထဲမှာ build လုပ်ပါတယ်။
- Source တွေကို `radxa/u-boot`, `radxa/rkbin` (TPL + BL31) ကနေ အလိုအလျောက် ဆွဲယူ patch လုပ်။
- ပြီးရင် လက်ရှိ folder ထဲမှာ `u-boot-rock-5b_*.deb` ထွက်လာပါမယ်။

### အဆင့် ၄ — Install (board ပေါ်မှာ)

ထွက်လာတဲ့ `.deb` ကို ROCK 5B (Linux run နေတဲ့) ပေါ်သို့ ကူးပြီး install:

```bash
sudo dpkg -i u-boot-rock-5b_*.deb

# bootloader ကို လက်ရှိ boot device ထဲ ရေး (setup.sh သုံး)
cd /usr/lib/u-boot/rock-5b
sudo ./setup.sh update_bootloader /dev/mmcblk0   # eMMC ဖြစ်ရင် device အမည် ပြောင်း

# SPI NOR flash ထဲ ရေးချင်ရင်
sudo ./setup.sh update_spinor /dev/mtd0
```

> `setup.sh` က Radxa က ထည့်ပေးတဲ့ maintenance script ဖြစ်ပြီး
> `update_bootloader`, `update_spinor`, `erase_spinor` စတဲ့ command တွေ ပါဝင်ပါတယ်။

---

## နည်းလမ်း B — Mainline U-Boot ကို လက်ဖြင့် build

ဘာတွေ နောက်ကွယ်မှာ ဖြစ်နေသလဲ ဆိုတာ နားလည်ချင်သူများအတွက် mainline U-Boot ကို
တိုက်ရိုက် cross-compile လုပ်နည်း ဖြစ်ပါတယ်။

### အဆင့် ၁ — Cross-compiler + tools install

```bash
sudo apt update
sudo apt install -y gcc-aarch64-linux-gnu device-tree-compiler \
    bison flex libssl-dev bc python3 python3-pyelftools \
    git build-essential swig python3-setuptools
```

### အဆင့် ၂ — Rockchip `rkbin` (TPL + BL31) ယူ

RK3588 ရဲ့ DDR init blob နဲ့ BL31 က closed-source ဖြစ်လို့ `rkbin` repo ကနေ ယူရပါမယ်:

```bash
git clone --depth 1 https://github.com/rockchip-linux/rkbin
```

### အဆင့် ၃ — U-Boot source ယူပြီး build

```bash
git clone --depth 1 https://source.denx.de/u-boot/u-boot.git
cd u-boot

# RK3588 အတွက် TPL (DDR) နဲ့ BL31 ကို environment variable အဖြစ် သတ်မှတ်
# (version အမည်တွေက rkbin ထဲက အသစ်ဆုံးကို သုံးပါ)
export BL31=../rkbin/bin/rk35/rk3588_bl31_v1.33.elf
export ROCKCHIP_TPL=../rkbin/bin/rk35/rk3588_ddr_lp4_2112MHz_lp5_2736MHz_v1.09.bin

# ROCK 5B defconfig
make rock5b-rk3588_defconfig

# Build
make CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)
```

Build ပြီးရင် အောက်ပါ output တွေ ရပါမယ်:

- **`u-boot-rockchip.bin`** → SD card / eMMC အတွက်
- **`u-boot-rockchip-spi.bin`** → SPI NOR flash အတွက်

### အဆင့် ၄ — SD card / eMMC ထဲ install

RK3588 မှာ binman သုံးပြီး single image ထုတ်ပေးတဲ့အတွက် offset **64 sector** (32 KiB)
မှာ ရေးရပါတယ်:

```bash
# /dev/sdX ကို သင့် SD card / eMMC device အမည်နဲ့ အစားထိုးပါ (သတိ: မှားရင် data ပျက်)
sudo dd if=u-boot-rockchip.bin of=/dev/sdX seek=64 conv=fsync
sync
```

### အဆင့် ၅ — SPI NOR flash ထဲ install (board ပေါ်ကနေ)

ROCK 5B ပေါ်မှာ Linux run နေရင်း SPI flash ကို တိုက်ရိုက် ရေးနိုင်ပါတယ်:

```bash
# SPI flash device ရှိမရှိ စစ်
ls /dev/mtdblock*        # /dev/mtdblock0 ထွက်ရမယ်

# SPI ထဲ U-Boot ရေး
sudo dd if=u-boot-rockchip-spi.bin of=/dev/mtdblock0 conv=fsync
sync
```

---

## ၂။ Maskrom Mode ဖြင့် Install (board brick ဖြစ်နေရင်)

Board ထဲက bootloader ပျက်နေ (boot မတက်) ရင်၊ PC ကနေ USB ဖြင့် flash လုပ်နိုင်ပါတယ်။

### အဆင့် ၁ — PC မှာ `rkdeveloptool` install

```bash
# Linux/macOS — rkdeveloptool ကို source ကနေ build (သို့) package manager ကနေ install
sudo apt install -y rkdeveloptool   # Debian/Ubuntu တွေမှာ ရနိုင်
```

### အဆင့် ၂ — ROCK 5B ကို Maskrom mode ထဲ ထည့်

1. Board power ပိတ် → SD card / eMMC ဖြုတ်။
2. **Maskrom button** (golden/silver) ကို ဖိထား။
3. USB-C cable ကို PC နဲ့ ချိတ် → button လွှတ်။
4. PC မှာ စစ်: `lsusb` → `ID 2207:350b Fuzhou Rockchip Electronics` ပေါ်ရမယ်။

### အဆင့် ၃ — Loader download ပြီး flash

```bash
# (1) DDR init + flashing helper ကို board RAM ထဲ download
sudo rkdeveloptool db rk3588_spl_loader_v1.xx.bin

# (2a) eMMC ထဲ bootloader ရေး
sudo rkdeveloptool wl 64 idbloader.img        # idbloader → sector 64
sudo rkdeveloptool wl 16384 u-boot.itb        # u-boot → sector 16384

# (2b) (သို့) SPI NOR flash တစ်ခုလုံး single image ဖြင့်
sudo rkdeveloptool wl 0 u-boot-rockchip-spi.bin

# (3) Reboot
sudo rkdeveloptool rd
```

> `rk3588_spl_loader_v1.xx.bin` ကို Radxa download site
> ([dl.radxa.com](https://dl.radxa.com/rock5/sw/images/loader/)) ကနေ ရယူနိုင်ပါတယ်။

---

## ၃။ Build → Install Flow (အကျဉ်းချုပ်)

```mermaid
flowchart TD
    SRC[U-Boot source + rkbin<br/>TPL + BL31] --> BUILD[Cross-compile<br/>make CROSS_COMPILE=aarch64-linux-gnu-]
    BUILD --> OUT[u-boot-rockchip.bin<br/>u-boot-rockchip-spi.bin]
    OUT --> SD[SD/eMMC<br/>dd seek=64]
    OUT --> SPI[SPI NOR<br/>dd to /dev/mtdblock0]
    OUT --> MR[Maskrom mode<br/>rkdeveloptool wl]
    SD --> BOOT([Board boot])
    SPI --> BOOT
    MR --> BOOT
```

---

## ၄။ သတိပြုရန်များ

- `dd` သုံးတဲ့အခါ **device အမည် (`/dev/sdX`, `/dev/mmcblkX`) သေချာ စစ်ပါ** —
  မှားရင် PC ရဲ့ disk ကို ဖျက်မိနိုင်ပါတယ်။
- `BL31` နဲ့ `ROCKCHIP_TPL` version အမည်များကို `rkbin/bin/rk35/` ထဲက
  **အသစ်ဆုံး** ကို သုံးပါ (အထက်က version နံပါတ်များ ပြောင်းလဲနိုင်)။
- Radxa `bsp` နည်း (နည်းလမ်း A) က production အတွက် အသင့်တော်ဆုံး ဖြစ်ပြီး၊
  mainline နည်း (နည်းလမ်း B) က သင်ယူရန်/စမ်းသပ်ရန် ပိုသင့်တော်ပါတယ်။
