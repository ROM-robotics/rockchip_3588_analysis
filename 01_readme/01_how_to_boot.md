# ROCK 5B (RK3588) Boot တက်ပုံ အဆင့်ဆင့်

> Reference: [Radxa ROCK 5B docs](https://docs.radxa.com/en/rock5/rock5b),
> [Radxa SPI install wiki](https://wiki.radxa.com/Rock5/install/spi),
> [U-Boot Rockchip docs](https://docs.u-boot-project.org/en/latest/board/rockchip/rockchip.html)

ROCK 5B မှာ Rockchip RK3588 SoC ပါဝင်ပါတယ်။ ဒီ chip ကို power ဖွင့်လိုက်တာနဲ့
Operating System (Linux) တက်လာတဲ့အထိ အဆင့်များစွာ (multi-stage boot) ဖြတ်သန်းရပါတယ်။
အဆင့်တစ်ခုက နောက်တစ်ခုကို memory ထဲ load လုပ်ပြီး ထိန်းချုပ်မှု (control) လွှဲပေးသွားတဲ့
"chain loading" စနစ်ဖြစ်ပါတယ်။

---

## ၁။ Boot Chain အကျဉ်းချုပ်

| အဆင့် | အမည် | ဘယ်မှာ run သလဲ | တာဝန် |
|------|------|----------------|--------|
| 0 | **BootROM** | SoC အတွင်း ROM (ပြင်လို့မရ) | ပထမဆုံး code၊ boot device ရှာဖွေခြင်း |
| 1 | **TPL** (DDR init) | SoC အတွင်း SRAM | DRAM (RAM) ကို initialize လုပ်ခြင်း |
| 2 | **SPL** | DRAM | နောက်ထပ် bootloader များ load ခြင်း |
| 3 | **ATF / BL31** | DRAM (secure) | Trusted Firmware, EL3 secure world |
| 4 | **U-Boot** (proper) | DRAM | OS ကို ရှာဖွေ load ခြင်း |
| 5 | **Linux Kernel** | DRAM | Operating System စတင်ခြင်း |

> TPL + SPL နှစ်ခုပေါင်းကို Rockchip က **idbloader** လို့လည်း ခေါ်ပါတယ်။

---

## ၂။ Boot Flow Diagram (အဓိက အဆင့်များ)

```mermaid
flowchart TD
    A([Power On / Reset]) --> B[BootROM<br/>SoC အတွင်း ROM]
    B --> C{Boot device<br/>ရှာဖွေ}
    C -->|အဆင့်လိုက်ရှာ| D[idbloader ကို<br/>SRAM သို့ load]
    D --> E[TPL<br/>DDR/RAM ကို init လုပ်]
    E --> F[SPL<br/>RAM ထဲ run]
    F --> G[ATF / BL31<br/>Trusted Firmware EL3]
    G --> H[U-Boot proper<br/>RAM ထဲ run]
    H --> I{OS / Kernel<br/>ဘယ်မှာလဲ ရှာ}
    I --> J[Linux Kernel<br/>RAM သို့ load]
    J --> K([OS Boot ပြီးဆုံး])

    C -->|Boot device<br/>မတွေ့ / button နှိပ်| M[Maskrom Mode<br/>USB download mode]
    M -.->|PC ကနေ image flash| C
```

---

## ၃။ BootROM က Boot Device ရှာဖွေပုံ (Boot Order)

Power ဖွင့်လိုက်တာနဲ့ **BootROM** (chip ထဲမှာ hardware အနေနဲ့ ထည့်ထားတဲ့ code၊
ပြင်လို့မရ) အရင်ဆုံး run ပါတယ်။ သူ့တာဝန်က bootloader ကို သိမ်းထားတဲ့ storage device
ကို အစဉ်လိုက် ရှာဖွေဖို့ပါ။

```mermaid
flowchart LR
    S([BootROM စတင်]) --> N1{SPI NOR<br/>Flash?}
    N1 -->|တွေ့| L1[ထို device ကနေ boot]
    N1 -->|မတွေ့| N2{eMMC?}
    N2 -->|တွေ့| L1
    N2 -->|မတွေ့| N3{SD Card?}
    N3 -->|တွေ့| L1
    N3 -->|မတွေ့| N4[USB / Maskrom<br/>download mode]
```

> **မှတ်ချက်:** ဘယ် device ကို ဦးစားပေးမလဲ ဆိုတာ board design (BootROM strap) ပေါ်
> မူတည်ပါတယ်။ ROCK 5B မှာ valid bootloader ပါတဲ့ device ကို အစဉ်လိုက်ရှာပြီး၊
> ဘာမှ မတွေ့ရင် USB **Maskrom mode** ထဲ ကျသွားပါတယ်။

---

## ၄။ SPI Boot ဆိုတာ ဘာအတွက်လဲ?

ROCK 5B board ပေါ်မှာ သေးငယ်တဲ့ **SPI NOR Flash** chip တစ်လုံး တပ်ဆင်ထားပါတယ်
(Linux ထဲမှာ `/dev/mtdblock0` အဖြစ် မြင်ရ)။ ဒီထဲမှာ **bootloader (U-Boot) ကို
သိမ်းထား**ပါတယ်။

**SPI boot ရဲ့ အဓိက အကျိုးကျေးဇူး:**

- RK3588 ရဲ့ BootROM/Maskrom က **NVMe SSD, SATA, USB 3.0** စတဲ့ device တွေကနေ
  တိုက်ရိုက် boot လုပ်လို့ **မရ**ပါ။
- ဒါပေမဲ့ SPI Flash ထဲက U-Boot bootloader ကို အရင်တင်ပြီးရင်တော့ — U-Boot က
  NVMe/SATA/USB ကနေ OS ကို ဆက်လက် load ပေးနိုင်ပါတယ်။
- ဆိုလိုသည်မှာ **SD card / eMMC မလို**ဘဲ NVMe SSD တစ်ခုတည်းနဲ့ OS boot လုပ်ချင်ရင်
  SPI Flash ထဲ bootloader ထည့်ထားဖို့ လိုပါတယ်။
- SPI က backup boot အနေနဲ့လည်း အသုံးဝင်ပါတယ် (အခြား device တွေ ပျက်သွားရင် fallback)။

```mermaid
flowchart TD
    BR[BootROM] --> SPI[SPI NOR Flash<br/>U-Boot bootloader]
    SPI --> UB[U-Boot]
    UB --> NVME[NVMe SSD ကနေ<br/>OS load]
    UB --> USB3[USB 3.0 ကနေ load]
    UB --> SATA[SATA ကနေ load]

    BR -.->|တိုက်ရိုက် မရ ❌| NVME
```

> အပေါ်က ပုံတွင် BootROM က NVMe ကို တိုက်ရိုက် မချိတ်နိုင်ပေမယ့်
> (အဖြတ်မျဉ်း ❌)၊ SPI ထဲက U-Boot ဖြတ်ပြီးတော့တော့ ချိတ်နိုင်တာ မြင်ရပါမယ်။

---

## ၅။ Maskrom Mode ဆိုတာ ဘာလဲ?

**Maskrom mode** က RK3588 ရဲ့ **emergency / recovery download mode** ဖြစ်ပါတယ်။
Boot device တွေထဲမှာ valid bootloader မတွေ့ရင် (ဒါမှမဟုတ် board ပေါ်က Maskrom button
ကို နှိပ်ထားရင်) — BootROM က USB OTG (Type-C) port ကို download mode အဖြစ် ဖွင့်ပေးပါတယ်။

ဒီ mode မှာ board ကို computer (PC) နဲ့ USB ချိတ်ပြီး `rkdeveloptool` (Linux/Mac)
ဒါမှမဟုတ် `RKDevTool` (Windows) သုံးကာ bootloader / image တွေ ပြန်ရေးနိုင်ပါတယ်။

- PC မှာ `lsusb` run ရင် — `ID 2207:350b Fuzhou Rockchip Electronics` အဖြစ် မြင်ရ။
- "Mask ROM mode" လို့လည်း ပြပါတယ်။

**ROCK 5B ကို Maskrom mode ထဲ ထည့်နည်း:**

1. Board ကို power ပိတ်ပါ။
2. Bootable device (SD card, eMMC) တွေ ဖြုတ်ပါ။
3. **Maskrom button** (golden/silver ခလုတ်) ကို ဖိထားပါ။
4. USB-C cable ကို PC နဲ့ ချိတ်ပါ။
5. ခလုတ်ကို လွှတ်ပါ။

**ဘယ်အချိန် သုံးသလဲ:**
- SPI / eMMC ထဲက bootloader ပျက်သွား (brick) လို့ ပြန်ပြင်ချင်တဲ့အခါ။
- ပထမဆုံးအကြိမ် bootloader / OS image flash လုပ်တဲ့အခါ။

```mermaid
flowchart TD
    P([Power On + button နှိပ်]) --> MR[Maskrom Mode<br/>USB download mode]
    MR --> USB[USB-C ဖြင့် PC နှင့်ချိတ်]
    USB --> TOOL[rkdeveloptool / RKDevTool]
    TOOL --> LOAD[SPL loader ကို RAM ထဲ download<br/>db rk3588_spl_loader.bin]
    LOAD --> WRITE[SPI / eMMC ထဲ image ရေး<br/>wl 0 image.img]
    WRITE --> RB[Reboot — ပုံမှန် boot ပြန်တက်]
```

---

## ၆။ U-Boot ဆိုတာ ဘာလဲ?

**U-Boot** (Universal Boot Loader) က open-source bootloader ဖြစ်ပြီး၊ boot chain ထဲက
**နောက်ဆုံး bootloader အဆင့်** ဖြစ်ပါတယ်။ သူ့တာဝန်က hardware တွေ သေချာ setup လုပ်ပြီး
**Operating System (Linux kernel) ကို ရှာဖွေ၊ memory ထဲ load လုပ်ကာ control လွှဲပေး**ဖို့ပါ။

RK3588 မှာ U-Boot ကို အပိုင်းနှစ်ပိုင်း ခွဲထားပါတယ်:

- **U-Boot TPL** → DRAM (RAM controller) ကို initialize လုပ်ပေး။ ဒါမလုပ်ရင် RAM
  အသုံးမပြုနိုင်သေး (Rockchip ရဲ့ DDR init blob သုံး)။
- **U-Boot SPL** → RAM ထဲမှာ run ပြီး ATF (BL31) နဲ့ U-Boot proper ကို load လုပ်ပေး။
- **U-Boot proper** → command line, environment, boot script (extlinux/boot.scr)
  ကို သုံးပြီး kernel ကို SD/eMMC/NVMe/network ကနေ load လုပ်။

**U-Boot လုပ်ဆောင်ချက်များ:**
- Boot device တွေ ရွေးချယ်ခြင်း (SD vs eMMC vs NVMe)။
- Kernel image (`Image`), Device Tree (`.dtb`), initramfs တွေ load ခြင်း။
- Boot argument (kernel cmdline) တွေ ပေးပို့ခြင်း။
- Serial console ကနေ debug / ပြင်ဆင်နိုင်ခြင်း။

```mermaid
flowchart TD
    SPL[U-Boot SPL] --> BL31[ATF / BL31<br/>Secure firmware]
    BL31 --> UB[U-Boot proper]
    UB --> ENV[Boot env / script ဖတ်]
    ENV --> SEL{Boot device<br/>ရွေး}
    SEL --> K[Linux Kernel + DTB<br/>RAM ထဲ load]
    K --> BOOT([Kernel ကို control လွှဲ])
```

---

## ၇။ Memory ထဲမှာ ဘယ်လို အလုပ်လုပ်သလဲ?

Boot stage တိုင်းဟာ memory area မတူညီတဲ့နေရာတွေမှာ run ပါတယ်။ အစောပိုင်းမှာ
DRAM (RAM) မ ready သေးတဲ့အတွက် SoC အတွင်းက သေးငယ်တဲ့ **SRAM** ကို သုံးရပါတယ်။
DDR (RAM) init ပြီးမှသာ DRAM ထဲ ရွှေ့ run ကြတာပါ။

```mermaid
flowchart TD
    subgraph ROM["SoC အတွင်း (On-chip)"]
        direction TB
        BROM[BootROM code<br/>internal ROM]
        SRAM[Internal SRAM<br/>သေးငယ် - DDR မလိုဘဲ run]
    end

    subgraph DRAM["External DRAM / RAM (LPDDR4/5)"]
        direction TB
        D_SPL[SPL]
        D_ATF[ATF / BL31<br/>secure region]
        D_UB[U-Boot proper<br/>~0x00200000]
        D_K[Linux Kernel + DTB<br/>+ initramfs]
    end

    BROM --> SRAM
    SRAM -->|TPL က DDR init ပြီးနောက်| D_SPL
    D_SPL --> D_ATF
    D_ATF --> D_UB
    D_UB --> D_K
```

**အဆင့်လိုက် memory အသုံးပြုပုံ:**

1. **BootROM + TPL** — DRAM မရှိသေးလို့ SoC အတွင်း **SRAM** (သေးငယ်) ထဲ run။
   TPL ရဲ့ အဓိကတာဝန်က DRAM controller ကို init လုပ်ပြီး RAM ကို သုံးလို့ရအောင်
   ပြင်ဆင်ပေးခြင်း ဖြစ်တယ်။
2. **DRAM ready ပြီးနောက်** — SPL, ATF (BL31), U-Boot proper တွေကို **DRAM ထဲ** load
   လုပ်ပြီး run။ ATF/BL31 က secure (EL3) region မှာ ထား။
3. **U-Boot proper** — ပုံမှန်အားဖြင့် `0x00200000` ဝန်းကျင် load address မှာ run။
4. **Kernel** — U-Boot က Linux kernel (`Image`), device tree (`.dtb`),
   initramfs တွေကို DRAM ထဲ သတ်မှတ်ထားတဲ့ address တွေမှာ load ပြီး control လွှဲ။

> Address တန်ဖိုးများ (ဥပမာ `0x00200000`) သည် ခန့်မှန်းတန်ဖိုးများဖြစ်ပြီး
> U-Boot config / device tree ပေါ်မူတည်၍ ကွဲပြားနိုင်ပါသည်။

---

## ၈။ အကျဉ်းချုပ်

- **BootROM** → ပြင်လို့မရတဲ့ chip ထဲက ပထမ code၊ boot device ရှာ။
- **SPI Flash** → bootloader သိမ်းရန်၊ NVMe/SATA/USB 3.0 ကနေ boot လုပ်နိုင်ရန် (BootROM
  တိုက်ရိုက်မလုပ်နိုင်တဲ့ media များ)။
- **Maskrom mode** → recovery/download mode၊ PC နဲ့ USB ချိတ်ပြီး image flash လုပ်ရန်။
- **U-Boot** → နောက်ဆုံး bootloader၊ kernel ကို ရှာ load ပေးသူ။
- **Memory** → အစောပိုင်း SRAM (DDR မရှိသေး) → TPL က DDR init → DRAM ထဲ ဆက် run။

Boot chain ကို တစ်ကြောင်းတည်း ဖော်ပြရရင်:

```
BootROM → TPL (DDR init) → SPL → ATF/BL31 → U-Boot → Linux Kernel
```
