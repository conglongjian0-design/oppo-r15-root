# OPPO R15 梦境版（PACM00 / MT6771）解锁 BL + Magisk Root 完整记录

> 最终结果：Bootloader 已解锁，Magisk v27.0 已刷入并生效，`su -c id` → `uid=0(root) context=u:r:magisk:s0`，数据未清空，系统正常开机。
> 本文件记录实际执行的步骤、用到的工具/文件以及踩过的坑，便于复现或回滚。

---

## 1. 设备信息（实测）

| 项目 | 值 |
|---|---|
| 型号 | PACM00（用户称 R15 梦境版） |
| SoC | 联发科 MT6771（Helio P60），PreLoader HW code `0x788`，HWSub `0x8a00`，HWVer `0xca00` |
| 系统 | Android 10 / ColorOS V7.1 / 构建 `PACM00_11_F.27` |
| 序列号 | `CEDMU4YPONRWHAJJ` |
| 存储 | eMMC，全盘 `0x1d1f000000`（约 116 GiB），逻辑扇区 4 KiB |
| 解锁前 | `ro.boot.flash.locked=1`，`DAA enabled=True`、`SBC enabled=True`、`SLA enabled=False` |
| 解锁后 | `ro.boot.flash.locked=0`，`verifiedbootstate=orange`，`vbmeta.device_state=unlocked` |

关键分区（GPT）：`boot` @ 扇区 1226752 / 65536 扇区（32 MiB），`recovery`、`seccfg`、`lk`、`lk2`、`boot_para`、`para`、`nvram`、`nvdata`、`nvcfg`、`persist`、`proinfo`、`protect1`、`protect2`、`oppo_custom`、`frp`、`md1img`。

---

## 2. 准备的工具与文件

### 2.1 电脑环境

