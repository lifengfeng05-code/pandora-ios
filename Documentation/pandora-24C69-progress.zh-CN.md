# Xiaomi 17 Pro (`pandora`) iOS 27.3 (`24C69`) 进度与经验总结

> 更新时间：2027-01-01  
> 设备：Xiaomi 17 Pro（`pandora` / `25098PN5AC` / SM8850 `qcom,canoe`）  
> 目标系统：iOS 27.3（`24C69`，`iPhone12,1` / `N104AP`）  
> 参考上游：`melvincarroz/ios-hyper`（本地镜像与源码树独立维护）

## 1. 安全边界（始终遵守）

- **严禁刷写** `slot_a`、`boot_b` 或修改 GPT 分区表。
- 始终采用 **RAM-only 临时启动**：`fastboot boot pandora-24C69-desktop-metal-usb-05.img` → `xnuloader` → `fastboot stage <payload>` → `fastboot oem run`。
- Android 侧 DSU 镜像始终保持 **`installed` + `disabled`**，`ro.gsid.image_running=0`；每次安装完立刻清理 `/data/local/tmp/ios-hyper-system.img`。
- 仓库不提交任何固件、身份文件、镜像或编译产物（`*.apfs`、`*.img`、`*.payload`、`*.bin`、`*.mbn`、`*.tlv`、`*.dylib` 等）。
- **关于“能否脱离电脑进 iOS”**：当前 RAM-only 模式下每次都需要电脑通过 `fastboot` 临时加载。建议等声音、蓝牙、通话、蜂窝设置全部稳定并完整备份原厂 `boot` 后，再在明确授权下评估备用槽位/双启动方案。

---

## 2. 当前功能状态总览

| 模块 | 当前状态 | 实机验证 / 备注 |
| --- | --- | --- |
| 启动与桌面 (`v9` 32 GB DSU) | ✅ 稳定 | `system_gsi.img.0000` 30 GB (`32,000,000,000` B) + `userdata_gsi` 1 GB；`disabled` |
| GPU / Metal (`metal2vulkan` + `Turnip`) | ✅ 稳定 | Adreno 840v2 `0x44050a31`；已评估 `UniXNU/NativeMetal`，不兼容，不能直接替换 |
| 触摸 / 按键 / 音量键 | ✅ 正常 | 电源键、音量上下键硬件上报正常，系统音量滑块已可正常调节 |
| Wi-Fi（含 5 GHz 与密码框） | ✅ 已修复 | 40.2s 密码框卡顿已彻底解决，Preferences 最大卡顿降至 180ms，实机确认 `wifi好了` |
| 外放音频（提醒音 / 系统音） | ✅ 真实发声 | `v9` 补回 `audiomxd` + 内核补发 `0x0800101b` TDM 配置，双 CS35L43 功放工作 |
| 铃声试听（设置 → 声音与触感） | ⚠️ 无声 | 系统音/提醒音正常，待排查静音开关（`com.apple.springboard.ringerstate`）或响铃路由 |
| 通话下行 / 麦克风 | ⚠️ 待复测 | 已修复 Pandora 语音 RX TDM sink ID `0x437f`（2 ch, `slot_mask=0x3`），待实机复测 |
| 蓝牙控制器与固件 | ✅ 硬件打通 | `gngbtfw20.tlv` (1320 段) 与 `gngbtnv20.p3e` (60 段) 下载成功，`patch 0x6d58 → 0x959e`，已移交 Darwin |
| 蓝牙开关 (`bluetoothd`) | ❌ 待修复 | `bluetoothd` 接入控制器后立即 `SIGSEGV`（`far=0x100000000`, `unslid pc=0x18c9ed8e4`），5 次失败后被熔断 |
| 蜂窝数据 / 5G | ⚠️ 部分正常 | 内核注册 `NR -82 dBm, 4 bars, "中国移动", SIM in`，有网且状态栏显示 5G；设置内会掉成“无 SIM 卡” |
| 定位 / GNSS | ℹ️ 硬件就绪 | `ENGINE LOCK set: DONE`，室内无星，室外或 `locsim LAT LON` 可测 |
| Safari 搜索框 | ❌ 待修复 | `UIKitCore + 9036160`（`NSPlaceholderArray` 插入 nil） |
| 主屏横向画面撕裂 | ⏸️ 暂缓 | `HAKIOS_HAS_DISPLAY_SCAN`、`fb_scan=1`、`dd_vsync=1` 已启用，待后续调优 |

