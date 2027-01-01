# ReSukiSU-OnePlus-Legacy (OnePlus 9R · BakaSU CI + SUSFS v2.4.0)

基于 [daxiaamu/ReSukiSU-OnePlus-Legacy](https://github.com/daxiaamu/ReSukiSU-OnePlus-Legacy) 维护的 **一加 9R（LE2100）** 非 GKI 内核构建分支，跟踪最新 **[BakaSU CI](https://github.com/Baka-SU/BakaSU)**（原 ReSukiSU），集成 **SUSFS v2.4.0（NON-GKI）**，并**完整保留原厂内核版本名（`4.19.157-perf+`）**、**`Seccomp: 2`** 与原厂 41 个驱动模块强制签名校验。

> 最新真机验证成品下载：[Releases · oneplus-9r-bakasu-ci-fb554f32-susfs](https://github.com/pvxacct/ReSukiSU-OnePlus-Legacy/releases/tag/oneplus-9r-bakasu-ci-fb554f32-susfs)（纯净无 SUSFS 基线见 [`oneplus-9r`](../../tree/oneplus-9r) 分支）

---

## 核心改动与特性

相较于上游 `daxiaamu/ReSukiSU-OnePlus-Legacy`，本分支主要调整如下：

- **切换至最新 BakaSU CI**：`devices/oneplus-9r.json` 指向 `Baka-SU/BakaSU`，每次构建自动解析官方 `main` 分支最新 `HEAD` 提交（使用 Manual Hook）。
- **保留原厂内核名称**：将 `scripts/kernel_release.py` 的 `SUFFIX` 置空，编译产物 `uname -r` 严格保持原厂 **`4.19.157-perf+`**（不追加 `-daxiaamu` 或其他自定义后缀）。
- **保留 `Seccomp: 2`（零 ABI 影响）**：通过 `patches/compat-sm8250.patch` 在 `kernel/seccomp.c` 中定向放行 BakaSU `sys_reboot` supercall magic（仅限 root 或已授权 UID），配合 `patches/bakasu-seccomp.patch` 移除 `setuid_hook.c` 中的 `disable_seccomp()`，让 BakaSU 管理器与所有已授权 App 均保持原生 **`Seccomp: 2`**（不再降级为 `Seccomp: 0`）。
- **自动生成 AnyKernel3（AK3）机内刷机包**：内置 `anykernel/oneplus-9r/anykernel.sh`（使用 `split_boot` / `flash_boot`，仅替换内核 `Image`，不重压 ramdisk），每次 GitHub Actions 构建自动输出可直接通过 **BakaSU 管理器 / `ksud anykernel3` / TWRP** 刷入的 `AK3-*.zip`。
- **完整保留原厂驱动兼容性**：
  - 保留 `CONFIG_MODVERSIONS=y` 与 `CONFIG_MODULE_SIG_FORCE=y`，内嵌原厂模块签名信任证书，不关闭强制签名校验；
  - 封装前逐一核验原厂 41 个 vendor `.ko` 模块的 PKCS#7 签名与 976 项内核导出符号 CRC；
  - 保留 S3908 息屏单击手势修复及原厂 ramdisk / DTB / boot header 逐字节一致。
- **集成 SUSFS v2.4.0（NON-GKI）+ Inline Hook**：基于 `JackA1ltman/NonGKI_Kernel_Build_2nd` 的 4.19 补丁针对 `OnePlusOSS` 9R 源码手工消解全部冲突并固化为 `patches/susfs-op9r.patch`；由于 SUSFS v2.4.0 仅使用现有原始字段的高位标记，对公共结构体零改动，保留 `CONFIG_MODVERSIONS=y` 与 `CONFIG_MODULE_SIG_FORCE=y` 下全部 41 个原厂驱动（976 项符号导入）0 ABI 回归；完整开启全部 10 项 SUSFS 特性（含 `SUS_PATH` / `SUS_MOUNT` / `SUS_KSTAT` / `SUS_MAP` / `OPEN_REDIRECT` / `HIDE_KSU_SUSFS_SYMBOLS` / `PRIORITY_UID_FILTER`）。

---

## 已验证版本

| 项目 | 详情 |
| --- | --- |
| 机型 / 代号 | OnePlus 9R / `LE2100`（`lemonades`，SM8250） |
| 适配系统 | ColorOS **`LE2100_14.0.0.605(CN01)`**（**A-only** 分区布局） |
| 内核版本名 | `4.19.157-perf+`（Linux 4.19.157，原厂名称） |
| BakaSU CI 提交 | [`fb554f32`](https://github.com/Baka-SU/BakaSU/commit/fb554f32da6171611ef8f99350a593e752d17979)（驱动版本 `35366` / `v1.0.0-fb554f32-dirty` / UAPI v7） |
| SUSFS 版本 | **`v2.4.0`（NON-GKI）**，全部 10 项特性启用 |
| 配套管理器 | `BakaSU_v1.0.0_35366-arm64-v8a-release.apk`（包名 `com.resukisu.resukisu`） |
| 云端构建记录 | [Actions Run #53108652629](https://github.com/pvxacct/ReSukiSU-OnePlus-Legacy/actions/runs/53108652629) |
| AnyKernel3 刷机包 | `AK3-oneplus-9r-coloros-4.19.157-perf+-bakasu-fb554f32-susfs-20270101.zip` |
| AK3 ZIP SHA-256 | `c9a4cf27f5cbc8c6e6e43ccb9d723a9c4485750d49ae7cfa4b0e18a974cdf293` |
| 产物 `boot.img` SHA-256 | `61b0ddd10226fe318af2d6ca8c55f768f6ac00d45a1fa738bc19b0dd45afd8c6` |
| 原厂 `boot.img` SHA-256 | `727b44489610074bf427aed35a8641a3f05241f582da9f26559a14147e46c887` |
| 真机验证记录 | [`docs/device-validation/oneplus-9r-coloros-bakasu-ci-susfs.json`](docs/device-validation/oneplus-9r-coloros-bakasu-ci-susfs.json) |

真机实测覆盖：`fastboot boot` 临时引导与 `ksud anykernel3` 机内刷入（写入 `boot` 分区与本地 `magiskboot` 封装产物逐字节一致）、SUSFS v2.4.0 全部 10 项特性在线并与 `Zygisk Next` 正常联动、SELinux Enforcing、BakaSU 管理器与全机 88/88 个用户 App 均保持 **`Seccomp: 2`**（0 个 `Seccomp: 0`、0 `SIGSYS`）、34 个运行时原厂模块（Wi-Fi 6 / 音频 / 射频）无报错加载、BakaSU 驱动与 `ksud`（UAPI v7）Root 授权、SoundTrigger 与 AlwaysStrong / TEESimulator / LSPosed 等模块正常运行。

> **注意**：请严格匹配系统版本 `LE2100_14.0.0.605(CN01)`；9R ColorOS 为 **A-only**，OxygenOS（`LE2101_14.0.0.2401(EX01)`）为 **A/B**，两者 `boot.img` 与模块签名证书互不通用。

---

## 刷入与升级指南

### 方式一：AnyKernel3（AK3）机内更新（已 Root / 最便捷）

适用于已安装 BakaSU / KernelSU 管理器或第三方 Recovery 的设备（不会改动原厂 ramdisk 与 DTB）：
1. 下载对应版本的 `AK3-oneplus-9r-coloros-*.zip`；
2. 在 **BakaSU 管理器** 中选择刷入 AnyKernel3 刷机包（或通过命令行执行 `su -c "/data/adb/ksud anykernel3 /path/to/AK3-*.zip"`）；
3. 重启即可生效。

### 方式二：Fastboot 刷入完整 `boot.img`（首次刷入 / 救砖）

1. **备份原厂或当前 `boot` 镜像**（务必保留一份校验通过的原厂 `boot.img` 用于随时救砖回退）。
2. **推荐先临时启动测试**（不写入分区，重启即可恢复）：
   ```sh
   adb reboot bootloader
   fastboot boot boot.img
   ```
3. **升级管理器并更新 `ksud`**（从旧版 ReSukiSU UAPI v5 升级到 BakaSU UAPI v7 时尤为关键）：
   - 安装同版本配套的 `BakaSU_*_arm64-v8a-release.apk`；
   - 打开管理器一次，让其自动识别新内核并更新 `/data/adb/ksud` 至 UAPI v7。
4. **确认启动与基础功能正常后正式刷入**：
   ```sh
   adb reboot bootloader
   fastboot flash boot boot.img
   fastboot reboot
   ```
5. **回退方式**：若需恢复原厂内核，在 Fastboot 下刷回对应版本的原厂 `boot.img` 即可：
   ```sh
   fastboot flash boot stock_boot.img
   fastboot reboot
   ```

> 说明：因本内核保留原厂 `CONFIG_MODULE_SIG_FORCE=y`，未通过原厂证书签名的第三方 `.ko` 内核模块（LKM）不会被加载，属于正常安全行为。

---

## 自行跟踪最新 BakaSU CI 编译与封装

### 1. 云端编译最新内核（GitHub Actions）

在仓库页面进入 **Actions → Build latest ReSukiSU → Run workflow**：
- Branch 选择 **`oneplus-9r`**
- `os` 选择 **`coloros`**（或 `oxygenos`）

工作流会自动检出 `Baka-SU/BakaSU` 默认分支最新提交、应用 `Seccomp: 2` 补丁并编译输出 `Image`、`AK3-*.zip`、`SHA256SUMS.ak3`、`System.map`、`Module.symvers`、`kernel.config` 与 `build.json`（保留原厂内核名称 `4.19.157-perf+`）。同时可在 [Baka-SU/BakaSU Actions](https://github.com/Baka-SU/BakaSU/actions/workflows/build-manager.yml) 下载同提交对应的 `Manager-release` APK。

### 2. 本地 Linux / WSL 封装 `boot.img`

提取对应原厂 `boot.img` 与原厂 vendor/odm 模块清单后，运行封装与全量静态检查：

```sh
python3 scripts/extract_stock.py --device oneplus-9r --os coloros \
  --rom /path/to/official.zip

python3 scripts/repack.py --device oneplus-9r --os coloros --layout a-only \
  --firmware 'LE2100_14.0.0.605(CN01)' \
  --stock .work/stock/oneplus-9r/coloros/boot.img \
  --stock-sha256 727b44489610074bf427aed35a8641a3f05241f582da9f26559a14147e46c887
```

本地测试与静态检查：

```sh
python3 -m unittest discover -s tests -v
python3 scripts/audit.py --device oneplus-9r
```

更多技术文档（原厂模块签名机制、ABI 核验流程、S3908 触控手势排查及历史启动故障记录）见 [`docs/`](docs/) 目录。

---

## 来源与许可

- [daxiaamu/ReSukiSU-OnePlus-Legacy](https://github.com/daxiaamu/ReSukiSU-OnePlus-Legacy)（上游构建框架与一加旧机型适配补丁）
- [OnePlusOSS/android_kernel_oneplus_sm8250](https://github.com/OnePlusOSS/android_kernel_oneplus_sm8250) & [android_kernel_modules_and_devicetree_oneplus_sm8250](https://github.com/OnePlusOSS/android_kernel_modules_and_devicetree_oneplus_sm8250)
- [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU)（原 ReSukiSU）
- [Magisk / magiskboot](https://github.com/topjohnwu/Magisk)
- [erofs-utils](https://git.kernel.org/pub/scm/linux/kernel/git/xiang/erofs-utils.git/)

本项目脚本与内核补丁采用 **GPL-2.0-only** 许可；上游组件遵循各自开源协议。
