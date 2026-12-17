# update.img Extraction လုပ်နည်း

## 1. Source firmware ကိုစစ်ဆေးခြင်း

```bash
cd /home/mr_robot/Desktop/Git2/build_debian_os

file update.img
stat --printf='Size: %s bytes\nModified: %y\n' update.img
sha256sum update.img
xxd -l 256 update.img
```

စစ်ဆေးရလဒ်အရ source file ၏ header အစမှာ `RKFWf` ပါခဲ့ပြီး Rockchip `update.img` ဖြစ်သည်။

Source checksum:

```text
f58aa5204977ed3e83413952265348af50d79566d9cd46893530f1d48644a84f
```

## 2. Rockchip image unpacker ရယူခြင်း

`update.img` ကို partition တွေအဖြစ်သတ်မှတ် extract လုပ်နိုင်သော `rkfw-unpack` ကို GitHub မှ temporary directory ထဲ clone လုပ်သည်။

```bash
git clone --depth=1 https://github.com/aezizhu/rkfw-unpack.git /tmp/rkfw-unpack
```

Source ကို သီးသန့် `/tmp/rkfw-unpack` directory ထဲတွင်သာ ထားပြီး workspace များကို မပြောင်းထားပါ။

## 3. Portable Go toolchain ပြင်ဆင်ခြင်း

Go compiler မရှိသောကြောင့် official Go Linux tarball ကို temporary directory ထဲ ထည့်သည်။

```bash
curl -fL --retry 3 --connect-timeout 30 --max-time 600 \
  -o /tmp/go1.25.5.tar.gz \
  https://dl.google.com/go/go1.25.5.linux-amd64.tar.gz

rm -rf /tmp/go1.25.5
mkdir -p /tmp/go1.25.5
tar -xzf /tmp/go1.25.5.tar.gz -C /tmp/go1.25.5 --strip-components=1
/tmp/go1.25.5/bin/go version
```

## 4. rkfw-unpack ကို build လုပ်ခြင်း

```bash
cd /tmp/rkfw-unpack/scripts/rkfw-unpack
/tmp/go1.25.5/bin/go build -o rkfw-unpack .
```

လက်ရှိ repository မှ source က `RKFW` outer container နဲ့ `RKAF` partition table ကိုဖတ်ပြီး partition အစိတ်အပိုင်းများကို တွေ့မြင်ပုံအတိုင်း ထုတ်ယူသည်။

## 5. Partition များကို ဆွဲထုတ်ခြင်း

```bash
mkdir -p /home/mr_robot/Desktop/Git2/build_debian_os/extracted_files

cd /tmp/rkfw-unpack/scripts/rkfw-unpack
./rkfw-unpack \
  /home/mr_robot/Desktop/Git2/build_debian_os/update.img \
  /home/mr_robot/Desktop/Git2/build_debian_os/extracted_files
```

ထိုလုပ်ငန်းစဉ်အတွက် `extracted_files/` ကို output directory အဖြစ်သတ်မှတ်ခဲ့သည်။ မူလ `update.img` ကို မပြင်ဆင်ခဲ့ပါ။

## 6. ထုတ်လာသော partition များ

ထုတ်ယူပြီးသော အဓိကဖိုင်များ:

- `MiniLoaderAll.bin` - Rockchip initial/loader
- `parameter.txt` - partition layout
- `uboot.img` - U-Boot firmware image
- `misc.img` - misc partition
- `boot.img` - kernel/boot image အကြောင်းအရာ
- `recovery.img` - recovery image အကြောင်းအရာ
- `rootfs.img` - ၂.၈၅ GB အရွယ်အစားရှိ ext4 root filesystem
- `oem.img` - OEM partition
- `userdata.img` - user data partition
- `package-file` - package manifest

## 7. Rootfs filesystem ကိုအတည်ပြုခြင်း

```bash
cd /home/mr_robot/Desktop/Git2/build_debian_os

file extracted_files/rootfs.img
sha256sum extracted_files/rootfs.img
```

`rootfs.img` က `ext4 filesystem data` ဖြစ်ကြောင်း `file` command ဖြင့် အတည်ပြုခဲ့သည်။

## 8. ext4 rootfs ကို ဖိုင်အဖြစ်ထုတ်ခြင်း

`debugfs` ကို အသုံးပြု၍ filesystem ကို mount မလုပ်ဘဲ အကြောင်းအရာကို ထုတ်ယူခဲ့သည်။

```bash
mkdir -p extracted_files/rootfs

debugfs -R 'rdump / /home/mr_robot/Desktop/Git2/build_debian_os/extracted_files/rootfs' \
  extracted_files/rootfs.img
```

ထွက်လာသော rootfs directory အရွယ်အစားနှင့် top-level directories:

```bash
du -sh extracted_files/rootfs
find extracted_files/rootfs -maxdepth 1 -mindepth 1 -printf '%f\n' | sort
```

## 9. OS အသက်သွင်းချက်ကိုစစ်ခြင်း

```bash
sed -n '1,20p' extracted_files/rootfs/etc/os-release
sed -n '1,20p' extracted_files/rootfs/etc/fstab
```

ရလဒ်အရ OS version က Debian 10 Buster ဖြစ်သည်။

## 10. Partition checksum များ

```bash
cd /home/mr_robot/Desktop/Git2/build_debian_os
sha256sum extracted_files/*
```

Checksum မှတ်တမ်းကို extraction လုပ်ပြီးနောက် output integrity ကို အခြားစစ်ဆေးပွဲများ ပြုလုပ်ရန် အသုံးပြုနိုင်သည်။

## လုံခြုံရေးအတွက် မှတ်ချက်

- Extraction လုပ်ခြင်းသည် device ကို ချိတ်ဆက်ခြင်း သို့မဟုတ် flashing လုပ်ခြင်း မဟုတ်ပါ။
- မူရင်း `update.img` ကို မပြင်ဆင်ပါ။
- Extracted partition နှင့် rootfs image များကို backup/inspection အတွက်သာ အသုံးပြုပါ။
- Flashing လုပ်ခြင်း မတိုင်မီ partition table, boot chain, DTB, panel/touch configuration နှင့် target hardware compatibility ကို စမ်းသပ်အတည်ပြုရမည်။