---

## 3. 关键问题根因与修复记录

### 3.1 Wi-Fi 密码框 40.2s 卡顿
- `libhakios-wifid.dylib`：短路 `-[WAClient _establishDaemonConnection]`，消除 `com.apple.wifianalyticsd` 15s 超时。
- `PeachWmi.c` / `pk.c`：增加 `nw_pk_dwell`（默认 `120` ms，原写死 `220` ms），扫描从 5.8s 降至 0.92s。
- `libhakios-hangwatch.dylib`：160/160 采样定位 40,198 ms 卡顿堆栈：`WiFiSettingsKit` → `+[SFPasswordSharingService passwordSharingAvailability]` → `dispatch_semaphore_wait`（超时返回 `1`）。
- 新增 `libhakios-wifipw.dylib`：hook `+[SFPasswordSharingService passwordSharingAvailability]`（`I16@0:8`）直接返回 `1`。实机验证通过。

### 3.2 DSU 从 60 GB 精简至 32 GB
- 实际镜像仅约 5.45 GiB（`v9.apfs` = `5,850,157,056` B，71,177 文件，SHA-256 `c4a1785a10dc2d80fdeb86e340b7b671ed65866a5ac79dcc57ef6d8f044b0592`）。
- **关键坑**：`gsi_tool install --gsi-size 32000000000 --userdata-size 1073741824` 必须从 stdin 收到**完整 `32,000,000,000` 字节**，否则 EOF 后停在 `installation in progress` 且无法 disable：
  ```bash
  { cat "$TMP"; head -c $((32000000000 - ISZ)) /dev/zero; } | \
    gsi_tool install --gsi-size 32000000000 --userdata-size 1073741824
  ```
- 安装提交后 HyperOS 会自动重启一次，需等 `sys.boot_completed=1` 后立即执行 `gsi_tool disable`，确认输出 `installed` / `disabled` 且 `ro.gsid.image_running=0`。

### 3.3 外放音频两层根因与修复
1. **内核层（`sm8850_dsp.c`）**：
   - `acdbopen.py` 默认匹配 `TAG 0xc0000004` 的 3 声道行（popsicle），而 Pandora 的 `Mi_acdb_cal.acdb` 仅包含 `1`、`2` 声道行（`row 2: slot_mask=0x3, 0x200002`）。
   - 导致 `0x4023` 缺失 `PARAM_ID_HW_INTF_CFG_TDM`（`0x0800101b`），`graph: prepare` 成功但 `graph: start` 返回 `REFUSED (status 0x1)`。
   - 修复：在 `calibration and tags` 后补发 `0x4023` 的 `0x0800101b`（默认 `spk_slots=4`、`spk_mask=0x3`，与 CS35L43 6.144 MHz PLL 一致），随后 `graph: start DONE (status 0)`，双 CS35L43（`T 0x42` / `B 0x40`，revision `0xb1`）正常就绪。
   - 同时修复语音下行 graph：`sm8850_adsp_voice.h` 的 TDM sink 实例 ID 为 `0x437f`（2 声道、`slot_mask=0x3`），而非 popsicle 写死的 `0x4023`（3 声道、`slot_mask=7`）。
2. **用户态层（`v9` 系统镜像）**：
   - 对比原始 `rootfs` 与 `v8` 镜像，发现 `System/Library/LaunchDaemons/` 和 `System/Library/xpc/launchd.plist` 缺少了 `com.apple.audiomxd.plist`（59 个 MachServices，iOS 27 核心音频服务）及 `com.apple.audioanalyticsd.plist`、`com.apple.bluetoothaudiod.plist`、`com.apple.bluetoothuserd.plist`、`com.apple.bluetoothuiservice.plist`。
   - 补回上述 5 个 plist 到 `v9.apfs` 后，`audiomxd` 正常启动，提醒音与系统音真实外放发声，音量条恢复可调。

