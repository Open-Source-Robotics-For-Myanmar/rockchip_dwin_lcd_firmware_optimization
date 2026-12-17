# Debian OS တည်ဆောက်ရေး လိုအပ်ချက်များ

## ၁။ ရည်ရွယ်ချက်နှင့် အခြေခံသတ်မှတ်ချက်

Debian Stable ကို အခြေခံပြီး စိတ်ကြိုက် package နှင့် system configuration များထည့်သွင်းထားသော bootable ISO image တစ်ခု တည်ဆောက်ရန်။ မူလနည်းလမ်းအဖြစ် Debian `live-build` ကို အသုံးပြုနိုင်ပြီး လိုအပ်ချက်အလိုက် အခြား build tool များကိုလည်း ရွေးချယ်နိုင်ရမည်။ ISO ကို စမ်းသပ်ပြီးနောက် USB သို့ရေးသားကာ စက်ပေါ်တွင် စမ်းသပ်တပ်ဆင်နိုင်ရမည်။

ကနဦးပစ်မှတ်မှာ `amd64` (x86_64) ဖြစ်ပြီး BIOS နှင့် UEFI boot နှစ်မျိုးလုံးကို ထောက်ပံ့ရမည်။ Desktop environment ရွေးချယ်မှု၊ package စာရင်း၊ ဘာသာစကားနှင့် branding တို့ကို build configuration မှ ပြင်ဆင်နိုင်ရမည်။

## ၂။ တည်ဆောက်ရေးစက် လိုအပ်ချက်များ

- Debian သို့မဟုတ် Debian-compatible Linux build host၊ `amd64` architecture
- အနည်းဆုံး CPU core ၂ ခု၊ RAM ၄ GB၊ လွတ်နေသော disk space ၂၀ GB
- အကြံပြုထားသော ပမာဏမှာ CPU core ၄ ခု၊ RAM ၈ GB နှင့် disk space ၃၀ GB သို့မဟုတ် ထို့ထက်ပိုခြင်း
- Debian package repository များသို့ ဝင်ရောက်နိုင်သော အင်တာနက်ချိတ်ဆက်မှု
- လိုအပ်သည့် package များထည့်သွင်းရန် `root` သို့မဟုတ် `sudo` အခွင့်အရေး
- ရလဒ် ISO ကို စမ်းသပ်ရန် QEMU/KVM၊ VirtualBox သို့မဟုတ် အခြား virtual machine တစ်ခု

## ၃။ လိုအပ်သော build tools

- `live-build`, `mmdebstrap`, `debos` သို့မဟုတ် `simple-cdd` တို့အနက် ရွေးချယ်ထားသောနည်းလမ်းအတွက် လိုအပ်သော tool များ
- ရွေးချယ်ထားသော workflow က လိုအပ်ပါက `debootstrap` နှင့် `chroot` ဆိုင်ရာ tool များ
- ISO ဖန်တီးရန် `xorriso`
- SquashFS image ဖန်တီးရန် `squashfs-tools`
- Package metadata စီမံရန် `dpkg-dev` နှင့် `apt`
- Source/configuration version ထိန်းချုပ်ရန် `git`
- စမ်းသပ်ရန် QEMU/KVM သို့မဟုတ် အခြား VM software

အသုံးပြုမည့် Debian release၊ repository များ၊ package စာရင်းနှင့် build configuration ကို မှတ်တမ်းတင်ထားရမည်။

### `live-build` အစား ရွေးချယ်နိုင်သောနည်းလမ်းများ

- `mmdebstrap` ဖြင့် Debian root filesystem ကို ဖန်တီးပြီး script များဖြင့် package နှင့် configuration များကို ပြင်ဆင်နိုင်သည်။ Bootloader၊ kernel နှင့် ISO သို့မဟုတ် disk image တည်ဆောက်မှုကို သီးခြားစီ စီစဉ်ရမည်။
- `debos` သည် YAML recipe များဖြင့် Debian filesystem သို့မဟုတ် disk image တည်ဆောက်ရန် သင့်လျော်သည်။ Boot လုပ်နိုင်သော image ဖြစ်စေရန် လိုအပ်သော bootloader နှင့် firmware ကို ထည့်သွင်းစီစဉ်ရမည်။
- `simple-cdd` သည် Debian Installer ကို စိတ်ကြိုက်ပြင်ဆင်ထားသော installation ISO များ တည်ဆောက်ရန် အသုံးဝင်သည်။ Live desktop image ထက် installer media ကို အဓိကထားသည်။