| 工具 | 用途 | 路径（本工作区） |
|---|---|---|
| Windows 10/11 + PowerShell | 执行所有命令 | — |
| Python 3.12 | 运行 mtkclient / 构建脚本 | `D:\Tools\Python312\python.exe` |
| mtkclient（Python 版） | 与 PreLoader/DA 通信、读分区、写分区、解锁 | `r15-root\mtkclient\` |
| Python 依赖库 | pyusb、pycryptodome(x)、colorama、pyserial、capstone、unicorn 等 | `r15-root\pylibs\`（通过 `PYTHONPATH` 注入） |
| platform-tools（adb/fastboot） | 开机状态下推送文件、修补 boot、装管理器、验证 | `r15-root\platform-tools\adb.exe` |
| WinUSB 驱动（Zadig 或等价方式） | 让 mtkclient 能通过 libusb 访问 MTK PreLoader/BROM | `oem53.inf`→`22D9:0006`，`oem54.inf`→`0E8D:0003` |
| 7-Zip / WinRAR | 解包官方固件 OZIP/RAR | — |

> **不要安装 UsbDk**：早先装过，电脑直接蓝屏。已卸载，并在 mtkclient 的 `usblib.py` 中禁用 UsbDk 回退，避免误调用。

### 2.2 固件与 DA 文件

| 文件 | 说明 | 路径 |
|---|---|---|
| 官方 F.27 OZIP（`PACM00_11_F.27`） | 用 OPPO 的 OZIP 解密密钥 `*****`（请自行解密）解出 ZIP；取其中 `boot.img`、`preloader.img` 作为修补源与 DRAM 参数 | `r15-root\firmware\`、`r15-root\firmware\f27_extracted\preloader.img` |
| A.28 固件 RAR | 备用/对照，内含 `preloader_oppo6771_17197.bin` | `r15-root\firmware\a28_extracted\` |
| `MTK_AllInOne_DA_5.2152.bin` | 提供 `0x6771` DA 容器模板（只取头部与 region 表结构） | `r15-root\tools\da_candidates\MTK_AllInOne_DA_5.2152.bin` |
| `package_mtk_edl-master.zip` | “刷机匣”资源包，内含 **OPLUS 版 `MT6771_DA1.bin`** 与 **Common `MT6771_DA2.bin`**（裸签名 DA） | `r15-root\tools\mtk_edl_da\` |
| Magisk v27.0 APK | `SHA256=F511BD33…C16610`；解出 arm64/arm32 二进制与 `boot_patch.sh` | `r15-root\tools\Magisk-v27.0.apk` |

### 2.3 自写脚本

| 脚本 | 作用 |
|---|---|
| `r15-root\build_custom_da.py` | 从 `MTK_AllInOne_DA_5.2152.bin` 取 `0x6771` 记录模板，把 region1/2 换为 OPLUS DA1 / Common DA2，生成 `tools\mt6771_oplus_da_loader.bin` |
| `r15-root\patch_boot_adb.ps1` | 免 Magisk 界面：推 arm64 `magiskboot/magisk64/magiskinit/magiskpolicy`、arm32 `magisk32`、`stub.apk`、`boot_patch.sh` 到手机 `/data/local/tmp/mp`，修补 `boot.img` 并拉回 |
| `r15-root\force_preloader_winusb.py` | 提权调用 `UpdateDriverForPlugAndPlayDevicesW`，强制把 `22D9:0006` 绑定 WinUSB |
| mtkclient 补丁 | `usblib.py` 禁用 UsbDk 回退；`usb_ids.py` 注释掉 `0x20FF`（充电 HID 口，非刷机口） |

### 2.4 解锁前生成的中间文件（最终都保留）

- 自定义 DA 容器：`tools\mt6771_oplus_da_loader.bin`（553,500 字节）
- 分区备份：`backup_before_unlock\`（17 个 `.img`，约 480 MB，已逐项校验大小）
- Magisk 修补结果：`magisk_patched.img`（33,554,432 字节，SHA256 `6647F9433EE483FDE83A75A4BDF722E56D4CE5C2A2696E39179B90A3D13ED94B`）

---

## 3. 关键原理（为什么要这么做）

1. **OPPO 的 MTK 设备启用了 DAA（Download Agent Authentication）与 SBC**：直接让 mtkclient 上传它自带的通用 DA，会被 PreLoader 以 `DAA_SIG_VERIFY_FAILED (0x7024)` 拒绝；用 `reset_to_brom` 写寄存器也会 `CRYPTO_DEINIT_FAIL`。所以必须在 **PreLoader 模式**（`USB\VID_22D9&PID_0006`，三键触发）下，上传 **OPPO/OPLUS 自己签名的 DA1**。
2. **mtkclient 只认它的 AllInOne 容器格式**（`MTK_DOWNLOAD_AGENT` 头 + DA 记录 + region 表），不认裸 ARM 的 `MT6771_DA1.bin`。因此用已有的 `0x6771` 记录作模板，把 region 地址改成 OPLUS 提供的正确布局：
   - region0：`buf=0x1000, len=0x270, addr=0x50000000`（保留模板中的 DA 扩展头块）
   - region1：OPLUS `MT6771_DA1.bin`（216,632 B）→ `addr=0x200000`，`sig_len=0x100`
   - region2：Common `MT6771_DA2.bin`（328,220 B）→ `addr=0x40000000`，`sig_len=0x100`
3. **DRAM 参数（EMI）** 由 `--preloader` 传入的原厂 F.27 `preloader.img` 提供（mtkclient 提取到 EMI v36，2724 字节）。
4. **解锁不是刷 `unlock` 开关**：MT6771 上是 `da seccfg unlock` 改写 `seccfg` 分区（`SecCfgV4` 识别为 V3 hwtype，HACC AES 加密后写回）。
5. **Magisk 用的是“修补原厂 boot + 回刷 boot 分区”**，不需要 TWRP/ recovery，也不需要 root 后装 APK 才能修补：Magisk v27 APK 里带 `boot_patch.sh` 与设备架构的 `magiskboot/magiskinit/magisk64`，在手机 `/data/local/tmp` 里本地跑完即可。
6. **`adb install` 被 ColorOS 验证拦截（Failure [-99]）**：解锁后首次开机，Magisk 的 ramdisk 里 `stub.apk` 会自动装一个同名占位包 `com.topjohnwu.magisk`（versionName 1.0）。之后再用 `adb install -r Magisk-v27.0.apk` 就变成“升级已有包”，不再触发“登录 OPPO 验证”，一次成功。

---

## 4. 完整操作步骤

### 阶段 A：解锁 Bootloader

**A1. 打开开发者选项与 USB 调试**（设置→关于手机→版本信息连点版本号；开发者选项里开启“USB 调试”）。确认 `adb devices` 中设备为 `device`。

**A2. 驱动准备（Windows）**
- 用 Zadig 或 `pnputil` 为 `USB\VID_0E8D&PID_0003`（BROM）和 `USB\VID_22D9&PID_0006`（OPPO PreLoader）装 WinUSB。
- 三键进 PreLoader 后，若枚举成 `usbser`，运行 `python force_preloader_winusb.py` 强制切到 WinUSB（注册表确认 `Service=WinUSB`）。
- 不要装 UsbDk；并给 mtkclient 打补丁禁用 UsbDk 回退、屏蔽 `0E8D:20FF`（充电 HID）。

**A3. 生成自定义 DA 容器**
```powershell
D:\Tools\Python312\python.exe r15-root\build_custom_da.py
```
离线验证 `DAconfig` 选中 `HWCode:0x6771,HWSubCode:0x8a00,HWVer:0xca00`，region 为 `0x200000`/`0x40000000`，EMI version 36 len 2724。

**A4. 进入 PreLoader 并连接**
- `adb shell reboot -p` 正常关机（或长按电源 15 秒关机）。
- 同时按住 **音量上 + 音量下 + 电源键**，插入 USB，**保持按住 30 秒**。成功后屏幕保持黑屏，PnP 出现 `USB\VID_22D9&PID_0006`（WinUSB）。
- 备用：若误进 Recovery，长按电源 15 秒回系统重新关机再试。

**A5. 启动 mtkclient（注意参数顺序！）**
```powershell
$root='D:\Tools\DeepSeek Harness Work\test\r15-root'
$env:TMP="$root\tmp"; $env:TEMP="$root\tmp"; $env:PYTHONPATH="$root\pylibs"
$loader="$root\tools\mt6771_oplus_da_loader.bin"
$pre="$root\firmware\f27_extracted\preloader.img"
Set-Location "$root\mtkclient"
D:\Tools\Python312\python.exe -u -X utf8 mtk.py printgpt --loader $loader --preloader $pre --debugmode
```
> ⚠️ `--loader/--preloader/--debugmode` **必须放在子命令之后**（如 `printgpt --loader ...`）。放在前面会被子命令的默认值覆盖成 `None`，导致 mtkclient 走自动 DAA 上传分支并再次卡死 PreLoader。
> 成功标志：`Using custom loader` → `Successfully uploaded stage 1 / stage 2` → `DA Extensions successfully added at 0x4fff0000` → 打印 GPT（全盘 `0x1d1f000000`）。

**A6. 只读备份 17 个关键分区**
```powershell
$dir="$root\backup_before_unlock"
$parts='boot,recovery,seccfg,lk,lk2,para,boot_para,nvram,nvdata,nvcfg,persist,proinfo,protect1,protect2,oppo_custom,frp,md1img'
$files=($parts.Split(',') | ForEach-Object { "$dir\$_.img" }) -join ','
D:\Tools\Python312\python.exe -u -X utf8 mtk.py r $parts $files --loader $loader --preloader $pre
```
校验大小：`boot.img` 32 MiB、`recovery.img` 64 MiB、`seccfg.img` 8 MiB、`lk/lk2` 各 5 MiB、`md1img.img` 100 MiB、`nvram/nvdata` 各 64 MiB、`persist.img` 48 MiB 等；原厂 boot SHA256 `336961ee09a0c42aa96ebae12c5b74449f9e79d58dd8ac9ddc3003706167b26f`（与 OZIP 内 boot 一致）。
> 每个 mtkclient 新进程都会重新握手并上传 DA，只要手机保持在 `22D9:0006`，直接再跑即可。

**A7. 解锁（写 `seccfg`）**
```powershell
D:\Tools\Python312\python.exe -u -X utf8 mtk.py da seccfg unlock --loader $loader --preloader $pre
```
成功日志：`XFlashExt - Detected V4 Lockstate` → `SecCfgV4 - hwtype found: V3` → **`DaHandler - Successfully wrote seccfg.`**

**A8. 重启进系统，验证解锁**
```powershell
D:\Tools\Python312\python.exe -u -X utf8 mtk.py reset --loader $loader --preloader $pre
```
该命令只发复位，通常仍需**拔掉 USB、长按电源 15 秒**重新开机。开机后：
```powershell
adb -s CEDMU4YPONRWHAJJ shell "getprop ro.boot.flash.locked; getprop ro.boot.verifiedbootstate; getprop ro.boot.vbmeta.device_state"
# 0 / orange / unlocked
```

---

### 阶段 B：Magisk v27.0 免界面修补 boot

**B1. 取原厂 boot**：`backup_before_unlock\boot.img`（也可用 OZIP 解出的 boot，三者哈希一致）。

**B2. 准备 Magisk 修补载荷**：解 `Magisk-v27.0.apk`：
- `assets/boot_patch.sh`、`assets/util_functions.sh`、`assets/stub.apk`
- `lib/arm64-v8a/` 下 `libmagiskboot.so`→`magiskboot`、`libmagisk64.so`→`magisk64`、`libmagiskinit.so`→`magiskinit`、`libmagiskpolicy.so`→`magiskpolicy`
- `lib/armeabi-v7a/libmagisk32.so`→`magisk32`

**B3. 运行 `patch_boot_adb.ps1`**（约 1 分钟）：
- `adb shell rm -rf /data/local/tmp/mp && mkdir -p ...`
- `adb push` 上述文件到 `/data/local/tmp/mp`，`chmod 0755` 二进制
- 在手机上执行（`BOOTMODE=true`、`KEEPVERITY=true`、`KEEPFORCEENCRYPT=true`）：
  `sh /data/local/tmp/mp/boot_patch.sh /data/local/tmp/mp/boot.img`
- 关键日志：`Stock boot image detected` → `Patching ramdisk` → `Pre-init storage partition: cache` → `Repacking boot image`
- `adb pull /data/local/tmp/mp/new-boot.img r15-root\magisk_patched.img`
- 校验：大小 33,554,432，头 `ANDROID!`，SHA256 `6647f9433ee483fde83a75a4bdf722e56d4ce5c2a2696e39179b90a3d13ed94b`

> 这一步**不安装 APK**，也不需要手机界面操作。

---

### 阶段 C：刷入修补后的 boot 并回读校验

**C1. 关机并重复 A4**（ADB `reboot -p` 后，三键 + 插线按住 30 秒）。

**C2. 写 boot**
```powershell
D:\Tools\Python312\python.exe -u -X utf8 mtk.py w boot "$root\magisk_patched.img" --loader $loader --preloader $pre
```
- 日志：`Wrote ... to sector 1226752 with sector count 65536.`，进度 100%，`EXIT=0`。
- 中间可能出现 `DA hash mismatch (0xc0070004) ... Jumping to stage 2... Boot to succeeded.`，属非致命，DA Extensions 最终成功。
- **不要**中断或拔线。

**C3. 回读校验（设备仍在 DA 模式，直接新开进程）**
```powershell
D:\Tools\Python312\python.exe -u -X utf8 mtk.py r boot "$root\boot_after_magisk.img" --loader $loader --preloader $pre
```
比对三个文件 SHA256：`boot_after_magisk.img` == `magisk_patched.img`（`6647f943…ed94b`）≠ 原厂 `336961ee…7b26f`。一致才重启。

**C4. 重启**：拔线 + 长按电源 15 秒，出现橙色警告后正常进 ColorOS。

---

### 阶段 D：Magisk 管理器安装、初始化、验证 root

**D1. 安装 APK**
- 首次直接 `adb install -r Magisk-v27.0.apk` 报 `Failure [-99]`（ColorOS 弹“需要验证身份/登录 OPPO 账号”）。
- **不需要登录**：解锁后的 boot 首次开机时，Magisk 已通过 ramdisk 的 `stub.apk` 自动装了占位包 `com.topjohnwu.magisk`（v1.0）。待 stub 下载动作结束（或直接忽略），再执行：
  ```powershell
  adb -s CEDMU4YPONRWHAJJ install -r r15-root\tools\Magisk-v27.0.apk
  # Performing Streamed Install / Success
  ```
  系统视为“更新已有应用”，绕过未知来源验证。之后 `dumpsys package com.topjohnwu.magisk` 显示 `versionName=27.0 / versionCode=27000`。

**D2. 首次运行初始化**
- `adb shell monkey -p com.topjohnwu.magisk -c android.intent.category.LAUNCHER 1` 打开 Magisk。
- 弹出 **“需要修复运行环境”**（“需要一些额外的安装才能使 Magisk 正常工作，完成后自动重启”）→ 点 **确定**（uiautomator 定位 `bounds [732,1254][996,1398]`，`input tap 864 1326`）。
- 手机自动重启。

**D3. 验证 root**
```powershell
adb -s CEDMU4YPONRWHAJJ shell "su -c id"
# uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0
adb -s CEDMU4YPONRWHAJJ shell "su -c 'magisk -v; magisk -V; getenforce; ls -ld /data/adb/magisk'"
# 27.0:MAGISK:R / 27000 / Enforcing / /data/adb/magisk
```
Magisk 主页（`shot_magisk_home.png`）：当前 **27.0 (27000)**，Zygisk 否，Ramdisk 是，App 27.0。首次 `su` 时会出现 `SuRequestActivity` 超级用户请求，批准即可。

---

## 5. 踩坑与排错记录

| 现象 | 原因 | 解决 |
|---|---|---|
| 装 UsbDk 后电脑蓝屏 | UsbDk 与系统冲突 | 卸载 UsbDk；`usblib.py` 禁用它 |
| PreLoader 枚举成 `usbser` 或 HID `0E8D:20FF` | 驱动未绑 WinUSB / 扫错设备 | `force_preloader_winusb.py` 强切；`usb_ids.py` 去掉 `20FF` |
| `upload_data failed ... DAA_SIG_VERIFY_FAILED (0x7024)` 后卡死 | 用了通用 DA，被 DAA 拒绝 | 用 OPLUS 签名 DA1 + Common DA2 自制容器 |
| `reset_to_brom` → `CRYPTO_DEINIT_FAIL` | 寄存器写操作被拒 | 不要再用，三键重新进 PreLoader |
| 明明传了 `--loader` 日志却仍是自动流程 | argparse：选项放在子命令前被默认值覆盖成 None | 一律放到子命令后：`mtk.py printgpt --loader ... --preloader ...` |
| 进 Recovery 而不是 PreLoader | 三键没同时按实或提前松手 | 手机平放、双手同时压音量上+下+电源，插线后保持 30 秒 |
| 写 boot 日志出现 `DA hash mismatch` | DA2 阶段一次校验差异，自动跳转恢复 | 非致命；以完整 100% + 回读 SHA256 一致为准 |
| `adb install` → `Failure [-99]`，手机要登录 OPPO | ColorOS 安装验证 | 等 Magisk 自动装好 stub 后 `adb install -r` 变“更新”，或见下备份方式 |
| GitHub 下载 Magisk 超时/SSL EOF | 网络 | 用 api.github.com release asset 地址下载，核验 SHA256 |
| stub 弹“正在下载 Magisk”后消失 | stub 联网下完整 APK，网络不通失败 | 直接用本地 APK `adb install -r` 覆盖升级 |

**备用安装思路**（本次不需要，未验证）：用 root 后 `su -c pm install`，或临时停用 ColorOS 的安全中心/安装验证组件再装，装完恢复。

---

## 6. 备份与回滚

- 全部备份在 `r15-root\backup_before_unlock\`（生成于任何写入之前）。
- 恢复原厂 boot（回滚 root，保留解锁）：
  ```powershell
  # 关機→三键进 PreLoader 后
  D:\Tools\Python312\python.exe -u -X utf8 mtk.py w boot "$root\backup_before_unlock\boot.img" --loader $loader --preloader $pre
  ```
- 回锁（不建议随意做）：用同一 DA 写回 `backup_before_unlock\seccfg.img`，或 `mtk.py da seccfg lock --loader ... --preloader ...`；回锁前必须先还原原厂 boot，否则可能无法开机。
- 系统内也可用 Magisk App → “卸载 Magisk → 还原原厂镜像”。

---

## 7. 后续注意事项

- **不要接系统 OTA**：更新会覆写 boot、可能丢失 root 甚至重新上锁。要升级先回原厂 boot → OTA → 重新修补当前版本 boot → 再刷。
- Magisk 提示 App 有 30.6 可更新；当前 27.0 工作正常，可不更。若更新 App 直接 `adb install -r` 新 APK（走“更新”通道，不再要 OPPO 验证）。
- 开机橙色“设备已解锁”警告属正常；`Zygisk` 目前为“否”，需要可在 Magisk 设置中开。
- 解锁后首次开机会触发 Google/OPPO 一些重验，属正常；数据未丢。
- 保留 `tools\mt6771_oplus_da_loader.bin` 与 `firmware\f27_extracted\preloader.img`：以后任何刷写/救砖都要用这一对。