### 3.4 蓝牙分层排查与真实固件加载
1. **早期重启原因 1（`26a-bt`）**：未传 `adsp_phone=2`（默认 `1` redwood），`bt_uart.c` 的 `radio_rail()` 调用 `hakios_sm8850_aop_send()` 访问错误的 IPCC 门铃地址导致硬重启。
2. **二分断点验证（`bt=-1` 与 `bt_stop=1/4/7/3`）**：
   - `bt=-1`：SPMI 总线 1 (`ver=0x80000001, first=2048, ch=512`)、`BT_EN` PPID `0x98c` 通道 `2234`（subtype `0x12`）、8 路电源和 `rfclka1` 资源地址全部校验通过。
   - `bt_stop=1`：`GCC` 时钟、`GENI_FW_REVISION_RO 0x206`、`QUP HW version 0x40030000`、`UART 115200 8N1` 通过。
   - `bt_stop=4`：`loopback` 5/5 字节一致，8 路 RPMh 电源（`L2G_E0`~`L6K_E1`）开启通过。
   - `bt_stop=7`：`rfclka1`、`uart_pins`、`WLAN_EN (TLMM 16)` 拉高通过。
   - `bt_stop=3`：`BT_EN` 拉低 50 ms 再拉高后，**`sw-ctrl high`**，硬件完全上电唤醒。
   - `bt=1`：`HCI_Reset` 正常应答 `04 0e 04 01 03 0c 00`，`EDL_PATCH_GETVER` 返回 `product id 0x1e, patch version 0x6d58, ROM version 0x200, SoC id 0x40210200`。
   - `bt=2 bt_fw=0`：`board_bt_start()` 成功创建 `service "bluetooth"`、`/dev/btwake`、Skywalk pipe、`com.apple.uart.sk.bluetooth` 并移交 Darwin。
3. **早期重启原因 2（`28d-bt-nopdc`）**：
   - `hakios_image_file()`（`image.c`）**只检索 `md0`/`md1`（内存盘）**，不读 DSU 根文件系统 `/fw/`。
   - `ramdisk-20.apfs` 漏放了 `gng*` 蓝牙/PERI 固件，导致找不到固件后进入 `bt_cleanup()` + 重试循环崩溃。
4. **修复（`ramdisk-21.apfs` + `32a-bt-fw`）**：
   - 在 `tools/build_pandora_metal_ramdisk.py` 中加入 `BT_FIRMWARE`（`gngbtfw20.tlv`、`gngbtnv20.p3e`、`gngperifw20.tlv`、`gngperinv20.bin`、`gngbcscal20.bin`，共 ~365 KB，仍保持 4 MB 内存盘）。
   - 实机日志确认：
     - `gngbtfw20.tlv`（320,728 B，1320 段，download mode 3）下载完成。
     - `gngbtnv20.p3e`（14,388 B，60 段）下载完成。
     - 补丁版本从 `0x6d58` 升级至 **`0x959e`**，成功移交 Darwin。
5. **当前剩余蓝牙阻塞点**：
   - `bluetoothd[228]` 启动后立即崩溃：`signal 11 pc 0x1a8dd58e4 lr 0x1a59100c8 sp 0x16ee01950 far 0x100000000 esr 0x92000006 slide 0x1c3e8000`
   - 反偏移：`pc = 0x18c9ed8e4`、`lr = 0x1895280c8`、`x0 = x1 = x8 = 0x100000000`，崩溃指令 `[3dc00020]`（`ldr q0, [x1]`）。
   - 连续崩溃 5 次后 `libhakios-bt.dylib` 将服务置为失败等待 10 分钟，导致设置中蓝牙开关无法打开。
   - **另外注意**：`libhakios-bt.dylib` (`inject_bt.m`) 内硬编码的地址目前是 `24A437` 的，需要针对 `24C69` 适配并排查 `bluetoothd` 首崩堆栈（frame 0~7：`1a591246c 101d2d05c 101d2c638 19c84b580 19c89b618 19c89d1e8 19c871030 19c8740dc`）。

---

## 4. 常用构建与调试经验配方