နည်းလမ်းတစ်ခုကို ရွေးချယ်ပြီးနောက် လိုအပ်သော package များ၊ build command များနှင့် output format ကို build လမ်းညွှန်တွင် တိတိကျကျ ဖော်ပြရမည်။

## ၄။ Image အတွင်း ပါဝင်ရမည့်အရာများ

- Debian Stable အခြေခံ system နှင့် သတ်မှတ်ထားသော kernel
- ရွေးချယ်ထားသော desktop environment သို့မဟုတ် console-only environment
- လိုအပ်သည့် network၊ storage၊ audio၊ display နှင့် input device များအတွက် package များ
- သတ်မှတ်ထားသော locale၊ keyboard layout၊ timezone နှင့် hostname မူဝါဒ
- လိုအပ်သလို web browser၊ text editor နှင့် အခြေခံ system utilities
- Firmware လိုအပ်ချက်များကို ကြိုတင်သတ်မှတ်ပြီး အသုံးပြုမည့် firmware package များကို တရားဝင် repository မှ ရယူခြင်း
- Live session နှင့် disk သို့တပ်ဆင်နိုင်မှုကို ပံ့ပိုးမည်ဆိုပါက ထိုလုပ်ဆောင်ချက်အတွက် လိုအပ်သော package နှင့် installer configuration

Package များကို လိုအပ်သလောက်သာ ထည့်သွင်းပြီး မလိုအပ်သော service များကို ဖွင့်မထားရ။ Default user၊ password သို့မဟုတ် private key များကို ISO ထဲတွင် ထည့်သွင်းမထားရ။

## ၅။ တည်ဆောက်မှုနှင့် လုံခြုံရေးလိုအပ်ချက်များ

- တည်ဆောက်မှုကို version ထိန်းချုပ်ထားသော configuration နှင့် package စာရင်းမှ ပြန်လည်လုပ်ဆောင်နိုင်ရမည်။
- Package များကို ယုံကြည်ရသော Debian repository များမှသာ ရယူပြီး repository signature စစ်ဆေးမှုကို မပိတ်ထားရ။
- Build log၊ အသုံးပြုခဲ့သော release/configuration နှင့် package စာရင်းကို ထိန်းသိမ်းရမည်။
- Output ISO အတွက် SHA-256 checksum ထုတ်ပေးရမည်။
- ISO ရေးသားခြင်း သို့မဟုတ် install လုပ်ခြင်းကြောင့် target disk ရှိ data ပျက်စီးနိုင်ကြောင်း အသုံးပြုသူအား သတိပေးရမည်။

## ၆။ ထုတ်ပေးရမည့်အရာများ

- BIOS နှင့် UEFI ဖြင့် boot လုပ်နိုင်သော `amd64` ISO image
- ISO အတွက် SHA-256 checksum file
- ပြန်လည် build လုပ်ရန် လိုအပ်သော configuration၊ package list နှင့် build လမ်းညွှန်
- Build log နှင့် အသုံးပြုထားသော Debian release/package အချက်အလက်

## ၇။ စမ်းသပ်မှုနှင့် လက်ခံမှုစံများ

- Build လုပ်ငန်းစဉ်သည် error မရှိဘဲ ပြီးဆုံးပြီး ISO နှင့် checksum file ကို ထုတ်ပေးရမည်။
- Checksum ဖြင့် ISO ၏ integrity ကို အတည်ပြုနိုင်ရမည်။
- ISO သည် VM တွင် BIOS နှင့် UEFI mode နှစ်မျိုးစလုံးဖြင့် boot တက်ရမည်။
- Live session ပါဝင်ပါက desktop/console၊ keyboard၊ display နှင့် network အခြေခံလုပ်ဆောင်ချက်များကို စစ်ဆေးရမည်။
- Disk သို့ install လုပ်နိုင်မည်ဟု သတ်မှတ်ထားပါက VM disk အသစ်တစ်ခုပေါ်တွင် installation ပြီးဆုံးပြီး reboot နောက် system တက်လာရမည်။
- Installed system သည် package repository သို့ ချိတ်ဆက်နိုင်ပြီး package index ကို update လုပ်နိုင်ရမည်။
- ISO ထဲတွင် build-time secret၊ default password သို့မဟုတ် မလိုအပ်သော personal data မပါဝင်ရ။
