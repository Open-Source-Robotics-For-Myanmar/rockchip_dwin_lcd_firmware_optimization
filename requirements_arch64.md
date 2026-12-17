# Debian ARM64 OS တည်ဆောက်ရေး လိုအပ်ချက်များ

## ၁။ ရည်ရွယ်ချက်နှင့် ပစ်မှတ် architecture

Debian Stable ကို အခြေခံပြီး စိတ်ကြိုက် package နှင့် system configuration များထည့်သွင်းထားသော ARM64 bootable image တစ်ခု တည်ဆောက်ရန်။ Debian package architecture အမည်မှာ `arm64` ဖြစ်ပြီး CPU architecture ကို AArch64 ဟုလည်း ခေါ်သည်။ မူလနည်းလမ်းအဖြစ် Debian `live-build` ကို အသုံးပြုနိုင်ပြီး အခြား build tool များကိုလည်း ရွေးချယ်နိုင်ရမည်။

ပထမအဆင့်တွင် QEMU ၏ AArch64 `virt` machine နှင့် UEFI firmware ကို စမ်းသပ်ပစ်မှတ်အဖြစ် သတ်မှတ်ရမည်။ လက်တွေ့ ARM စက်များတွင် boot လုပ်ရန်လိုပါက ထောက်ပံ့မည့် board/device မော်ဒယ်များကို သီးခြားစာရင်းပြုစုရမည်။ ARM စက်အများအပြားတွင် firmware၊ device tree၊ bootloader နှင့် storage ပုံစံ မတူညီသောကြောင့် ISO တစ်ခုတည်းက စက်တိုင်းတွင် boot တက်မည်ဟု မသတ်မှတ်ရ။

Desktop environment သို့မဟုတ် console-only ပုံစံ၊ package စာရင်း၊ ဘာသာစကားနှင့် branding တို့ကို build configuration မှ ပြင်ဆင်နိုင်ရမည်။

## ၂။ တည်ဆောက်ရေးစက် လိုအပ်ချက်များ

- Native build အတွက် ARM64 Debian သို့မဟုတ် Debian-compatible Linux host; cross-build အတွက် `amd64` Linux host အသုံးပြုနိုင်သည်။
- အနည်းဆုံး CPU core ၄ ခု၊ RAM ၈ GB နှင့် လွတ်နေသော disk space ၃၀ GB
- အကြံပြုထားသော ပမာဏမှာ CPU core ၈ ခု၊ RAM ၁၆ GB နှင့် disk space ၅၀ GB သို့မဟုတ် ထို့ထက်ပိုခြင်း
- Debian package repository များသို့ ဝင်ရောက်နိုင်သော အင်တာနက်ချိတ်ဆက်မှု
- လိုအပ်သည့် package များထည့်သွင်းရန် `root` သို့မဟုတ် `sudo` အခွင့်အရေး
- AArch64 image ကို စမ်းသပ်ရန် QEMU `qemu-system-aarch64` နှင့် ARM64 UEFI firmware

Cross-build လုပ်ပါက `arm64` architecture အတွက် `live-build`/`debootstrap` configuration နှင့် လိုအပ်သည့် QEMU user-mode emulation (`qemu-user-static` နှင့် `binfmt-support`) ကို သတ်မှတ်ရမည်။ နောက်ဆုံး boot စမ်းသပ်မှုကို AArch64 emulator သို့မဟုတ် ပစ်မှတ် ARM စက်ပေါ်တွင် လုပ်ရမည်။

## ၃။ လိုအပ်သော build tools

