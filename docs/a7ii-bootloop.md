# [ILCE-7M2 / α7 II] Boot loop after a System Error: a half-written `packages.xml` in Sony's Android data backup, diagnosed and repaired over SWD

**TL;DR**
- **Symptom.** An α7 II (FW 4.01) got a "System Error" while my own PMCA app had Wi-Fi up, and from then on it boot-looped: three attempts of ~0.9 s live view without OSD, ~4 s off each, then it stayed off. No USB except the power controller's `054c:0994` "USB Charger" between attempts.
- **Diagnosis.** The α7 II has **no SWD test points**: SWCLK/SWDIO go to an unpopulated debug connector (CN4906) through unpopulated resistors R4911/R4912 on side B of the main board (SY-1049). Thin wires on those pads gave SWD. The kernel `klog` and the Android logger are at the same addresses as on the α7R II. Every warm boot, Android's **`system_server` dies** while re-reading its package list:
  `ArrayIndexOutOfBoundsException` in `KXmlParser.fillBuffer` ← `Settings.readPermissionsLPw` ← `PackageManagerService.syncAppsFromFilesystemToRam` ← `SyncAndroidService.Resume`. The watchdog resets the camera about 4 s later.
- **Cause.** The System Error cut the power while Android was writing `/data/system/packages.xml`. On these cameras `/data/data` and `/data/system` live in RAM disks that Sony saves to two ext2 images in `/android/data/backup/bk1.bak` and `bk2.bak`, and reloads at **every** resume. Both images held the half-written file (1216 bytes, cut off mid-word), plus a cut-off `packages.list` and a junk-padded `appwidgets.xml`.
- **Fix.**
  1. SWD: force the `\updater\mode` check in Loader3 (`r0 := 0` at **`0xc01f158a`**, the α7 II's own address). The camera boots the Sony updater (USB `054c:03e2`).
  2. `pmca updatershell`: mount the Android data partition read-only and pull both `.bak` files.
  3. On the PC: remove the three broken files from the `/data/system` image (`debugfs`), clean up with `e2fsck`. The header and the `/data/data` image stay byte-identical.
  4. Second updater session: check the camera still has the originals (md5), push the repaired files, verify, unmount.
  5. Power-cycle. The camera starts normally and asks for area/date/time. Android rebuilt its package list.

  Only CPU register `r0` was changed over SWD. On flash, only the two backup images were rewritten.

All OpenOCD configs, scripts and log excerpts are in `tools/a7ii/` and `logs/a7ii/` (see [Files](#files)).

---

## 1. Background and symptoms

| | |
|---|---|
| Camera | Sony ILCE-7M2 (α7 II), firmware 4.01, CXD90014, Loader3 **Ver.33.02.23 (Sep 18 2014)** |
| What happened | My own PMCA app had brought up Wi-Fi itself (for an SSH/SFTP server). Opening Sony's own "Display MAC Address" screen started Sony's Wi-Fi stack on the same chip and gave a **System Error**. The camera worked once more after that; a second System Error the same way, and then the boot loop. |
| Symptom | Power on: ~0.9 s live view **without OSD**, then off for ~4 s, period ~4.9 s. Exactly 3 attempts, then it stays off. The same with or without SD card or lens, and with two charged batteries. The power switch can't stop a cycle once it runs. |
| USB during the loop | Only `054c:0994` "USB Charger" between attempts (a dummy HID of the power controller, see §2). No MTP, no mass storage, no updater. |
| UART | The kernel runs with `console=ttynull`; the debug UART is on CN4906 pins 12/13 (not tried). |

## 2. Hardware access: SWD on R4911/R4912 (SY-1049 side B)

Per the Level-3 service manual of the ILCE-7M2 (board **SY-1049**):

| Signal | IC6000 ball | Path | Where |
|---|---|---|---|
| **SWCLK** | W25 | **R4911** (XX), bridged by **COM499**, to CN4906 pin 6 `TCK(SWCLK)` | side B, next to the CN4906 footprint |
| **SWDIO** | W26 | **R4912** (XX), bridged by **COM501**, to CN4906 pin 5 `TMS(SWDIO)` | same |
| GND | – | – | chassis |

- **No round test points.** CL1100–CL1103 exist on this board too, but here they are `FRC_RTG_*` signals, **not** SWD. Don't probe them expecting SWD.
- On my board **COM499/COM501 were closed** (the copper bridges in parallel with the empty resistor footprints), so both pads of R4911 are SWCLK and both pads of R4912 are SWDIO. A continuity check between "SoC side" and "connector side" is therefore meaningless here. Measure yours.
- CN4906 (18-pin footprint, XX) also carries `DEBUG_UART0_TXD/RXD` (12/13), `BOOT_MODE_1` (15, = `FIQ` through R4910 XX), `DEBUG_MODE` (2) and the power controller's JTAG (`TCK_DWN`/`TMS_DWN` through R4915/R4916 XX). Keep R4915/R4916 empty and free of solder bridges, or the SoC's SWD ends up on the power controller's JTAG.
- **Power on the bench was the hard part.** The battery flex (BT-2008 → **CN4909**, 39 pins: `BATT_UNREG` 15–26, `E_BATT_GND` 28–39, battery detect `XBATT_1_IN` 6, InfoLITHIUM data `BATT_1_IB` 27) and the power switch flex (RL-1037 → **CN4911**, `XPOWER_SW` on pin 21) both plug in on **side A**, on different edges of the board. With side B facing up, neither can be connected. Sewing needles or PCBite probes were therefore no option. I soldered two thin wires to the R4911/R4912 pads instead and put the board back into the camera, with all flexes connected normally.
  - Side note: `XPOWER_SW` is also reachable on side B, at **C0706** (0.1 µF to ground); bridging it equals "switch on". I didn't need it in the end.
- I kept the wires: they now end in a 2.5mm hole behind the SD card door.
- **Power controller vs. SoC on USB:** IC5600 (ROHM **BD11600NUX**) switches D+/D− between the SoC and IC5700 (**MB9AF004**, an FM3 Cortex-M3: the power controller "Darwin", the `_DWN` signals). The `054c:0994` "USB Charger" in the loop is Darwin, not the SoC.
- **Battery-insert round:** after a battery goes in, Loader3 runs for ~1–2 s and switches off by itself (the pads show 3.15 V for about a second); only the power switch starts a real boot. That second is already enough for SWD identification and memory reads.

**Probe:** RP2040 board with the official `debugprobe_on_pico.uf2` (CMSIS-DAPv2, `2e8a:000c`): GP2 = SWCLK, GP3 = SWDIO, 100 Ω in series each, GND to the chassis, no 3V3. Fedora's OpenOCD (0.12.0+dev snapshot) needs **`cmsis-dap backend usb_bulk`**; without it: "The hostname or IP address of the CMSIS-DAP adapter must be specified".

### Photos

| | |
|---|---|
| ![SWD wires on R4911/R4912](images/a7ii_swd_wires_r4911_r4912.jpg) | ![Teardown](images/a7ii_teardown.jpg) |
| SY-1049 side B: the two wires on R4911/R4912, next to the empty CN4906 footprint (the row of pads to the left). The ML621 RTC cell is in the background. | Teardown: rear section removed, side A. The SoC (with the RAM on top) is the large chip left of the "SONY" chip. |
| ![Probing setup](images/a7ii_probing_setup.jpg) | ![Fixed](images/a7ii_fixed_set_area_date_time.jpg) |
| Board back in the camera with all flexes connected, the wires going out to the probe. | After the fix: the first normal start asks for area/date/time. |

![Wires behind the SD door](images/a7ii_wires_behind_sd_door.jpg)

*The wires stayed: they now end in a small hole behind the SD card door, for next time.*

**Speed:** I started at 50 kHz. A BootROM read test (`tools/a7ii/speed_test.cfg`: 1 KiB read twice per clock, compared against the 50 kHz read) was bit-exact at every requested clock up to 8 MHz (the probe may cap the real clock lower), with soldered thin wires. I used **2 MHz** for everything after that; the whole 256 KiB Android log then fits into one ~4 s cycle.

## 3. Read-only stages

```
SWD DPIDR 0x3ba02477                                   (same as α7R II / a5000)
BootROM 0xffff0000, 24 KiB: sha256 81a17e039a2debfe589b127e12384ed4d7c2ba0d0c819238d0b021b466246026   (identical)
Loader3 0xc01f0000, 0x21000: "Loader3 Ver.33.02.23 (Sep 18 2014 19:36:13)"
```
- **Loader3 is again a different build.** Only the vector table at `0xc01f0000` matches the α7R II reference blocks in `stufe3_updater_erzwingen.cfg`. The code around the updater check is the α7R II's shifted by −0x18, with different `bl` offsets (26/40, 17/24 and 35/40 equal halfwords in three of its blocks; the updater loader is at +6 instead).
- PC samples (`stage1_pc_sample.cfg`, `stage2_poll_pc_klog.cfg`) during a cycle: ~2 s in Loader3 (`0xc01fxxxx`), then the kernel (`0x4004xxxx`/`0x402exxxx`) and modules (`0x43xxxxxx`/`0x3f0xxxxx`), then a reset.
- **klog** at `PA 0x834e0000`, magic `klog`, the same as on the α7R II. Its length grew with every attempt (`0x5c6f → 0x6e05 → … → 0xa5af`), so RAM survives the reset. Each cycle (`logs/a7ii/02_bootloop_klog_one_cycle.txt`):
  ```
  WARMBOOT
  klog: keep logging buffer: 0x00020000@0x834e0000, magic wrong nbit: 0
  ... CPU1..3 is up ... UDIF: resume start: unified drivers ... (all of them, incl. mmc_drv and liro)
  UDIF: resume end:   unified drivers
  Restarting tasks ... done.
  EXT2-fs (ram8): warning: mounting unchecked fs, running e2fsck is recommended
  EXT2-fs (ram9): warning: mounting unchecked fs, running e2fsck is recommended
            <- then nothing; ~4 s later the reset
  ```
  So the kernel and all drivers resume fine; user space dies. `ram8`/`ram9` are the `/data/data` and `/data/system` RAM disks (§5).
- **Android logger** `log_main` at `PA 0x8345ffc0`, 256 KiB (`stage2_alog_dump.cfg`, decoded with `tools/alog_lesen.py`):
  ```
  3.062971  V/SyncAndroidService: :Resume: im_type=8
  3.092246  D/PackageManager: The following path will be sync !!: /data/app /data/app-private
  3.117073  W/dalvikvm: threadid=58: thread exiting with uncaught exception (group=0x57f0300)
  3.276715  E/AndroidRuntime: *** FATAL EXCEPTION IN SYSTEM PROCESS: Thread-71
  java.lang.ArrayIndexOutOfBoundsException: src.length=8192 srcPos=1 dst.length=8192 dstPos=0 length=-1
  	at org.kxml2.io.KXmlParser.fillBuffer(KXmlParser.java:1489)
  	...
  	at com.android.server.pm.Settings.readPermissionsLPw(Settings.java:1763)
  	at com.android.server.pm.Settings.readLPw(Settings.java:1552)
  	at com.android.server.pm.PackageManagerService.syncAppsFromFilesystemToRam(PackageManagerService.java:9710)
  	at com.android.server.SyncAndroidService.Resume(SyncAndroidService.java:161)
  ```
  Full excerpt: `logs/a7ii/03_bootloop_logcat_crash.txt`.

## 4. Stage 3: forcing the Sony updater (α7 II addresses)

Found in the Loader3 dump by locating the `\updater\mode` string and the Thumb `adr` that loads it:

| What | α7R II (FW 4.01) | **α7 II (FW 4.01)** |
|---|---|---|
| `chk_updater()` | `0xc01f1584` | **`0xc01f156c`** (`fat_mount`, then `adr r0, "\updater\mode"` at `0xc01f1584`, `bl 0xc01f3fe2`) |
| **`cmp r0,#0` after the file check** | `0xc01f15a2` | **`0xc01f158a`** |
| callers of `chk_updater` | 7 | 7 (`c01f1190 c01f16ea c01f16f6 c01f71cc c01f737e c01f8b4c c01f8b9e`) |
| `set_bootmode(r0)` | `0xc01f152c` | **`0xc01f1514`** |
| its call from BOM (lr) | `0xc01f1732` (`0xc01f1737`) | **`0xc01f171a` (`0xc01f171f`)** |
| updater loader (success marker) | `0xc01f1362` | **`0xc01f1368`**, called from the main switch at `0xc01f1324` |

`tools/a7ii/stage3_force_updater.cfg` is PrintStructor's stage 3 with these addresses and five read-back blocks from my own dump (it aborts on any difference). Result (`logs/a7ii/01_stage3_force_updater.txt`):
```
     1 ms  Kern 0 im Loader3 (PCSR c01f4bfd) -> anhalten
    70 ms  Code-Abgleich OK (5 Blöcke identisch mit our dump of 2026-12-08).
   344 ms  Treffer chk_updater: r0 fffffed2 -> 00000000 (zurückgelesen 00000000)
   445 ms  Treffer chk_updater: r0 fffffed2 -> 00000000 (zurückgelesen 00000000)
   544 ms  Treffer set_bootmode aus BOM (lr c01f171f): Modus 3 -> 3 (zurückgelesen 3)
   644 ms  Treffer Updater-Lader 0xc01f1368 -> ERFOLG. Breakpoints entfernen, Kamera läuft weiter.
```
**Stage 3 worked on every one of 11 runs**, usually in the first cycle. `054c:03e2` appeared ~35 s later.

**But the updater didn't always survive.** In 5 of 11 runs it ran for ~30–40 s (PC samples in the updater kernel), then the camera switched off before the red LED came on, and Darwin's `0994` came back. I didn't find the cause. What seemed to help (4 of the last 5 runs): battery and USB out; battery in, power switch on **with USB still unplugged**; plug USB in once the red LED is on. `run_chain.sh` waits for exactly that.

## 5. The repair

### 5.1 Sony's Android data backups
`/android/data/backup/bk1.bak` and `bk2.bak` (1 310 732 bytes each, on the vfat partition `nflasha17`) are:

| Offset | Size | Content |
|---|---|---|
| 0 | 12 | header, big-endian (`0000e80e 00001000 00000400` / `0000e70e …`; the first word differs between the two files) |
| 12 | 1 MiB | ext2 image of `/data/data` (→ `/dev/ram8`) |
| 12 + 1 MiB | 256 KiB | ext2 image of `/data/system` (→ `/dev/ram9`): `packages.xml`, `packages.list`, `users/0/…` |

Sony's `libSyncAndroid.so` mounts these at every resume (the `EXT2-fs (ram8/ram9)` lines above) and writes them back from RAM; strings in it mention `select_bk_file`, `dd … bk1.bak of=… bk2.bak` and, for some cases, "deleting packages.xml,list". In my case **both files had identical, broken `/data/system` contents**, all timestamped at the System Error (`logs/a7ii/06_bk_e2fsck_before_after.txt`):
- `packages.xml`: 1216 bytes, ends in `<item name="and` (parse error line 18);
- `packages.list`: 180 bytes, ends in `com.sony.scalar.lib.webapi`;
- `users/0/appwidgets.xml`: 33 908 bytes: a complete `<gs />` followed by 33 KB of zeros and stale blocks;
- ext2 errors: `/users/0/package-restrictions.xml` points to a deleted inode (37), and an unattached inode 36 (a half-written 64-byte usage-stats file).

### 5.2 Pulling them (read-only)
The updater shell: `/tmp` is read-only, the data partition is `/dev/nflasha17` (vfat; `/proc/partitions` calls it `nflasha0p17`), `/mnt` works as mount point, there is no `head`/`od`/`tr`. `updatershell_session.py backup` mounts it with `-o ro`, prints the md5 sums, pulls both files and unmounts (`logs/a7ii/04_updatershell_backup_session.txt`).

### 5.3 Fixing them on the PC
`tools/a7ii/fix_bk.sh IN.bak OUT.bak`: cuts out the `/data/system` image, `debugfs -w -R "rm …"` for `/packages.xml`, `/packages.list` and `/users/0/appwidgets.xml`, `e2fsck -fy` (clears the dangling entry, puts the orphan into `lost+found`), `e2fsck -fn` (must be clean), and reassembles the file. The header and the `/data/data` image stay byte-identical (`cmp`). Android rebuilds all three files at the next start. Re-running it gives the same result apart from ext2 timestamps (superblock `s_mtime`/`s_lastcheck`, inode times).

### 5.4 Writing them back
`updatershell_session.py restore FIXEDDIR MD5_BK1 MD5_BK2`: mounts `nflasha17` read-write, **stops without writing** unless the camera's files still have the md5 sums of the pulled originals, pushes the repaired files, `sync`, compares their md5 with the local files, unmounts (`logs/a7ii/05_updatershell_restore_session.txt`).

After removing the battery (as in the a5000 write-up, the power switch alone doesn't end an updater session) the camera started normally and asked for area/date/time; the clock had been lost after all the battery swaps. Watched over SWD: one boot, the klog length stays put, no resets (`logs/a7ii/07_first_boot_after_fix.txt`).

## 6. Pitfalls I ran into
- **USB passthrough into a VM:** with QEMU/libvirt USB passthrough, every USB reset of the updater appeared in the guest as a **new** device while the old one stayed: up to four copies of `03e2` with the same serial, of which only the newest answered. PMCA picks the first one and fails. `tools/a7ii/pmca_skip_dead.py` runs PMCA with a device listing that skips devices that don't answer. Also tell `usb-storage` to leave the updater alone, on the host **and** in the guest: `echo 054c:03e2:i > /sys/module/usb_storage/parameters/quirks`.
- **PMCA's `shell` command swallows all piped stdin**, so a here-document with `shell … exit … pull …` never reaches the `pull`. And an updater whose session ended abnormally (EOF) hangs at "Initializing firmware update" for the next session, until a full power cycle. Hence `updatershell_session.py` (pexpect, one command at a time, one clean session).
- **OpenOCD:** don't call `init` in a retry loop within one session: it ended in an assertion in `cmsis_dap.c` and left the probe unresponsive until it was re-plugged. Wait in the shell until the DP answers, then start the session with a single `init` and use `dap init` after power losses. With `-defer-examine` mem-APs, call `arp_examine` (again after every `dap init`), or `read_memory` fails. And `echo` goes to stderr.

## 7. Lessons
- **The snapshot (WBI) was innocent this time.** The kernel and all drivers resumed fine on every cycle; the bad state lived in Sony's Android data backups, which are reloaded at every resume. A boot loop with live view but no OSD can be user space, so read `klog` and the Android log before suspecting the snapshot.
- **Sony's backup scheme turns one interrupted write into a permanent boot loop:** `system_server` has no fallback for a broken `packages.xml`, and both backup copies got the same broken state.
- For PMCA app developers: never let your app cause a System Error while Android may be writing. On the α7 II, Sony's "Display MAC Address" screen ignores the inhibit table and starts Sony's Wi-Fi even if your app holds the chip.
- **Verify Loader3 addresses on your own camera,** even across bodies with the same firmware version (α7R II and α7 II both run 4.01).

## Files

`tools/a7ii/` (OpenOCD 0.12 configs and scripts, α7 II addresses):

| File | Purpose |
|---|---|
| `stage1_pc_sample.cfg` | core-0 PC samples (read-only); prints `NOINIT` when the SoC has no power |
| `speed_test.cfg` | BootROM read at increasing SWD clock, compared with the 50 kHz read (read-only) |
| `stage2_loader3_bootrom_dump.cfg` | dump Loader3 and the BootROM in 4 KiB chunks across cycles (read-only) |
| `stage2_poll_pc_klog.cfg` | poll PC and the klog header across cycles (read-only) |
| `stage2_alog_dump.cfg` | dump Android `log_main` across cycles (read-only) |
| `stage3_force_updater.cfg` | **writes `r0` only**: force updater mode (α7 II FW 4.01 addresses, read-back verified) |
| `run_chain.sh` | wait for SWD, stage 3, wait for `03e2`, one updatershell session |
| `updatershell_session.py` | pexpect-driven session: `backup` (read-only pull) or `restore` (md5-guarded push) |
| `pmca_skip_dead.py` | PMCA with a device listing that skips non-answering (stale) USB devices |
| `fix_bk.sh` | remove broken files from the `/data/system` image in `bk?.bak`, e2fsck, reassemble |

`logs/a7ii/`: stage 3 run, one boot-loop klog cycle, the logcat crash, both updatershell sessions, e2fsck before/after, the first boot after the fix (serials removed). Dumps are not included.

## Credits
- **PrintStructor**: the α7R II/a5000 write-ups, the stage scripts, `alog_lesen.py`, and the idea to read `klog`/logcat over SWD. This recovery is their method with α7 II addresses.
- **nicolvus**: the A6000 SWD "force updater" approach.
- **ma1co**: Sony-PMCA-RE / OpenMemories.
- Raspberry Pi **debugprobe**, **OpenOCD**, **e2fsprogs**.

This entire document was written by an LLM
