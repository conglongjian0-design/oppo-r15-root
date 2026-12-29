# OPPO R15 Root 实录（PACM00 / F.27）

我原本想用这台旧 R15 帮家里的电脑远程开机。配好 UU 远程后，我又想试试能不能给手机拿到 Root 权限。第一次卡在 Fastboot，屏幕上的白字一闪就过去了。后来我用另一台手机录下开机过程，才看清报错。

**机型说明**　我这台手机在「关于手机」里显示的型号是 `PACM00`，搭载联发科 Helio P60。OPPO 同期发布的 R15 梦镜版搭载骁龙 660。本文记录的是 `PACM00` 上的实测过程，固件版本为 `PACM00_11_F.27`。[两款机型的发布信息](https://www.ithome.com/0/353/471.htm)

**最终结果**　Bootloader 已解锁，Magisk 27.0 生效，手机正常启动，原有数据保留。这个结果只代表本次操作，解锁前仍要备份重要数据。

## 设备和版本

| 项目 | 实测信息 |
| --- | --- |
| 型号 | OPPO R15，PACM00 |
| 处理器 | 联发科 Helio P60（MT6771） |
| 系统 | Android 10，ColorOS 7.1 |
| 固件 | `PACM00_11_F.27` |
| Root 管理器 | Magisk 27.0（27000） |

## 1. 先让电脑认出手机

我在 Windows 上用 PowerShell 操作，准备了 [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) 和 [Magisk 27.0](https://github.com/topjohnwu/Magisk/releases/tag/v27.0)。下面的命令在只有一台手机连接的情况下使用。先打开 `platform-tools` 文件夹，在这里打开 PowerShell。

1. 手机进入「设置 → 关于手机 → 版本信息」，连续点 7 次「版本号」。
2. 回到「设置 → 其他设置 → 开发者选项」，打开「USB 调试」。
3. 用能传数据的 USB 线接电脑，解锁屏幕，运行下面的命令。

```powershell
.\adb.exe devices
```

我第一次接上去，Windows 显示的是 **MIDI**，ADB 列表是空的。下拉手机通知栏，把 USB 用途改成「传输文件」后，Windows 能看到 OPPO R15，ADB 还是空的。我重新确认了 USB 调试开关，手机才出现在 ADB 列表里。

| ADB 显示 | 我怎么处理 |
| --- | --- |
| 只有 `List of devices attached` | 检查数据线、USB 用途和 USB 调试开关。 |
| `unauthorized` | 解锁手机，确认是自己的电脑，在「允许 USB 调试吗？」弹窗里点「允许」。 |
| `device` | 连接成功，可以读取系统信息。 |

这台手机重启后有时会回到 MIDI 模式。碰到 ADB 列表重新变空，我会先检查手机的 USB 用途。[ADB 官方说明](https://developer.android.com/tools/adb)

## 2. 核对型号，确认解锁状态

我把下面几条命令分别跑了一遍，方便和解锁后的结果对照。

```powershell
.\adb.exe shell getprop ro.product.model
.\adb.exe shell getprop ro.build.display.id
.\adb.exe shell getprop ro.board.platform
.\adb.exe shell getprop sys.oem_unlock_allowed
.\adb.exe shell getprop ro.boot.flash.locked
.\adb.exe shell getprop ro.boot.vbmeta.device_state
.\adb.exe shell getprop ro.boot.verifiedbootstate
```

前三项分别是 `PACM00`、`PACM00_11_F.27`、`mt6771`。后面几项的变化更有用。

| 检查项 | 初次连接 | 打开 OEM 解锁后 | 解锁完成后 |
| --- | --- | --- | --- |
| `sys.oem_unlock_allowed` | 0 | 1 | 未记录 |
| `ro.boot.flash.locked` | 1 | 1 | 0 |
| `ro.boot.vbmeta.device_state` | locked | locked | unlocked |
| `ro.boot.verifiedbootstate` | green | green | orange |

**第一次卡在 Fastboot。** 我在开发者选项里打开「OEM 解锁」，随后尝试进入引导程序。

```powershell
.\adb.exe reboot bootloader
.\fastboot.exe devices
```

第一次只看到黑底白字闪了几秒，手机就回到 OPPO 开机画面。第二次我用另一台手机录像，同时让电脑连续检测了 38 秒，仍然没有识别到 Fastboot。暂停录像才读到这两行：

```text
the serial is not match
fastboot_unlock_verify fail
```

手机已经允许发起解锁，但厂商校验失败。此时 USB 调试已经正常，问题出在进入 Fastboot 时的校验。我在这里停止了常规 Fastboot 流程。

## 3. 备份和解锁时遇到的问题

我把这次用到的文件放在 `r15-root` 目录里。**从这里开始，PowerShell 示例都在 `r15-root` 目录运行**，其中 `platform-tools`、`backup_before_unlock` 和 `tools` 是它的子目录。

写入前我备份了 17 个分区镜像，合计约 480 MB，逐个核对了大小。原厂启动镜像是 `backup_before_unlock\boot.img`，大小为 32 MiB。备份里包含设备专属数据，我把它们留在本地。

```powershell
Get-ChildItem .\backup_before_unlock -Filter *.img -File |
    Select-Object Name, Length
Get-FileHash .\backup_before_unlock\boot.img -Algorithm SHA256
```

后续我用联发科工具完成了解锁。这里记录当时的报错和判断依据。**如果手机仍显示 `locked`，先停在这一步。** 后面的 Magisk 操作以已解锁为前提，本文省略了绕过厂商校验的操作。

| 当时看到的现象 | 我怎么判断和处理 |
| --- | --- |
| 安装 UsbDk 后电脑花屏、重启 | Windows 记录了蓝屏码 `0x00000050`。我卸载了 UsbDk，后续不再使用它。崩溃原因没有通过转储文件确认。 |
| 设备管理器显示 `usbser` 或 HID，或手机进入 Recovery | 电脑识别到了设备，但当前连接状态不符合工具预期。我退出这次操作，重新检查设备状态。 |
| `DAA_SIG_VERIFY_FAILED (0x7024)`，随后卡住 | 手机拒绝了工具提交的文件。我停止了这次尝试，没把它当成普通的 USB 断连。 |
| `CRYPTO_DEINIT_FAIL` | 这次复位没有成功。我重新开机，再通过 ADB 检查状态。 |

解锁后，手机开机显示橙色警告。我重新运行第 2 节的检查命令，看到 `0`、`unlocked` 和 `orange`，才继续处理启动镜像。

## 4. 用 Magisk 27.0 修补原厂 boot

我从手机备份里取出 `boot.img`，和 F.27 官方固件里提取出的镜像比较。两者 SHA-256 一致。搜索时还见过 F.26 的包，我没有用它。

下载 Magisk 时遇到超时和 `SSL EOF`，后来从 GitHub 官方 Release 的附件地址下载成功，再核对文件哈希。我把下载的 APK 保存为 `tools\Magisk-v27.0.apk`。

```powershell
Get-FileHash .\tools\Magisk-v27.0.apk -Algorithm SHA256
```

我当时记录的 APK 哈希以 `F511BD33` 开头、以 `C16610` 结尾。这里只保留了首尾，不能用来做完整的文件校验。

### 我这次实际用的方式

我用自己写的 `patch_boot_adb.ps1` 调用 Magisk 的修补脚本。脚本只在本地留存。以下是它做的事，方便对照日志：

1. 从 APK 里取出 `boot_patch.sh`、`util_functions.sh`、`stub.apk` 和对应架构的 Magisk 二进制文件。
2. 通过 ADB 把这些文件和原厂 `boot.img` 放到手机的临时工作目录 `/data/local/tmp/mp`。
3. 在手机上执行 Magisk 自带的修补脚本。我的记录里 `BOOTMODE`、`KEEPVERITY` 和 `KEEPFORCEENCRYPT` 都是 `true`。
4. 把生成的 `new-boot.img` 拉回电脑，保存为 `magisk_patched.img`。

这一段大约花了 1 分钟。日志里我重点看了这几行：

```text
Stock boot image detected
Patching ramdisk
Pre-init storage partition: cache
Repacking boot image
```

### 用 Magisk App 操作的读者

下面是官方 App 的操作路径，和我当时用的脚本分开写。如果手机已经解锁、Magisk 首页显示 `Ramdisk: Yes`，并且已经确认这台设备使用 `boot.img`，可以按[官方安装指南](https://topjohnwu.github.io/Magisk/install.html)在**同一台手机**上修补自己的原厂镜像。先把本机备份的镜像复制到手机：

```powershell
.\platform-tools\adb.exe push .\backup_before_unlock\boot.img /sdcard/Download/boot.img
```

打开 Magisk，点「安装」，选择「选择并修补一个文件」，选中刚传入的 `boot.img`。完成后查看日志里的输出文件名，再把它拉回电脑。下面的命令会列出文件名，复制时请用实际名称替换示例中的文件名。

```powershell
.\platform-tools\adb.exe shell ls /sdcard/Download/magisk_patched*
.\platform-tools\adb.exe pull /sdcard/Download/magisk_patched-xxxxx.img .\magisk_patched.img
```

## 5. 写入后先读回，再决定是否重启

这台 R15 的 Fastboot 入口一直有问题。我是在已解锁状态下用联发科工具写入 `boot` 分区，随后将该分区读回，另存为 `boot_after_magisk.img`。

写入途中出现过 `DA hash mismatch (0xc0070004)`。我没有仅凭这行日志判断成败。后面工具继续执行，显示写入完成、进度 100%、`EXIT=0`。我又做了一次完整的 SHA-256 比对。

```powershell
$stock = Get-FileHash .\backup_before_unlock\boot.img -Algorithm SHA256
$patched = Get-FileHash .\magisk_patched.img -Algorithm SHA256
$readback = Get-FileHash .\boot_after_magisk.img -Algorithm SHA256
$stock, $patched, $readback | Format-Table Hash, Path -AutoSize
$patched.Hash -eq $readback.Hash
$stock.Hash -ne $patched.Hash
```

| 文件 | SHA-256 |
| --- | --- |
| 原厂启动镜像 | `336961ee…7b26f` |
| Magisk 修补后的镜像 | `6647f9433ee483fde83a75a4bdf722e56d4ce5c2a2696e39179b90a3d13ed94b` |
| 写入后读回的镜像 | 与修补后的镜像完全一致 |

两条比较都返回 `True`。我这次修补后的镜像是 33,554,432 字节，读回的内容与修补文件逐字节一致。**这个哈希只对应我这一次生成的镜像。** 如果读回结果不同，或者写入中断，不能把这次的处理经验套过去。

确认后我拔掉数据线，长按电源键约 15 秒。屏幕出现橙色警告，随后正常进入 ColorOS。

## 6. 解决 Magisk 安装报错

第一次用 ADB 安装管理器时，ColorOS 提示需要验证身份，电脑端返回 `Failure [-99]`。手机随后又短暂弹出「正在下载 Magisk」，很快就消失了。

首次启动时，Magisk 在系统里放了一个同包名的占位应用。我等下载提示消失后，用本地的完整 APK 更新了这个应用。下面第一条命令可以用来确认包名，第二条是我实际执行的更新命令：

```powershell
.\platform-tools\adb.exe shell pm path com.topjohnwu.magisk
.\platform-tools\adb.exe install -r .\tools\Magisk-v27.0.apk
```

这次终端显示 `Performing Streamed Install`，最后返回 `Success`。这段记录只适用于当时已有同包名应用的情况。如果仍有身份验证提示，按系统提示完成验证。

打开 Magisk 后，看到「需要修复运行环境」。我点了「确定」，等手机自动重启，再重新连接 ADB。

## 7. 验证 Root 是否真的生效

我在 PowerShell 里运行下面的命令，第一次调用 `su` 时，手机弹出了超级用户授权请求。我确认是自己发起的请求后才批准。

```powershell
.\platform-tools\adb.exe shell "su -c id"
.\platform-tools\adb.exe shell "su -c 'magisk -v; magisk -V; getenforce'"
```

```text
uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0
```

| 检查项 | 结果 |
| --- | --- |
| Bootloader | `ro.boot.flash.locked=0` |
| Verified Boot | `orange` |
| Magisk | 27.0（27000） |
| SELinux | `Enforcing` |
| Ramdisk | 是 |
| Zygisk | 否 |

## 8. 这次留下的备份和教训

- **刷机包来源。** 有个下载包宣称是官方 ROM，解压后却出现了 Windows 安装程序。运行后，火绒在临时进程的内存里检出了 `Trojan/ShellLoader.ayd`。后来才确认，包里找不到匹配的 F.27 启动镜像。
- **保留备份。** 我把原厂 `boot.img`、修补后的镜像、读回副本和校验记录分别保存。需要撤销 Root 时，可先查看 Magisk 的「卸载 Magisk → 还原原厂镜像」选项。此次没有实测回滚。
- **系统更新。** OTA 可能覆盖启动镜像。更新后要重新核对固件版本，避免把 F.27 的修补文件用在其他版本上。