- `live-build`, `mmdebstrap`, `debos` သို့မဟုတ် `simple-cdd` တို့အနက် ရွေးချယ်ထားသောနည်းလမ်းအတွက် လိုအပ်သော tool များ
- ရွေးချယ်ထားသော workflow က လိုအပ်ပါက `debootstrap` နှင့် `chroot` ဆိုင်ရာ tool များ
- ISO ဖန်တီးရန် `xorriso`
- SquashFS image ဖန်တီးရန် `squashfs-tools`
- Package metadata စီမံရန် `dpkg-dev` နှင့် `apt`
- Source/configuration version ထိန်းချုပ်ရန် `git`
- Native စမ်းသပ်မှုအတွက် `qemu-system-aarch64` နှင့် သင့်လျော်သော UEFI firmware
- Cross-build လုပ်ပါက လိုအပ်သလို `qemu-user-static` နှင့် `binfmt-support`

အသုံးပြုမည့် Debian release၊ `arm64` architecture၊ repository များ၊ package စာရင်း၊ firmware နှင့် boot ပစ်မှတ်များကို မှတ်တမ်းတင်ထားရမည်။

### `live-build` အစား ရွေးချယ်နိုင်သောနည်းလမ်းများ

- `mmdebstrap` ဖြင့် `arm64` root filesystem ကို တည်ဆောက်နိုင်သည်။ Cross-build လုပ်ပါက လိုအပ်သလို QEMU user-mode emulation ကို အသုံးပြုပြီး bootloader၊ kernel၊ DTB နှင့် image packaging ကို သီးခြားစီ စီစဉ်ရမည်။
- `debos` သည် YAML recipe များဖြင့် ARM64 filesystem သို့မဟုတ် disk image တည်ဆောက်ရန် သင့်လျော်သည်။ ပစ်မှတ် board ၏ bootloader၊ firmware နှင့် DTB လိုအပ်ချက်များကို recipe ထဲတွင် သီးခြားဖော်ပြရမည်။
- `simple-cdd` သည် Debian Installer ကို စိတ်ကြိုက်ပြင်ဆင်ထားသော installation media တည်ဆောက်ရန် အသုံးဝင်သည်။ `arm64` installer နှင့် boot ပစ်မှတ်ကို အတည်ပြုပြီးမှ ရွေးချယ်ရမည်။

`mmdebstrap` ကဲ့သို့ root filesystem တည်ဆောက်သည့် tool တစ်ခုတည်းဖြင့် bootable ISO အလိုအလျောက် မရနိုင်ပါ။ နည်းလမ်းတစ်ခုကို ရွေးချယ်ပြီးနောက် လိုအပ်သော package များ၊ build command များနှင့် output format ကို build လမ်းညွှန်တွင် သတ်မှတ်ရမည်။

## ၄။ Image အတွင်း ပါဝင်ရမည့်အရာများ

- Debian Stable `arm64` အခြေခံ system နှင့် သတ်မှတ်ထားသော ARM64 kernel
- ရွေးချယ်ထားသော desktop environment သို့မဟုတ် console-only environment
- သတ်မှတ်ထားသော ပစ်မှတ်စက်များအတွက် လိုအပ်သော network၊ storage၊ display၊ input နှင့် အခြား device driver များ
- ARM64 UEFI ပစ်မှတ်အတွက် သင့်လျော်သော GRUB/EFI boot configuration
- Board-specific ပစ်မှတ်များအတွက် လိုအပ်သည့် bootloader၊ device tree (DTB) နှင့် kernel configuration
- သတ်မှတ်ထားသော locale၊ keyboard layout၊ timezone နှင့် hostname မူဝါဒ
- လိုအပ်သလို web browser၊ text editor နှင့် အခြေခံ system utilities
- Firmware လိုအပ်ချက်များကို ကြိုတင်သတ်မှတ်ပြီး အသုံးပြုမည့် firmware package များကို တရားဝင် repository မှ ရယူခြင်း
- Live session နှင့် disk သို့တပ်ဆင်နိုင်မှုကို ပံ့ပိုးမည်ဆိုပါက ထိုလုပ်ဆောင်ချက်အတွက် လိုအပ်သော package နှင့် installer configuration