### 4.1 编译与签名 `arm64e (PAC00)` 注入 dylib
```bash
# xnu-clang 会忽略 -fuse-ld=lld，theos-host/ld 找不到 -lobjc；统一用 llvm-20 clang
/usr/lib/llvm-20/bin/clang -target arm64-apple-ios16.0 -Xclang -target-feature -Xclang +pauth \
  -isysroot /opt/work/ios27_mi17/pandora-build/sdk-sparse/iPhoneOS16.5.sdk \
  -F /opt/work/ios27_mi17/pandora-build/sdk-sparse/iPhoneOS16.5.sdk/System/Library/Frameworks \
  -O1 -mios-version-min=16.0 -fuse-ld=lld -Wl,-fixup_chains -Wl,-adhoc_codesign \
  -Wno-deprecated-declarations -dynamiclib -install_name /hakios/lib/<name>.dylib -lobjc -o raw src.c
# 将 Mach-O header bytes [8:12] 改为 0x80000002 (ARM64E PAC00)，然后重算 CodeDirectory 哈希
/opt/work/ios27_mi17/hyper-90a5447/arch/arm64/tools/pacstrip macho raw out.dylib
```

### 4.2 增量编译 XNU 内核
```bash
B=/opt/work/ios27_mi17/pandora-build
WS="$B/pandora-desktop-kernel-01"
source "$B/env.sh"
MAKE=$(python3 -c 'import sys; sys.path.insert(0, "ports/pandora-ios27/tools"); import build_pandora_touch_kernel as k; print(k.MAKE)')
XNU_SRC="$WS/xnu" KCONFIG_FRAGMENTS="bringup $B/config/diagnostic.config $B/config/pandora-dsu.config $WS/pandora-desktop.config" \
  bash -c "$MAKE" _ "$WS/source" 8
```

### 4.3 `XNUP` payload 格式与打包
- 文件头：`<4sI`（`b"XNUP"`, `len(body)`）
- 每个条目：`<16sII`（名称 0 填充至 16B、数据长度、保留 0）+ 数据 + 补齐到 16B 边界的 `0`
- 结尾：24 字节全 `0` 终止符
- 顺序固定：`kernel` → `ramdisk` → `identity` → `cmdline`（以 `\0` 结尾）

### 4.4 `mkapfs.py` 与固件存放约定
- 系统镜像打包：`python3 -I mkapfs.py -o out.apfs -z --plain fw --plain private/preboot/voice "System=$IMG"`
- **坑**：内核 `hakios_image_file()` 只读取内存盘 `md0`/`md1` 中的 `/fw/`，需要被内核驱动直接读取的固件（GPU `gen80200_*`、BT/PERI `gng*`）必须打进 `ramdisk-*.apfs` 并加 `--plain fw`。

### 4.5 有效排查方法论
1. **硬件带电启动崩溃一律先做二分断点**（如 `bt=-1` → `bt_stop=1/4/7/3` → `bt=1` → `bt=2 bt_fw=0` → `bt=2`），比盲改参数快得多，且能保留完整日志。
2. **早期日志 `12 KB` 截断不要误判为崩溃点**：早启 USB 缓冲刷新有延迟，需用 `fastboot oem log` + `get_staged` 二次抓取确认是否存活。
3. **系统服务缺失先 diff 原厂 `rootfs`**：同时核对 `System/Library/LaunchDaemons/` 和缓存 `System/Library/xpc/launchd.plist`。
4. **UI 卡顿先上 `hangwatch` 采样**，再用 `dyld` 缓存符号快速锁定阻塞调用。

---

## 5. 下一步待办（按优先级）

1. **修复 `bluetoothd` 首崩**（`unslid pc=0x18c9ed8e4`, `far=0x100000000`）并适配 `inject_bt.m` 的 `24C69` 偏移，点亮设置中的蓝牙开关。
2. **排查铃声试听无声**：检查 `com.apple.springboard.ringerstate` 与 `audiomxd` 响铃路由。
3. **修复设置 → 蜂窝网络掉“无 SIM 卡”**：内核 5G 与数据已正常，重点查 `Preferences` 中 `libhakios-cellular.dylib` 的刷新回调（`cellular.m`）。
4. **实机复测通话音频与麦克风**：验证 `0x437f` 语音下行修复，并检查 `vcpmpack.py` 生成 `voice-cal.bin` 时的两处 `0xb00000b1` 零填充警告。
5. **修复 Safari 搜索框崩溃**（`UIKitCore + 9036160`）。
6. **横向画面撕裂调优**（当前 `dd_vsync=1` 已生效）。
7. 将内核补丁（`sm8850_dsp.c`、`bt_uart.c`、`board_table.h`、`kconfig.h`、`backlight.c`、`PeachWmi.c`、`pk.c`）与 `v9` LaunchDaemons 恢复逻辑固化进仓库构建脚本与测试。