Package များကို လိုအပ်သလောက်သာ ထည့်သွင်းပြီး မလိုအပ်သော service များကို ဖွင့်မထားရ။ Default user၊ password သို့မဟုတ် private key များကို image ထဲတွင် ထည့်သွင်းမထားရ။

## ၅။ တည်ဆောက်မှုနှင့် လုံခြုံရေးလိုအပ်ချက်များ

- တည်ဆောက်မှုကို version ထိန်းချုပ်ထားသော configuration နှင့် package စာရင်းမှ ပြန်လည်လုပ်ဆောင်နိုင်ရမည်။
- Package များကို ယုံကြည်ရသော Debian repository များမှသာ ရယူပြီး repository signature စစ်ဆေးမှုကို မပိတ်ထားရ။
- Build log၊ အသုံးပြုခဲ့သော release၊ architecture၊ configuration နှင့် package စာရင်းကို ထိန်းသိမ်းရမည်။
- Output image အတွက် SHA-256 checksum ထုတ်ပေးရမည်။
- ISO သို့မဟုတ် disk image ရေးသားခြင်း/တပ်ဆင်ခြင်းကြောင့် target storage ရှိ data ပျက်စီးနိုင်ကြောင်း အသုံးပြုသူအား သတိပေးရမည်။
- Secure Boot ကို ပံ့ပိုးမည်ဆိုပါက ပစ်မှတ် firmware နှင့် signing လုပ်ငန်းစဉ်ကို သီးခြားသတ်မှတ်ပြီး အမှန်တကယ်စမ်းသပ်အတည်ပြုရမည်။

## ၆။ ထုတ်ပေးရမည့်အရာများ

- သတ်မှတ်ထားသော ARM64 ပစ်မှတ်(များ)အတွက် boot လုပ်နိုင်သော `arm64` ISO image
- ISO အတွက် SHA-256 checksum file
- ပြန်လည် build လုပ်ရန် လိုအပ်သော configuration၊ package list နှင့် build လမ်းညွှန်
- Build log နှင့် အသုံးပြုထားသော Debian release၊ architecture၊ package နှင့် target-device အချက်အလက်

Board-specific image လိုအပ်ပါက ထိုပစ်မှတ်အတွက် လိုအပ်သော disk image၊ boot files၊ DTB များနှင့် ထည့်သွင်းရေးညွှန်ကြားချက်ကို သီးခြားဖော်ပြရမည်။

## ၇။ စမ်းသပ်မှုနှင့် လက်ခံမှုစံများ

- Build လုပ်ငန်းစဉ်သည် error မရှိဘဲ ပြီးဆုံးပြီး သတ်မှတ်ထားသော image နှင့် checksum file ကို ထုတ်ပေးရမည်။
- Checksum ဖြင့် image ၏ integrity ကို အတည်ပြုနိုင်ရမည်။
- Image သည် QEMU AArch64 `virt` machine နှင့် UEFI firmware ပေါ်တွင် boot တက်ရမည်။
- ပစ်မှတ်စက်များကို သတ်မှတ်ထားပါက စာရင်းပါ စက်တစ်ခုစီတွင် boot၊ storage၊ display၊ input နှင့် network လုပ်ဆောင်ချက်များကို စစ်ဆေးရမည်။
- Live session ပါဝင်ပါက desktop/console နှင့် အခြေခံ hardware လုပ်ဆောင်ချက်များကို စစ်ဆေးရမည်။
- Disk သို့ install လုပ်နိုင်မည်ဟု သတ်မှတ်ထားပါက VM သို့မဟုတ် ပစ်မှတ်စက်ရှိ စမ်းသပ် disk ပေါ်တွင် installation ပြီးဆုံးပြီး reboot နောက် system တက်လာရမည်။
- Installed system သည် package repository သို့ ချိတ်ဆက်နိုင်ပြီး package index ကို update လုပ်နိုင်ရမည်။
- Image ထဲတွင် build-time secret၊ default password သို့မဟုတ် မလိုအပ်သော personal data မပါဝင်ရ။
