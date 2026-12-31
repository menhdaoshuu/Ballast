# Ballast (压舱石) Changelog

## Neon_r10 (versionCode 1086) — 根修「取消禁用不生效 / 重启就恢复」全链路缺陷（双向放行账本 + `DISABLE_PKGS` 原地同步 + `--user 0`/`default-state` 兜底 + LSPosed Bridge 失败自动 `su` 补救 · 基于 `pat1` 单轨 · 59 机型认证）
- **【P0 根治取消禁用后重启回弹为禁用】**：
  - `apk/src/com/ballast/lsp/{BallastHookEntry,SettingsBridgeServer,BridgeClient}.java` & `ksu/{common,service,customize,uninstall}.sh` & `ksu/webroot/app.js`：
    - 新增与 `user_disabled*` 对称互斥的放行账本 `/data/system/ballast/user_enabled`（LSPosed Bridge 同步写入）与 `/data/adb/ballast/user_enabled_pkgs`（Root/WebUI 写入）；禁用与取消禁用双向清理对方账本并原地保 inode 覆写 `/data/system/ballast/` 文件；
    - Root `su` 通道与 KSU WebUI 取消禁用成功后，同步原子剔除 `/data/adb/ballast/ksu_mem_opt.conf` 中 `DISABLE_PKGS` 的对应精确包名，并清理可能残留的 `ksu_mem_opt.rom_locked_pkgs` 与后台 AppOps 限制；
    - `ksu/service.sh` `disable_apps()` 开机同步双向修剪过期账本（严格门控在 `_BALLAST_DIS_CACHE_OK=1` 避免早启误判），对命中 `ballast_is_user_enabled()` 的包跳过重禁并原地移出 `DISABLE_PKGS`；同时对曾在 `ballast_disabled_by_me` 记录但已被用户在系统设置 / ADB / 第三方工具手动恢复启用的包（经 `pm list packages -e --user 0` 正向实证）自动尊重用户选择不再重禁；
    - `ksu/customize.sh` 覆盖升级与热同步统一过滤 `_USER_ENABLED_ALL`，确保升级永不复活用户已取消禁用的应用；`ksu/uninstall.sh` 同步清理新增账本。
- **【P0 修复多用户分身环境 `pm enable` 静默失效与假阳性】**：
  - `BridgeClient.java`、`ksu/webroot/app.js`、`ksu/common.sh`：取消禁用统一改用 `pm enable --user 0 "$p"`（失败回退 `pm enable`；若 User 0 仍禁用则自动补执行 `pm default-state --user 0` + 二次 `enable`），并以 `pm list packages -e --user 0` 正向校验（或退出码 0 的 `-d --user 0` 缺席校验），杜绝应用分身（User 999）/ 工作资料环境失败或 `pm` 报错时的假阳性“取消成功”；WebUI 禁用列表同步按 `--user 0` 拉取。
- **【P0 打通 LSPosed Bridge 失败项的 Root `su` 自动补救】**：
  - `SettingsBridgeServer.java`、`BallastPolicy.java`、`BridgeClient.java`：`SettingsBridgeServer` 取消禁用新增 `COMPONENT_ENABLED_STATE_DEFAULT` 二次兜底，并精确回传 `dis_failed_pkgs` / `en_failed_pkgs`；当 `failCnt > 0` 且允许 Root 兜底时，`BridgeClient` 不再吞掉错误，自动仅对失败子集走 `su` 补执行并合并计数（兼容未重启前旧版常驻 `system_server` Bridge）。
- **【全栈回归测试与在线更新】**：新增 `BallastPolicyTest` 失败子集重试断言、`tools/test_shell_offline.py` 双向账本与 `service.sh` 4 场景真机 BusyBox 模拟回归、`build_all_neon_r10.py` `customize.sh` `uen` 升级过滤 Case D 与 `--test-neon-r10` 校验；同步更新 `update.json` (`1086`) 与 `changelog.md`。

## Neon_r9_pat1 / Neon_r9_pat2 (versionCode 1085) — 回归高可用内存激进压榨双分支（AMS 10/14/18 + LSP 封顶 12/18/24 + `perf` 冻结加速 20/12/8s + 冷门均衡 `<50%` 显存释放；`pat2` 额外收紧辅助子进程 `adj >= 450` · 59 机型认证）
- **双版本定位说明（基于 `Neon_r8` 全部稳定性与 59 机型适配底盘，精准找回 `Beryllium_r11` 级高可用内存激进度）**：
  - **`Neon_r9_pat1`（推荐激进版 · 1+2 · `update.json` 默认在线更新版本）**：
    - **【P0 AMS 后台缓存进程收紧】**：`ksu/service.sh` `perf` 档收紧 `max_cached_processes` 至 **`10 / 14 / 18`**（`lowpower` 档保持 `12 / 18 / 24`）；`BallastPolicy.java` 同步将 `targetMaxCachedProcesses` 调整为 **`10 / 14 / 18`**、LSPosed 封顶区间收紧至 **`[10..12] / [14..18] / [18..24]`**（`RUNAWAY_MAX_CACHED_CEILING=24`，彻底消除 16G 原厂 36 进程空耗，立省 250–500 MB 不可换出显存/页表/Slab）；
    - **【P0 `perf` 档冻结提速 + 冷门应用均衡档显存释放】**：`compute_effective_freeze_delay()` 将 `perf` 档自适应冻结延迟由 `45s / 20s / 10s` 缩短为 **`20s / 12s / 8s`**（`lowpower` 仍保持 `60s / 30s`，且仍严格晚于 LSPosed 6s 冻结前 GPU Trim 零竞态）；`should_send_complete_trim_core()` 允许冷门应用（`USAGE_COLD`）在**均衡档（`avail < 50%`）**即于冻结前发送 `TRIM_MEMORY_COMPLETE` 释放 GPU/HWUI 上下文（宽松档仍豁免）。
  - **`Neon_r9_pat2`（极致压榨版 · 1+2+3）**：
    - 包含 `pat1` 全部优化，并将 `eval_subproc_trim_action()` 非小程序冗余辅助子进程（`:tools`/`:peak`/`:TMAssistantDownloadSDKService`/`:sandboxed_process`/`:messagesdk` 等）的清理门槛由 `adj >= 600` 进一步收紧至 **`adj >= 450`**（小程序 `:appbrand`/`:miniapp` 仍严格坚守 `>= 900`，临时 Root 仍严守纯无损 `MADV_PAGEOUT` 不杀进程）。
- **【全栈回归测试与在线更新】**：两版各自独立通过 6/6 跨端审计、Host C (`352/352`)、JVM `BallastPolicyTest`、Offline Shell (`204/204`) 与 Clang `-Werror` 零告警校验；`update.json` (`1085`) 默认指向 **`Neon_r9_pat1`**。

## Neon_r8 (versionCode 1084) — 一加 Ace 5 (`PKG110 / OP5D2BL1`) ColorOS 17 临时 Root 深度适配 + 120s 逐包换出防刷屏 + `com.heytap.health:once`(77M) 无损冷页压榨 + `zramtool`/`nep.timeline.cirno` 冲突识别（59 机型认证）
- **【P0 临时 Root 逐包换出 120s 防刷屏/防抖动闭环】**：
  - `src/ballast_core_logic.h` & `src/ballast_freeze.c`：实机日志捕获临时 Root 下 `com.oplus.aiunit` 每 `19–24s` 重复触发 `【临时Root无损换出】` 造成无效 `memory.reclaim` 抖动与日志刷屏（因临时 Root 不进 `frozen[]` 而底层 UID 冷却仅 10s）。新增 `is_temp_root_reclaim_cd_active_core()` 与 16 槽逐包 **`120s`** 冷却环覆盖临时 Root 自动换出与不可冻后台服务路径（手动 CLI 仍立即生效）。
- **【P0 `zramtool` & `nep.timeline.cirno` 冲突全链路识别 + `CPU-auto`/`coretune`/`touchlat` 共存】**：
  - `policy/packages.json`、`src/ballast_proc.c`、`ksu/{service.sh,customize.sh,start_temp_root.sh}`：`conflict_shield_regex` 扩展支持 `zramtool`（避免本机 ZRAM 被竞品锁在 `lz4k 2.38x / 502MB huge_pages` 无告警）；`is_conflict_tombstone_app_pkg()` 与 `service.sh`/`start_temp_root.sh` 同步补齐琪露诺墓碑官方包名 **`nep.timeline.cirno`** 及 `com.aistra.hail`（零 Binder 纯文件探测）；`coexist_perf_regex` 新增 `cpu[_-]?auto`、`coretune`、`touchlat` 共存识别。
- **【P0 `com.heytap.health:once` (`adj=935`, `77.3 MB RssAnon`) 无损冷页压榨】**：
  - `src/ballast_proc.c`：`is_cached_oem_ui_cold_target()` 新增 `com.heytap.health:once`，永久 Root 与临时 Root 均在 `adj >= 700` 深度缓存态直接无损 `MADV_PAGEOUT`（严禁触碰手表蓝牙守护 `:transport` / `:SportDaemonService`）。
- **【P1 临时 Root 提权工具 + 手表/穿戴生态护航 + `start_temp_root.sh` `extra_free_kbytes` 对齐】**：
  - `policy/packages.json` & `BallastPolicy.java`：新增 `com.tencent.timeroot`、`com.timer.cve98260` 临时 Root 工具及 `com.bandbbs.mobileapp`、`com.flyfishstudio.wearosbox`、`com.lab.healthtweak`、`com.oppohealth.tool` 手表穿戴工具免冻保护（SSOT `core_guard=472`, `default_wl=571`）；更新一加 Ace 5 (`PKG110 / OP5D2BL1`) 认证记录为永久/临时 Root 双验证；
  - `ksu/start_temp_root.sh`：同步对齐 `vm.extra_free_kbytes > 32768 KB` 原值备份与封顶（`stop` 时自动无痕还原）。
- **【全栈回归测试与在线更新】**：新增 `Neon_r8` 原生 C 自检（`--test-neon-r8`, `rc=1214`）、宿主 C 120s 冷却断言、JVM `BallastPolicyTest` 与离线 Shell 全链路校验；同步更新 `update.json` (`1084`) 与 `changelog.md`。

## Neon_r7 (versionCode 1083) — `smaps` 常规文件 `rw-p` 私有 COW 脏页压缩 + 熄屏低压缩比 5min 重压加速 + 深冻 32KB/巨型 384M + `kgsl >= 192M` 均衡档瘦身 + `extra_free_kbytes` 虚高封顶（59 机型认证）
- **【P0 `smaps` 常规文件 `rw-p` 私有 COW 脏页压榨】**：
  - `src/ballast_core_logic.h` & `src/ballast_reclaim.c`：新增 `is_smaps_file_cow_rw_path_core()` 严格白名单（仅放行 `.so`/`.art`/`.odex`/`.vdex`/`.oat`/`.apk`/`.jar` 的 `rw-p` 段，且严禁 `/dev/`、`/memfd:`、`ashmem`、`binder`、`kgsl`/`dmabuf` 及数据库/IPC 文件），在 `/proc/<pid>/smaps` 经 `Anonymous: >= min_vma_kb` 实证后，将巨型原生库（`libmonochrome.so`/`libflutter.so`）与 ART 重定位产生的私有写时复制（COW）匿名脏页压入 ZRAM，绝不误逐只读代码页。
- **【P0 熄屏低压缩比 5 分钟重压缩加速（零闪存损耗）】**：
  - `src/ballast_core_logic.h` & `src/ballast_sysfs.c`：新增 `compute_screenoff_recomp_wait_sec_core()`，当 ZRAM 已换出 `>= 256 MB` 且实时压缩比 `< 2.8x`（如 `lz4`/`lzo-rle` 主算法）时，熄屏二级重压缩等待窗口由 `15 min` 缩短至 **`5 min`**（闪存回写 `writeback` 仍严格坚守 `15 min` 与日配额），短熄屏放兜里即可把压缩池二次压实至 `3.0x+`。
- **【P1 深冻 32KB Scudo 小段扫除 + `>400MB` 巨型冻结进程 384MB 提速】**：
  - `src/ballast_reclaim.c`：长冻结（`rounds >= 2`）或熄屏深压轮次允许将 `min_vma_kb` 下探至 **`32 KB`**（常规/亮屏路径保持 `64 KB`），并使 `>= 400 MB` 巨型冻结进程从第 1 轮起单轮上限即达 **`384 MB`**，保持 `16 MB` 暖底线不伤切回手感。
- **【P1 高通重度显存大户双档门控 + `extra_free_kbytes` 虚高封顶 + 孤儿僵尸子进程扩充】**：
  - `src/ballast_core_logic.h` & `src/ballast_freeze.c`：高通零开销 2-read `kgsl` 冻结前 `TRIM_MEMORY_COMPLETE` 扩展为双档（紧绷 `< 25%` 命中 `>= 128 MB`；均衡 `< 40%` 命中 **`>= 192 MB`** 超肥非热/非游戏/非 IM 显存大户，保持 30 分钟长冷却）；
  - `ksu/service.sh` & `src/ballast_sysfs.c`：仅当 OEM 虚高拉升 `vm.extra_free_kbytes > 32768 KB`（如 MIUI 14 `diting` 256MB / ColorOS 15 `peridot` 80MB）时备份原值并封顶至 `32768 KB`，1:1 归还物理 `MemAvailable`（卸载 100% 可逆）；
  - `src/ballast_antibloat.c`：`is_reapable_zombie_subproc()`（严格 `adj >= 900` / `>= 2h` 熄屏 / 非浏览器非保护）补齐 `:gpu_process`、`:web`/`:web0..9`、`:downloader`（精确排除 `:webcam` 等误匹配）。
- **【全栈回归测试与在线更新】**：新增 `Neon_r7` 原生 C 自检（`--test-neon-r7`, `rc=1213`）、宿主 C 单元测试（`351/351`）与离线 Shell 校验；同步更新 `update.json` (`1083`) 与 `changelog.md`。

## Neon_r6 (versionCode 1082) — `advise_pid_anon_vmas_ex()` 全覆盖扫描（解除 65,536 行 & 512 VMA 硬截断）+ `process_madvise` 部分失败续传根修 + LSPosed 冻结前 6s GPU 显存 Trim 时序修复（59 机型认证）
- **【P0 `advise_pid_anon_vmas_ex()` 三处覆盖率与部分失败 Bug 根修】**：
  - `src/ballast_core_logic.h` & `src/ballast_reclaim.c`：
    - **解除 65,536 行硬截断**：Android `/proc/<pid>/smaps` 单 VMA 约 24–26 行，旧上限仅扫 ~2,600 个 VMA，导致微信/QQ/SystemUI/浏览器（4,000–12,000 VMA）高地址端的 Scudo/ART/V8 大堆被截断漏扫。现提升至 `524,288` 行（覆盖 ~20,000 VMA）；
    - **解除 512 VMA 批次截断**：旧 `batches < 16`（512 段）在 Scudo 小块匿名段场景经常仅压出 ~64MB 即提前停摆。现放宽至 `batches < 256`（8,192 段）并按**真实成功字节数**严格扣减 `max_bytes` 预算；
    - **根修 `process_madvise` 部分失败丢弃整批剩余段**：新增 `madvise_advance_iov_after_partial_core()` 与 `flush_madvise_batch()`，遇到单条锁定/并发 `munmap` 拒绝的 VMA 时仅跳过该条并续传剩余 `iovs`，且对 `ESRCH/EBADF/ENOSYS/EPERM` 立即中止零空转。
- **【P0 LSPosed 冻后 45s 空发 `TRIM_MEMORY_BACKGROUND` 时序错配根修】**：
  - `apk/src/com/ballast/lsp/BallastPolicy.java` & `SettingsBridgeServer.java` & `BallastHookEntry.java`：旧 `AUTO_TRIM_DELAY_MS = 45s` 晚于 C 守护 `FREEZE_DELAY`（10–20s），导致 `TRIM_MEMORY_BACKGROUND (40)` 长期在应用冻结后才发出无法释放 GPU 显存。现前移至 **`6s`**（`AUTO_TRIM_PRE_FREEZE_DELAY_MS`），抢在冻结前由 AOSP HWUI `CacheManager::trimMemory(40)` 真实释放图形纹理缓存；同时新增热度与游戏门控（跳过 `HOT >= 3.0` 热应用、游戏/相机及保护/白名单应用），兼顾显存释放与高频切换零掉帧。
- **【全栈回归测试与在线更新】**：新增 `Neon_r6` 原生 C 自检（`--test-neon-r6`, `rc=1212`）、宿主 C `madvise_advance_iov_after_partial_core` 6 项断言与 `BallastPolicyTest` 6s 冻结前 Trim 热度/游戏门控测试；同步更新 `update.json` (`1082`) 与 `changelog.md`。

## Neon_r5 (versionCode 1081) — `realme GT7 Pro (RMX5010 / RE6018L1)` ColorOS 17.0.2 SM8750 16G 深度适配 + `page-cluster`/`compact_unevictable_allowed` 漂移自愈 + `externalstorage`(171M)/`documentsui`(93M) 无损压榨 + 小鹏蓝牙车钥匙/Panes/天气插件零冻醒护航（59 机型认证）
- **【P0 `page-cluster` & `compact_unevictable_allowed` 运行态漂移自愈闭环】**（`realme GT7 Pro RMX5010` 实机 `check.sh` 捕获被竞品调优模块改飘为 `1`）：
  - `src/ballast_sysfs.c`：`guard_vm_drift()` 补齐 `/proc/sys/vm/page-cluster`（`1 -> 0`，彻底消除 ZRAM 随机换入 2x 无效预读）与 `/proc/sys/vm/compact_unevictable_allowed`（`1 -> 0`）运行态只读锁自愈（严格遵循原值已备份才写，100% 卸载可逆）。
- **【P0 小鹏蓝牙车钥匙防误冻 + Panes 悬浮窗 / ColorOS 天气插件零同步 Binder 风暴】**：
  - `policy/packages.json`（SSOT）：将小鹏汽车 `com.xiaopeng.mycarinfo`（含 `:BLE` 蓝牙无感车钥匙守护 185.2M，曾被旧版直接冻结）与 `io.github.yishisanren.panes`（60s 内触发 6 次同步 Binder 延迟与唤醒解冻循环）纳入 `default_whitelist`、`core_guard`、`coloros.protected` 及 `lsp.core_protected`；同时将 `com.coloros.weather2`（桌面天气小组件 60s 内 6 次同步 Binder 延迟）纳入 `default_whitelist` & `lsp.core_protected` 免冻，保留 `RESTRICT_PKGS` 与深度缓存无损冷页换出。
- **【P0 深度缓存文件存储 & 车联主进程无损冷页压榨 + 游戏/共存生态护航】**：
  - `src/ballast_proc.c`：`is_cached_oem_ui_cold_target()` 新增 `com.android.externalstorage`（实机 `adj=905` 空缓存占 `171.6M Anon / 14.1M Swap`）、`com.android.documentsui`（`adj=700`, `92.9M Anon / 72.1M Swap`）及 `com.xiaopeng.mycarinfo` 主 UI 进程（严禁触碰 `:BLE` 蓝牙车钥匙子进程），深度缓存态无损 `MADV_PAGEOUT` 释放 150~200MB 物理内存；
  - `src/ballast_main.c` & `BallastPolicy.java`：游戏前台零抖护航新增 `com.soulgamechst.majsoul`（雀魂）、`com.actgames.bbee`、`com.epicgames.portal`；
  - `policy/packages.json` + `ksu/{service,customize,start_temp_root}.sh`：`coexist_perf_regex` 新增识别 `elite_freq_cap`、`VulkanRenderBoost`、`WorkSettingPro`、`rekernel_x` 模块透明共存；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **59 款机型 `realme GT7 Pro (RMX5010 / RE6018L1，骁龙 8 至尊版 16G · ColorOS 17.0.2 · Linux 6.6)`**。
- **【全栈回归测试与在线更新】**：新增 `Neon_r5` 原生 C 自检（`--test-neon-r5`, `rc=1211`）、`BallastPolicyTest` 59 机型断言与离线 Shell 校验；同步更新 `update.json` (`1081`) 与 `changelog.md`。

## Neon_r4 (versionCode 1080) — ZRAM 二级重压缩静默失效根修（91.7% 新内核真正激活 `zstd` 副槽）+ `type=huge_idle` 增量防空转闭环 + 高通零开销 `kgsl >= 128MB` 高压冻结前定向瘦身（58 机型认证）
- **【P0 ZRAM 二级重压缩静默失效根修（覆盖 33/36 台新内核实机）】**：
  - `ksu/service.sh` & `ksu/switch_zram_alg.sh`：Linux 6.1/6.6/6.12 `recomp_algorithm_show()` 在 `reset=1` 后、副槽注册前恒返回空串；旧逻辑读取空 `recomp_algorithm` 传给 `select_best_recomp_alg()` 导致 91.7% 支持 `CONFIG_ZRAM_MULTI_COMP` 的 ColorOS/OriginOS/HyperOS 新机从未真正注册 `algo=zstd priority=1`。现改为在 `recomp_algorithm` 为空时回落读取 `comp_algorithm` 可用算法列表，为 `lz4`/`lz4k`/`lzo-rle` 主算法设备真正激活 `zstd`/`zstdn`/`lz4m` 副槽（主算法已是 `zstd*` 时保持零冗余注册）；
  - `src/ballast_core_logic.h` & `src/ballast_sysfs.c`：新增 `parse_zram_recomp_alg_core()`，同时兼容 Linux 6.1/6.6 括号格式（`#1: lzo lzo-rle lz4 zstd [lz4m]`）与 Linux 6.12+ 无括号格式（`#1: zstd`）。
- **【P0 ZRAM `type=huge_idle` 增量防空转重压缩闭环】**：
  - `src/ballast_core_logic.h` & `src/ballast_sysfs.c` & `src/ballast_zram.c` & `ksu/ram_compact.sh`：新增 `parse_zram_mm_stat_huge_pages_core()`（含 uint64 下溢保护）与 `should_trigger_zram_huge_recomp_core()` 增量防空转门控（仅在 `huge_pages >= 16MB` 且相对上次基线新增 `>= +16MB` 时触发，随内存回落自动下调基线），在熄屏 15min+ 与亮屏 Perf 定时重压缩链路中优先执行 `type=huge_idle`（回退 `type=huge` / `priority=1`）后再执行 `type=idle`，将主算法压不动的整页 4KB 大页交由 `zstd` 二次压实且杜绝反复空扫加密/图片不可压缩废页。
- **【P1 克制版高通零开销 `kgsl >= 128MB` 高压冻结前定向瘦身闭环】**：
  - `src/ballast_proc.c` & `src/ballast_core_logic.h` & `src/ballast_freeze.c`：导出并缓存探针 `read_kgsl_pid_bytes()`（高通仅 2 次 sysfs 读 `<50µs`，MTK/Exynos 首次检测后 0 syscall，严禁在热路径扫 `fdinfo`）；新增 `is_likely_native_game_pkg_core()` 与 `should_send_gpu_pressure_complete_trim_core()`，仅在**真实内存高压（`PRESSURE_TIGHT` 且 `MemAvailable < 25%`）**下，对非核心、非白名单、非 IM/支付、非原生游戏、非 `HOT`、非 `SWB_HIGH` 且后台独占高通 `kgsl >= 128MB` 的 `WARM/UNKNOWN` 显存大户（如重图文/短视频/浏览器/电商应用），冻结前发一次 `TRIM_MEMORY_COMPLETE` 拆掉闲置 HWUI 图形上下文并延迟 15s 冻结（独立 30 分钟长冷却，内存宽裕时零触碰、不损伤切回体感）。
- **【全栈回归测试与在线更新】**：新增 `Neon_r4` 原生 C 自检（`--test-neon-r4`, `rc=1210`）、宿主 C 单元测试（+9 组 `recomp`/`huge_pages`/`kgsl` 断言）与离线 BusyBox Shell `recomp_algorithm` 回落验证；同步更新 `update.json` (`1080`) 与 `changelog.md`。

## Neon_r3 (versionCode 1079) — `Redmi K60 至尊版 (23078RKD5C / corot)` MT6985 HyperOS 4.0 深度适配 + 蜂窝广播零冻醒风暴 + `misound`/`voicecommand`/`cloudservice`/`passwords` 无损压榨 + Hail 冲突识别（58 机型认证）
- **【P0 蜂窝广播零冻醒风暴根修】**（`Redmi K60 至尊版 corot` 第 9.1 节实机日志捕获）：
  - `policy/packages.json`（SSOT）：将 `com.android.cellbroadcastreceiver` 与 `com.android.cellbroadcastreceiver.module` 纳入 `default_whitelist` 与 `lsp.core_protected`，彻底消除每 20–30 秒反复冻结与 RIL 唤醒引发的无效冻醒风暴。
- **【P0 天玑 9200+ (MT6985) & HyperOS 4.0 冷页无损压榨 + 生态护航 + Hail 冲突识别】**：
  - `src/ballast_proc.c` & `policy/packages.json`：`is_safe_oem_cold_target()` 新增 `com.miui.misound`（`adj=200`, `71.1M Anon / 5M Swap`）与 `com.mediatek.voicecommand`（同步纳入 `cages.uid1000_oem_64`，`uid1000` 合计 `55`，`52.9M Anon / 7.7M Swap`）；`is_cached_oem_ui_cold_target()` 新增 `com.miui.cloudservice`（`51.1M Anon`）与 `com.miui.passwords`（`49.8M Anon`）；
  - `policy/packages.json`：新增保护 `com.mediatek.mt6985.gamedriver`（天玑 9200+ 游戏驱动）与 `com.hyperos.gamerush`（HyperOS 游戏加速）；
  - `src/ballast_proc.c`：`is_conflict_tombstone_app_pkg()` 新增识别 `com.aistra.hail`（雹）运行态墓碑/冻结冲突告警；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **58 款机型 `Redmi K60 至尊版 (23078RKD5C / corot，天玑 9200+ 12G · HyperOS 4.0 · Linux 5.15 · v1/v2)`**。
- **【全栈回归测试与在线更新】**：新增 `Neon_r3` 原生 C 自检（`--test-neon-r3`, `rc=1209`）、`BallastPolicyTest` 58 机型断言与离线 Shell 校验；同步更新 `update.json` (`1079`) 与 `changelog.md`。

## Neon_r2 (versionCode 1078) — 「应用禁用名单」重启/升级零恢复全路径彻底封口（流体云三件套 / 7 个 APEX·QCC / 462 保护包外部禁用全尊重 + App 同步原子落盘防秒重启丢账本）
- **【P0 统一自愈守卫 `ballast_should_heal_disabled_pkg()`（不再误还原外部工具或旧版禁用）】**：
  - `ksu/common.sh`：新增 `ballast_should_heal_disabled_pkg()` 三层判定：真·防变砖红线（SystemUI/桌面/电话/设置/输入法等）始终自愈；用户禁用账本（`user_disabled` / `user_disabled_pkgs`）永不还原；其余非防变砖包**仅在曾被旧版 Ballast 自身禁用（存在 `ballast_disabled_by_me` 记录）时才自愈**，彻底不再干预用户通过旧版、系统设置、ADB、冰箱、雹、Scene 禁用的任何应用。
- **【P0 全面封堵 ColorOS 流体云三件套、7 个 APEX/QCC 与 `BALLAST_CORE_GUARD` 重启强启】**：
  - `ksu/service.sh` & `ksu/customize.sh`：全部 4 组开机与升级自愈循环（`BALLAST_CORE_GUARD`、负一屏/桌面小组件、7 个 APEX/QCC 服务、ColorOS `com.oplus.pantanal.ums` / `com.oplus.metis` / `com.oplus.deepthinker`）统一接入 `ballast_should_heal_disabled_pkg()`，并在自愈后同步清理 `ballast_disabled_by_me` 旧条目。
- **【P0 App 端禁用账本同步原子落盘】**：
  - `apk/src/com/ballast/lsp/SettingsBridgeServer.java`：`ACT_SET_APP_DISABLED` 在锁内同步原子写入 `/data/system/ballast/user_disabled`（`< 1ms`）后再返回成功，彻底消除「禁完立刻重启」或并发切换导致的异步落盘竞态。
- **【全栈回归测试与在线更新】**：`tools/test_shell_offline.py` 新增 7 场景 `ballast_should_heal_disabled_pkg` 真机 BusyBox 矩阵回归；同步更新 `update.json` (`1078`) 与 `changelog.md`。

## Neon_r1 (versionCode 1077) — 第十代大版本首发：全栈深度自检 6 项硬化修复 + 跨端禁用账本零复活 + `vivo.accessibilityenhance` `uid1000` `adj=100` 精准压榨 + ARM64 ELF 极简瘦身 (~19 KB)（57 机型认证）
- **【P0 运行态 `module.prop` 与 WebUI 页脚同步 + 构建防回退】**：
  - `ksu/service.sh` & `ksu/webroot/index.html`：根修永久 Root 开机自检后将 `module.prop` 的 `description=` 覆写为旧版 `Fluorine_r12 (47机型认证)` 以及 WebUI 底部页脚残留旧版本号的问题；
  - `tools/build_all_neon_r1.py` & `tools/test_shell_offline.py`：Step 6 新增自动化版本同步断言，杜绝后续迭代再次漂移。
- **【P1 `iQOO Z11` `com.vivo.accessibilityenhance` 升格 `uid1000_oem_64` 补齐 `adj=100` 回收路径】**：
  - `policy/packages.json`（SSOT）：将 `com.vivo.accessibilityenhance` 加入 `cages.uid1000_oem_64`（`uid1000_oem_64: 37 -> 38`，`uid1000` 总计 `54`），依然严格受 `!is_dyn_a11y` 动态无障碍门控保护，使 `v1/memcg-soft` 内核在实机 `adj=100` 态即可无损压出 `55.6M Anon` 冷页。
- **【P1 App ↔ WebUI 跨端「应用禁用名单」账本零复活与过期自洁】**：
  - `apk/src/com/ballast/lsp/SettingsBridgeServer.java`：每次写入前从磁盘实时重读 `/data/system/ballast/user_disabled` 再合并 `disSucceeded`/`enSucceeded`，根治 `system_server` 内存缓存把 WebUI 已取消禁用的包重新写回复活的问题；
  - `ksu/service.sh`：`disable_apps()` 开机自动清理 `/data/adb/ballast/user_disabled_pkgs` 中已被用户重新启用的过期条目（仅在 `pm` 缓存就绪后原子执行）。
- **【P1 `check.sh` 同步读取 `recents_mem_pref` + 纯 C11 ELF 剥离无用 `.eh_frame` 瘦身】**：
  - `ksu/check.sh`：与 `service.sh` 保持完全一致，同步读取 `/data/system/ballast/recents_mem_pref`，彻底消除 App 单端关闭最近任务内存显示时的假 `[FAIL]`；
  - `tools/build_all_neon_r1.py`：纯 C11 编译新增 `-fno-unwind-tables -fno-asynchronous-unwind-tables`，剥离 ~19 KB 无用 C++ 异常展开表，ARM64 16KB 对齐 ELF 回落至 ~379 KB，重获 >20 KB 安全余量。
- **【全栈回归测试与在线更新】**：新增 `Neon_r1` 原生 C 自检（`--test-neon-r1`, `rc=1208`）、`BallastPolicyTest` `Fluorine_r18 -> Neon_r1` 大版本 OOBE 升级触发测试与离线 Shell 回归；同步更新 `update.json` (`1077`) 与 `changelog.md`。

## Fluorine_r18 (versionCode 1076) — `iQOO Z11 (V2551A / PD2551)` OriginOS 6 + `realme GT8 Pro (RMX5200 / RE6030L1)` 12G 双机深配 + 抖音 `:minigame0` (268M) 僵尸回收 + `check.sh` 最近任务关闭防误报（57 机型认证）
- **【P0 `iQOO Z11 (V2551A / PD2551)` 天玑 8500 (MT6899) · 8G · OriginOS 6 深度适配】**：
  - `src/ballast_proc.c`：`is_safe_oem_cold_target()` 新增收编 `com.vivo.accessibilityenhance`（`uid=1000`, `adj=100`, `55.6M Anon / 6.3M Swap`，严格受 `!is_dyn_a11y` 门控零干扰）；`is_cached_oem_ui_cold_target()` 新增收编 `com.vivo.launchercopilot`（`121M`）与 `com.vivo.xspace`（`116M`），在 `adj>=700` 深度缓存期抢先无损压出冷页，减少 OriginOS 原生低内存查杀压力；
  - `policy/packages.json`（SSOT）：新增保护 `com.mediatek.mt6899.gamedriver`（天玑 8500 游戏驱动）、`com.joelau.notifyisland`（灵动岛通知插件）与 `com.moyu.stackedsignal`（状态栏信号模块，避免被 `ezm_memcg` 频繁挤压）；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **57 款机型 `iQOO Z11 (V2551A / PD2551，天玑 8500 8G · OriginOS 6 · Linux 6.6 · v1 ezm_memcg + v2 freeze)`**。
- **【P0 `realme GT8 Pro (RMX5200 / RE6030L1)` 12G 二次深配 + `check.sh` 最近任务误报根修】**：
  - `src/ballast_antibloat.c`：`is_reapable_zombie_subproc()` 新增收编 `:minigame*` 子进程，精准回收实测占 `268M PSS` 的闲置 2h+ `com.ss.android.ugc.aweme:minigame0` 僵尸小游戏进程（前台/活跃期零干扰）；
  - `src/ballast_proc.c` + `policy/packages.json`：`is_safe_oem_cold_target()` 新增 `com.oplus.aiplaymate`（`uid=1000`, `adj=915`, `144M`）；SSOT 新增保护 `com.movtery.zalithlauncher.v2`（Zalith Launcher v2）；
  - `ksu/check.sh`：同步解析 `/data/system/ballast/lsp.conf` 的 `ENABLE_RECENTS_MEM`，当用户在 LSPosed App 主动关闭最近任务内存显示（`ENABLE_RECENTS_MEM=0`）时正确输出 `[SKIP]`，根修 ColorOS / HyperOS 自检假 `[FAIL]`。
- **【全栈回归测试与在线更新】**：新增 `Fluorine_r18` 原生 C 自检（`--test-fluorine-r18`, `rc=1207`）、`BallastPolicyTest` 57 机型断言与离线 Shell 校验；同步更新 `update.json` (`1076`) 与 `changelog.md`。

## Fluorine_r17 (versionCode 1075) — `一加 Ace 5 (PKG110)` + `OPPO Find X8 Ultra (PKJ110)` + `一加 Ace 3 (PJE110)` 三机 ColorOS 17 深度适配 + WebView/日历 Provider 零冻醒风暴根修 + `packageinstaller`/`permissioncontroller`/`lockassistant` 深度缓存无损压榨（56 机型认证）
- **【P0 跨机型共享 WebView & 日历 Provider 零冻醒风暴根修（消除 `252–298 ms` 解冻与同步 Binder 阻塞）】**（`一加 Ace 5 PKG110` & `OPPO Find X8 Ultra PKJ110` 第 9.1 节实机日志联合捕获）：
  - `policy/packages.json`（SSOT）：将系统共享 WebView 提供方 `com.google.android.webview` / `com.android.webview` 与日历内容提供方 `com.android.providers.calendar` 纳入 `default_whitelist` 与 `lsp.core_protected`，彻底根除多应用共享 WebView 反复冻醒（峰值 `298 ms`）以及 `com.android.providers.calendar` 冻后导致 `com.coloros.calendar` 连续 6 次同步 Binder 延迟与 `292 ms` 解冻尖峰；同时保持日历 Provider `64MB` 软笼与 `trim_idle_isolated_webview_subprocs()` 对 `uid 90000..99999` 闲置隔离渲染沙箱（`sandboxed_process*`）的按需无损清理不受影响。
- **【P0 深度缓存零换出大户无损压榨 + 三机生态组件全护航】**（`一加 Ace 3 PJE110` + `一加 Ace 5` + `Find X8 Ultra`）：
  - `src/ballast_proc.c`：`is_cached_oem_ui_cold_target()` 新增收编 `com.android.packageinstaller`（`一加 Ace 3` `adj=905` 实测 `130.5M Anon / 0M Swap`）、`com.coloros.lockassistant`（ColorOS 17 强保护不可禁用进程 `118M RES`）、`com.android.permissioncontroller` / `com.google.android.permissioncontroller`（`adj=945`, `36M+` Anon）及 `com.android.providers.calendar`（严格仅在 `adj>=700` 深度缓存期执行无损 `MADV_PAGEOUT`，零冻结零杀）；
  - `policy/packages.json`：新增保护 `com.littlecodesauce.oplusroot`（Oplus-Multi-Root）、`io.github.chimio.inxlocker`（InxLocker）、`com.ksu.betawatch`、`com.rosan.installer.x.revived`（InstallerX Revived）、`nodomain.freeyourgadget.gadgetbridge`（Gadgetbridge 开源穿戴伴侣）、`com.reqable.android`（Reqable 抓包代理）与 `cn.astriafr.acobattery`（AcoBattery 电池监控，避免被 `o-kill` 误杀）；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **55 款 `一加 Ace 5 (PKG110 / OP5D2BL1，骁龙 8 Gen 3 12G · ColorOS 17 · Linux 6.1)`** 与第 **56 款 `OPPO Find X8 Ultra (PKJ110 / OP5DD3L1，骁龙 8 至尊版 16G · ColorOS 17 · Linux 6.6)`**，并更新 `一加 Ace 3 (PJE110 / OP5CF9L1)` 二次深配记录。
- **【全栈回归测试与在线更新】**：新增 `Fluorine_r17` 原生 C 自检（`--test-fluorine-r17`, `rc=1206`）、`BallastPolicyTest` 56 机型断言与离线 Shell 校验；同步更新 `update.json` (`1075`) 与 `changelog.md`。

## Fluorine_r16 (versionCode 1074) — 更新升级黑白名单零重置全链路根修（双轨 SharedPreferences 镜像 + `system_server` 零 Root 回填 + 用户禁用名单与自定义黑名单全路径防覆写）
- **【P0 白名单与 App 设置更新重置根修】**：
  - `BridgeClient.java`：新增 `ballast_prefs_local`（`MODE_PRIVATE`）时间戳双轨镜像存储与自动恢复逻辑——彻底解决 LSPosed `MODE_WORLD_READABLE` 重定向路径（`/data/misc/<uuid>/prefs/`）与 APK 覆写升级后未重启/未勾选自钩时回退 `MODE_PRIVATE`（`/data/user/0/.../shared_prefs/`）双轨分裂导致的白名单清零与开关复位问题；
  - `SettingsBridgeServer.java` + `MainActivity.java` + `MainDialogsController.java`：新增零 Root `ACT_GET_CONF` 配置回填通道，App 启动或打开白名单弹窗时自动从 `system_server` / 磁盘 `/data/system/ballast/lsp.conf` 同步实时配置，杜绝空 prefs 反向清空磁盘白名单；
  - `BallastPolicy.java` + `BallastHookEntry.java` + `BridgeClient.java`：引入 `whitelistModified` 显式修改标记，未在 App 主动编辑白名单时，`mergeBootLspConf()`、开机桥接同步与 `su` 兜底写入均完整保留磁盘/WebUI 已有 `USER_WHITELIST` 与 `ENABLE_RECENTS_MEM`（用户主动清空仍正常生效）；
  - `ksu/webroot/app.js`：WebUI 读取 `USER_WHITELIST` 改为对 `ksu_mem_opt.conf` 与 `lsp.conf` 取并集去重（与纯 C 引擎 `merge_pkg_list()` 口径一致），彻底消除 `lsp.conf` 空行遮盖 `ksu_mem_opt.conf` 白名单的问题。
- **【P0 黑名单（应用禁用名单 + 自定义 `BG_DENY_PKGS` / `DISABLE_PKGS` / `RESTRICT_PKGS`）更新重置根修】**：
  - `ksu/common.sh` + `ksu/customize.sh` + `ksu/service.sh`：新增 `ballast_is_user_disabled()` 与 `ballast_collect_user_disabled_list()` 统一校验 `/data/system/ballast/user_disabled` 与 `/data/adb/ballast/user_disabled_pkgs`（内置与 Java/WebUI 一致的防变砖红线），升级与开机保护包自愈循环不再将用户在「应用禁用名单」中主动禁用的非核心应用（如小布助手/钱包/侧边栏/负一屏等）强行 `pm enable` 还原；
  - `ksu/customize.sh`：即使升级时按 `[音量-]` 选择「重新逐项配置」，也自动保留用户在 `BG_DENY_PKGS` / `DISABLE_PKGS` / `RESTRICT_PKGS` 中手动添加的第三方自定义包名（同步修复升级完成日志版本号文案）；
  - `BridgeClient.java` + `ksu/webroot/app.js` + `ksu/uninstall.sh`：WebUI 与 Root 兜底禁用/恢复同步维护 `/data/adb/ballast/user_disabled_pkgs`，卸载时自动合并恢复保持 100% 可逆还原。
- **【全栈回归测试与在线更新】**：新增 `Fluorine_r16` 原生 C 自检（`--test-fluorine-r16`, `rc=1205`）、`BallastPolicyTest` 4 项 `mergeBootLspConf`/`mergePkgSpaceLists`/`extractLspConfValue` 断言与离线 BusyBox 实测用例；同步更新 `update.json` (`1074`) 与 `changelog.md`。

## Fluorine_r15 (versionCode 1073) — `一加 13T (PKX110 / OP60F5L1)` ColorOS 17.0.2 深度适配 + `securitypermission` 122M / `weather2` 108M / `contacts` 98M 深度缓存压榨 + `ziyu` 共存（54 机型认证）
- **【P0 ColorOS 17 三大深度缓存大户无损压榨（合计 `328 MB` RssAnon）】**（`一加 13T PKX110` 实机第 6.2/6.3 节捕获）：
  - `src/ballast_proc.c`：`is_cached_oem_ui_cold_target()` 新增收编 `com.oplus.securitypermission`（`uid=1000`, `adj=905`, `122.1M` RssAnon）、`com.coloros.weather2`（`adj=800`, `107.9M` RssAnon）与 `com.android.contacts`（`adj=800`, `97.7M` RssAnon），严格仅在深度缓存 `adj>=700` 且非活动态时执行无损 `MADV_PAGEOUT`（零冻结零杀、绝不触碰前台权限弹窗/拨号/联系人活跃态）。
- **【P1 多调度透明共存、游戏护航与 54 机型认证】**：
  - `policy/packages.json` + `ksu/{service,customize,start_temp_root}.sh`：`coexist_perf_regex` 新增识别 `ziyu` 调度模块，与 `YH_YC` / `asoul_affinity_opt` / `extreme_gt` / `fgetpriority` / `uvctl` 透明共存并锁稳 VM 参数；
  - `src/ballast_main.c` + `BallastPolicy.java`：游戏前台零抖护航新增 `com.baitian.aqcs.aqcssy.nearme.gamecenter`（奥奇传说手游）；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **54 款机型 `一加 13T (PKX110 / OP60F5L1，骁龙 8 至尊版 12G · ColorOS 17.0.2 · Linux 6.6 · zstdn_o)`**。
- **【全栈回归测试与在线更新】**：新增 `Fluorine_r15` 原生 C 自检（`--test-fluorine-r15`, `rc=1204`）、`BallastPolicyTest` 54 机型断言与离线 Shell 校验；同步更新 `update.json` (`1073`) 与 `changelog.md`。

## Fluorine_r14 (versionCode 1072) — `OPPO Find X9s Pro (PME110 / OP61C1L1)` 天玑 9500 深度适配 + `uxdesign` 139M 无损压榨 + `ColorosFreeze`/`Cirno`/`Mubei`/`CZero` 冲突识别（53 机型认证）
- **【P0 ColorOS 17 `com.oplus.uxdesign` (`139.0 MB` RssAnon · `adj=975`) 深度缓存无损压榨】**（`OPPO Find X9s Pro PME110` 实机第 6.2 节捕获）：
  - `src/ballast_proc.c`：`is_cached_oem_ui_cold_target()` 新增收编 `com.oplus.uxdesign`，仅在深度缓存 `adj>=700` 且非活动态时执行无损 `MADV_PAGEOUT`（零冻结零杀、保留完整保护，单进程立省 ~`110 MB` 物理运存且主题/图标切换零卡顿）。
- **【P0 第三方墓碑 / 冻结器模块与 App 全量冲突识别】**（`PME110` 实机捕获 `ColorosFreeze v10` 抢占 `/sys/fs/cgroup/frozen` 冻结微信/KSU 导致 10s 解冻毛刺，及 `com.mubei.android` / `com.web.czero` / `io.github.adkimsm.cirno`）：
  - `policy/packages.json` + `ksu/{service,customize,start_temp_root}.sh`：`conflict_shield_regex` 新增 `coloros[_-]?freeze|cirno`；
  - `src/ballast_proc.c` (`is_conflict_tombstone_app_pkg()`) + `ksu/service.sh`：冲突应用纯告警列表新增 `com.mubei.android`、`com.web.czero`、`io.github.adkimsm.cirno`，透明提示用户关闭多墓碑抢占而不擅自禁用。
- **【P1 液态玻璃桌面 / 定制键盘护航与 53 机型认证】**：
  - `policy/packages.json` + `src/ballast_proc.c`：保护 `com.dafeiyu.liquidglass.desktop.launcher`（液态玻璃桌面）与 `plugin2.htetznaing.com.oppo.qemu.keyboard`（OPPO 定制键盘插件）；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **53 款机型 `OPPO Find X9s Pro (PME110 / OP61C1L1，天玑 9500 16G · ColorOS 17.0.2 · Linux 6.12 · hwonly 硬件 ZRAM)`**。
- **【全栈回归测试与在线更新】**：新增 `Fluorine_r14` 原生 C 自检（`--test-fluorine-r14`, `rc=1203`）、`BallastPolicyTest` 53 机型断言与离线 Shell 校验；同步更新 `update.json` (`1072`) 与 `changelog.md`。

## Fluorine_r13 (versionCode 1071) — `Note 11T Pro (xaga)` / `K30 Pro 6G 移植 (lmi)` / `一加平板 2 Pro (OPD2413)` / `一加 Ace 7 Pro (PMS110)` 四机深配 + 天玑 `mm_stat` 64位下溢根修 + 6G 6144M 校准（52 机型认证）
- **【P0 天玑 / Linux 5.10 ZRAM `mm_stat` 字段 2 (`compr_data_size`) 64 位下溢根修】**（`Redmi Note 11T Pro xaga` MT6895 实机第 3 节捕获：`mm_stat` 字段 2 下溢为 `18446744071580141854`，导致原解析丢弃整行并回报 `zram_orig_mb=0 / zram_ratio=0.00`）：
  - `src/ballast_core_logic.h` + `src/ballast_cli.c`：新增无依赖函数 `sanitize_zram_mm_stat_core()`，统一防护字段 1（荣耀 Hyperhold）与字段 2（天玑 5.10）64 位计数下溢，当 `compr_data_size > 1TB` 时自动以健康的字段 3 `mem_used_total` 兜底恢复准确压缩比（`xaga` 实测 `3444M / 960M = 3.59x`）；
  - `src/ballast_sysfs.c`：`parse_zram_mm_stat_saturation()` 补齐 `compr > 0 && compr <= 1TB` 边界防护，杜绝异常计数干扰 ZRAM 碎片判定；
  - `ksu/ballast_probe.sh` & `ksu/system/bin/ballast_probe`：同步修复 `_sample_metrics_line` 与第 3 节 `mm_stat` 格式化输出，彻底消除 `17592186042385.2MB / ratio=0.00x`。
- **【P0 6GB 小内存专属 ZRAM 校准 + 崩溃循环守护精准止损】**（`Redmi K30 Pro 6G` 移植 HyperOS 4.0 `lmi` 实机 `MemTotal=5599 MB`）：
  - `ksu/service.sh` & `ksu/check.sh`：`RAM_TIER="8g"` + `ZRAM_PERCENT>=100` 针对 `MemTotal <= 6.25G`（6GB 机型）自动匹配 `6144 MB`（`4GB` 匹配 `4096 MB`）而非强配 `8192 MB`（146% 过度换出），同步消除 `check.sh` 误报 `预期 8192 MB`；
  - `ksu/service.sh`：`stop_log_daemons()` 新增停用纯用户态抓包日志 `vendor_tcpdump`（`xaga` 捕获），并新增移植老内核 ROM 精准止损：仅当 `init.svc.iorapd = restarting`（崩溃循环）时执行 `stop iorapd`，绝不误触健康运行的 `iorapd`。
- **【P1 四机高占用无损内存压榨与 52 机型认证】**：
  - `src/ballast_reclaim.c`：`run_smart_cold_page_pass()` 新增收编 `com.coloros.phonemanager`（`OPD2413` 8G 平板 `adj=250` `76.3M` Anon / `116.1M` PSS，离前台+非游戏 `>=64M` 留 `32M` 温热地板）与 `com.bytedance.android.doubaoime:push` / `:sandboxed_process*`（`PMS110` 豆包输入法附属子进程 `63M+73M=136M` Anon，`>=56M` 留 `28M` 地板、100% 零触碰主输入法进程）；
  - `src/ballast_proc.c`：`is_cached_oem_ui_cold_target()`（严格 `adj>=700` 无损换出）新增 `com.milink.crossdeviceservice`（`53M`）、`com.xiaomi.vtcamera`（`41.5M`）、`com.android.htmlviewer:remote`（`48.1M`）、`com.oplus.pantanal.ums:uiSetting`（`36.2M`）、`com.coloros.colordirectservice`（`34.1M`）；
  - `policy/packages.json` + `src/ballast_proc.c` + `src/ballast_main.c` + `BallastPolicy.java`：SSOT 保护第三方输入法 `io.github.howard20181.ime`、第三方桌面 `com.droiddeck.launcher` / `app.halotv.launcher` / `com.xiaoshaoji.launcher` 与 `com.oplus.game.empowerment.folder`；游戏前台护航新增 `com.tencent.tmgp.codev`（无畏契约手游）、`com.kiloo.subwaysurf`、`com.netease.x19`；
  - `BallastPolicy.CERTIFIED_DEVICES` 认证升级至 **52 款机型**（新增 `#50 Redmi Note 11T Pro (22041216C/xaga)`、`#51 Redmi K30 Pro 6G 移植 (lmi)`、`#52 一加平板 2 Pro (OPD2413/OP615EL1)`，并同步升级 `一加 Ace 7 Pro (PMS110)` 永久+临时 Root 双验证）。
- **【全栈回归测试与在线更新】**：新增 `Fluorine_r13` 原生 C 自检（`--test-fluorine-r13`, `rc=1202`）、宿主 C `sanitize_zram_mm_stat_core` 单测、`BallastPolicyTest` 52 机型断言与 6G ZRAM 离线 Shell 校验；同步更新 `update.json` (`1071`) 与 `changelog.md`。

## Fluorine_r12 (versionCode 1070) — `一加 Ace 6T (PLR110)` ColorOS 16.1 `dsh-rootd` 临时 Root 二轮深配 + 微信 `:hotpot` 96M / 小布 `107M`+`:aiCall` `97M` 压榨 + `fuckgetpriority`/`ColorX`/`uvctl` 共存
- **【P0 微信 `:hotpot..` (`95.9 MB` PSS / `83.1 MB` Anon) 闲置子进程精准治理】**（`一加 Ace 6T` ColorOS 16.1 实机第 6.2 节捕获）：
  - `src/ballast_freeze.c`：`classify_idle_subproc_sig()`（`is_wc_pkg`）新增匹配 `:hotpot`（微信隔离沙盒/热更新子进程），`adj=250..599` 无损 `MADV_PAGEOUT`、`adj>=600` 温和 `SIGTERM` 清理，零影响微信主进程与 `:push` 消息接收。
- **【P0 ColorOS 16.1/17 小布语音 `107.4M` (`adj=100`) & `:aiCall` `96.7M` (`adj=975`) 无损压榨】**：
  - `src/ballast_reclaim.c`：`run_smart_cold_page_pass()` 新增收编常驻 `adj=100` 的 `com.heytap.speechassist`（录音采集门控 + 非游戏期 `>=72 MB` 触发无损 `MADV_PAGEOUT`，保留 `36 MB` 温热地板，零冻结零杀、语音唤醒零卡顿）；
  - `src/ballast_proc.c`：`is_cached_oem_ui_cold_target()` 新增 `com.heytap.speechassist:` 前缀，捕获深度缓存 `adj=975` 的 `com.heytap.speechassist:aiCall`（`96.7 MB` RssAnon / `0 MB` Swap）无损换出。
- **【P1 代理与第三方模块透明共存】**：
  - `policy/packages.json`：新增保护 `com.github.surfing`（Surfing Clash/Sing-box 代理防断连）与 `com.oplus.voice.crs`；
  - `policy/packages.json` + `ksu/{service,customize,start_temp_root}.sh`：`coexist_perf_regex` 扩展 `(f|fuck)getpriority|colorx|uvctl`，全面识别 `fuckgetpriority`、`ColorX`、`uvctl` 共存；
  - `BallastPolicy.CERTIFIED_DEVICES`：`一加 Ace 6T (PLR110 / OP6117L1)` 认证扩展为 `ColorOS 16.1 / 17` 永久 + `dsh-rootd` 临时 Root 双验证。
- **【全栈回归测试与在线更新】**：新增 `Fluorine_r12` 原生 C 自检（`--test-fluorine-r12`, `rc=1201`）、`BallastPolicyTest` 与离线 Shell 校验；同步更新 `update.json` (`1070`) 与 `changelog.md`。

## Fluorine_r11 (versionCode 1069) — `Xiaomi 14 (23127PN0CC / houji)` HyperOS 4.0 深度压榨适配 + 小爱 231M / 豆包 `:miniappX` 160M / 运动健康 `:device` 84M 瘦身（49 机型认证）
- **【P0 HyperOS 4.0 常驻 `adj=100/200` 语音与穿戴大户无损压榨】**（`Xiaomi 14 houji` 实机第 6.2 节捕获）：
  - `src/ballast_reclaim.c`：`run_smart_cold_page_pass()` 新增收编 `com.miui.voiceassist`（小爱同学，实测常驻 `adj=100`、`231.5 MB` RssAnon / `2.6 MB` Swap，录音采集门控 + 非游戏期 `>=96 MB` 触发无损 `MADV_PAGEOUT` 并保留 `48 MB` 温热地板，零冻结零杀、语音唤醒零卡顿，单进程额外压出 ~`183 MB` RssAnon）；
  - `src/ballast_reclaim.c`：同步收编 `com.mi.health:device`（小米运动健康穿戴守护，实测 `adj=200`、`83.7 MB` RssAnon / `1.8 MB` Swap，非游戏期 `>=56 MB` 触发无损 `MADV_PAGEOUT` 并保留 `28 MB` 温热地板，零冻结零杀、手环/手表蓝牙 100% 不断联）。
- **【P0 豆包 AI (`com.larus.nova`) `:miniappX` (`160.2 MB` RssAnon) 子进程分级治理 + 49 机型认证】**：
  - `src/ballast_freeze.c`：`classify_idle_subproc_sig()` 与 `trim_wechat_idle_subprocs()` 新增收编 `com.larus.nova` 的 `:miniapp*` 与 `sandboxed_process*`（`:miniapp*` 走交互小程序高保活档：`adj=250..899` 仅无损 `MADV_PAGEOUT`，仅 `adj>=900` 深度缓存期清理，100% 跳过 `:push`）；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **49 款 Xiaomi 14 (`23127PN0CC` / `houji`，骁龙 8 Gen 3 12G · HyperOS 4.0 Android 17 · Linux 6.1 · v1/v2 混合拓扑)**。
- **【全栈回归测试与在线更新】**：新增 `Fluorine_r11` 原生 C 自检（`--test-fluorine-r11`, `rc=1200`）、`BallastPolicyTest` 49 机型断言与离线 Shell 校验；同步更新 `update.json` (`1069`) 与 `changelog.md`。

## Fluorine_r10 (versionCode 1068) — `Xiaomi MIX Fold 4 (24072PX77C / goku)` HyperOS 4.0 深度压榨适配 + 传送门 132M / AICR 子进程瘦身 + `dev.os4.fps` 零 Binder 风暴（48 机型认证）
- **【P0 HyperOS 4.0 传送门 `132.5M` & `com.xiaomi.aicr:*` 子进程无损压榨】**（`Xiaomi MIX Fold 4` 实机第 6.2/9.1 节捕获）：
  - `src/ballast_reclaim.c`：`run_smart_cold_page_pass()` 新增收编 `com.miui.contentextension`（`adj=200`、`132.5 MB` RssAnon / `54.7 MB` Swap，非游戏/相机期间 `>=64 MB` 触发无损 `MADV_PAGEOUT`，保留 `32 MB` 温热地板，零冻结零杀，单进程额外释放约 `~100 MB` RssAnon）；
  - `src/ballast_proc.c`：`is_cached_oem_ui_cold_target()` 新增 `com.xiaomi.aicr:` 前缀，全面覆盖 `com.xiaomi.aicr:agentProvider`（`adj=925`、`85.2 MB` RssAnon）与 `com.xiaomi.aicr:actionprovider`（`adj=935`、`211 MB` PSS）在 `adj>=700` 深度缓存期无损压实。
- **【P0 根治 `dev.os4.fps` / `hyperprivacyguard` 63 次同步 Binder 延迟刷屏 + HyperOS 4.0 折叠生态护航】**：
  - `policy/packages.json`：新增保护 `dev.os4.fps`（原日志累计 63 次同步 Binder 延迟）、`io.github.hyperprivacyguard`、`com.miui.home.kashi.ext`（桌面扩展）、`io.github.silverpoetry.hyperos.aodbridge`、`com.Roselia.Aod`、`io.github.leset0ng.hypertorchisland`、`com.leon.superisland`、`cn.yin.island`、`com.auto.island.pro`、`dev.island.iosanim` 与 `com.sohu.inputmethod.sogou.vivocar`；
  - `policy/packages.json` + `ksu/{service,customize,start_temp_root}.sh`：`coexist_perf_regex` 新增 `ultra[_-]?performance|yhgames`，透明共存 `ultra_performance` 与 `YHGames`（保留其 CPU/游戏调度并锁定 Ballast VM 参数）；
  - `src/ballast_main.c` + `BallastPolicy.java`：游戏前台零卡顿护航新增《王国保卫战 6》(`kingdomrush6.genesis`)、《白色情人节》(`whiteday.game`)、`com.hermes.j1game`、`com.tencent.game.SSGame`、`com.qqgame.hlddz`；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **48 款 Xiaomi MIX Fold 4 (`24072PX77C` / `goku`，骁龙 8 Gen 3 16G · 折叠双屏 · HyperOS 4.0 · Linux 6.1 · v1/v2 混合拓扑 · zstd 3.54x)**。
- **【全栈回归测试与在线更新】**：新增 `Fluorine_r10` 原生 C 自检（`--test-fluorine-r10`, `rc=1199`）、`BallastPolicyTest` 与离线 Shell 回归断言；同步更新 `update.json` (`1068`) 与 `changelog.md`。

## Fluorine_r9 (versionCode 1067) — 荣耀 MagicOS 临时 Root（含软重启后久用）突然死机重启全链路根修
- **【P0 根治荣耀 MagicOS 临时 Root（纯临时 Root + 软重启 LKM）用一段时间后突然死机重启】**（对照稳定基线 `Nitrogen_r15/r16` 逐行 Diff 定位）：
  - **6 节点 Hyperhold + MagicOS 全量探测**（`src/ballast_sysfs.c` + `ksu/common.sh`）：`is_hyperhold_eswap_active()` 与 `ballast_is_hyperhold()` 从仅 2 节点扩展至 6 节点（补齐 `/sys/block/zram0/hyperhold_enable`、`/sys/block/zram0/hyperhold_report`、`/dev/memcg/memory.hyperhold_stat`、`/proc/sys/vm/hyperhold_enable`）；C 侧新增零开销缓存函数 `is_magicos_or_hyperhold_fast()`（额外识别 `ro.build.version.magic`、`/proc/iaware_mem`、`/dev/memcg/memory.zswapd_pressure_show`），覆盖新版 MagicOS 与关闭智慧运存的场景；
  - **Hyperhold `zram0` 全链路防 `swapoff`/`reset=1` 内核恐慌**（`src/ballast_sysfs.c` + `ksu/start_temp_root.sh`）：`is_zram_hw_locked_live()` 在 Hyperhold 下直接返回 `true`（杜绝 `guard_zram_alg_drift()` 60s 周期误触发热切脚本），`start_temp_root.sh` 同步豁免 Hyperhold `zram0` 的 `--zram`/`mem_limit`/`compact` 写入；
  - **MagicOS/Hyperhold 全模式严格对齐 `Nitrogen_r15/r16` 零重启边界**（`src/ballast_core_logic.h` + `src/ballast_proc.c` + `src/ballast_cage.c` + `src/ballast_freeze.c`，**零影响 ColorOS/HyperOS/OriginOS/Flyme/OneUI 满血压榨**）：
    1. `is_idle_cached_freeze_sweep_allowed_core()`：在 MagicOS/Hyperhold 上关闭 `Oxygen_r9` 引入的 5 分钟周期盲冻巡检（前台切后台正常墓碑冻结 100% 保留），杜绝误冻荣耀后台系统/合作组件触发 `iaware`/Watchdog 死机重启；
    2. `is_bg_svc_reclaim_allowed_core()`：在 MagicOS/Hyperhold 上关闭 `Nitrogen_r22` 新增的 `adj=400..699 / 800..899` 不可冻后台服务回收（避免在荣耀 v1 `/dev/memcg` 上回落触发 `/proc/<pid>/reclaim` 或 `MADV_PAGEOUT` 导致 Hyperhold `zswapd` 死锁）；
    3. `should_use_strict_r16_uid_safety_core()`：`uid_inspect_reclaim_safety()` 在 MagicOS/Hyperhold 上恢复 `Nitrogen_r16` 严格 `adj>=600`（跳过 `adj=500/800`）UID 软笼/回收门控；
    4. `is_temp_root_oem_madvise_allowed_core()` 与 `is_v1_soft_cage_madvise_adj_ok_core()`：在 MagicOS/Hyperhold 上跳过 `Nitrogen_r23` 临时 Root `uid=1000`/OEM `MADV_PAGEOUT` 并将 v1 软笼地板维持在 `adj>=500`。
- **【全栈回归测试与在线更新】**：新增 `Fluorine_r9` 原生 C 自检（`--test-fluorine-r9`, `rc=1198`）、宿主 C 逻辑单元测试与离线 Shell 回归断言；版本升级至 `Fluorine_r9` (`versionCode=1067`)。

## Fluorine_r8 (versionCode 1066) — `一加 Ace 6T` / `realme GT7 Pro` / `OPPO Find X9 Ultra` 深配 + 白名单全量穿透根修 + 荣耀 Hyperhold 防重启加固（47 机型认证）
- **【P0 根治“白名单/禁用名单找不到已安装应用” 4 层全链路修复】**：
  - **根因**：国产 ROM（ColorOS/HyperOS/OriginOS/MagicOS）在未授予 `com.android.permission.GET_INSTALLED_APPS` 时不会抛错或返回空表，而是静默截断 `pm.getInstalledApplications()` 仅返回极少数系统包；同时大量玩家安装了 `hma_oss_zygisk`（隐藏应用列表），若规则覆盖 `com.ballast.lsp` 也会导致第三方应用在列表中消失；
  - **4 层根修**（`AndroidManifest.xml` + `BridgeClient.java` + `SettingsBridgeServer.java` + `MainDialogsController.java` + `LiquidGlassOverlay.java`）：
    1. Manifest 增补 `com.android.permission.GET_INSTALLED_APPS` 声明；
    2. `SettingsBridgeServer` 新增零 Root `system_server` (`uid=1000`) 桥接动作 `ACT_LIST_APPS`，直接以系统身份枚举全部已安装应用并交叉校验 `/data/system/packages.list`，**100% 穿透 OEM 隐私截断与 HMA 隐藏**；
    3. 本地同步合并 `MATCH_ALL|MATCH_DISABLED_COMPONENTS` + `ACTION_MAIN/CATEGORY_LAUNCHER` 活动查询，并在无 LSPosed 桥接且检测到列表疑被截断（用户应用 `<5`）时按需触发只读 `packages.list` 兜底；
    4. 白名单搜索框新增无结果时一键 **「＋ 手动添加包名」** 按钮及权限/HMA 排查引导。
- **【P0 荣耀 MagicOS Hyperhold 防重启主动加固】**：
  - `ksu/service.sh` (`setup_zram`) 与 `ksu/switch_zram_alg.sh` 新增 `ballast_is_hyperhold` 守卫：检测到荣耀/华为 Hyperhold (`eswap`) 引擎且 `zram0` 已挂载时原地安全保留，严禁执行 `swapoff` + `reset=1` 避免 Hyperhold 内核 `bio/eswap` 引用崩溃重启；
  - `src/ballast_core_logic.h` (`is_hyperhold_oem_sweep_exempt_core()`) + `src/ballast_freeze.c`：在 Hyperhold 环境下，空闲缓存定期巡检自动豁免 `com.hihonor.*` / `com.huawei.*` / `com.honor.*` 系统服务，防止冻结未收录荣耀组件触发 `iaware`/Watchdog 重启。
- **【P0 三份 ColorOS 17 实机报告深度压榨 + 47 机型认证】**：
  - **`realme GT7 Pro (RMX5090 / RE602CL1)`**（第 47 款认证 · 骁龙 8 至尊版 16G Linux 6.6）：`classify_idle_subproc_sig()` 补齐快手极速版实测 `810 MB` 泄漏子进程（`:kwv_sandboxed`、`:mini`、`:commonMiniService`、`:messagesdk`，其中 `:mini*` 走小程序高保活档）；保护微信推送转发助手 `com.smjcco.wxpusher`；
  - **`一加 Ace 6T (PLR110 / OP6117L1)`**（第 46 款认证 · 骁龙 8 Gen 5 12G Linux 6.12，已实测 `Fluorine_r7` `dynamic_swappiness=180 0 180 0` / `VM_REPAIRS=0` / 峰值解冻 `37ms`）：新增 `com.oplus.dmp:main`（`adj=100`, `91.8M` Anon）非游戏无损 `MADV_PAGEOUT`（保留 `24M` 温热地板）；
  - **`OPPO Find X9 Ultra (PMA110 / PMA120 / OP61BDL1)`**（骁龙 8 Elite Gen 5 16G Linux 6.12 `dsh-rootd` 临时 Root）：将 `com.oplus.wallpapers`（`adj=900`, **`315.4M` Anon / `0.9M` Swap**）与 `com.oplus.aiunit:*`（`:worker54` `151.7M` PSS）纳入 `is_cached_oem_ui_cold_target()`（`adj>=700` 无损冷页换出，兼顾临时/永久 Root）；新增 `com.oplus.gesture`（`adj=100`, `94.3M` Anon -> `32M` 温热地板）非游戏压榨；补护 `com.iflytek.inputmethod.assist` 及 `PMA110` 型号直匹配。

## Fluorine_r7 (versionCode 1065) — `realme GT8 Pro (RMX5200 / RE6030L1)` 二轮深度复调 + 手机管家双 AI 子进程 152M 压榨 + `callservice`/`soter`/`account` 防误冻 + `zram_opt` 180 精准自愈 + `zero_elsa` 冲突识别（45 机型认证）
- **【P0 安全护航】终结 `com.os.callservice` 误冻与 `com.oplus.account`/`soterserver` 冻醒风暴**：
  - `realme GT8 Pro (RMX5200 / RE6030L1)`（ColorOS 17.0.2 · 骁龙 8 Elite Gen 5 16G · Linux `6.12.69` · 连续运行 41.7h 诊断报告）实机暴露：通话服务 `com.os.callservice` 出现在 `FROZEN_LIST`、账号服务 `com.oplus.account` 触发 `162` 次 LSPosed 冻醒（峰值解冻耗时 `3738ms`）、指纹支付守护 `com.tencent.soter.soterserver` 冻结 1 秒即被唤醒；
  - 将 `com.os.callservice` 纳入 SSOT 全栈核心保护（`coloros.core_guard` + `default_wl` + `CORE_PROTECTED_PKGS`）及 `k_realtime_exempt_pkgs`；将 `com.tencent.soter.soterserver` 与 `com.oplus.account` 纳入免冻白名单（并保护 `soterserver` 于 LSPosed 核心表），完整保留其 `cage_64_bg` 软笼与 `is_safe_oem_cold_target()` 无损 `MADV_PAGEOUT`，零解冻风暴且不损运存收益。
- **【P0 精准压榨】手机管家双 AI/广告识别子进程 (`152.3MB` 匿名页) 纳管**：
  - 实机捕获 `com.coloros.phonemanager:adidentify`（`76.2MB` Anon / `3.3MB` Swap, `adj=915`）与 `com.coloros.phonemanager:ai_voice_detect`（`76.1MB` Anon / `3.3MB` Swap, `adj=915`）；同步纳入 `is_cached_oem_ui_cold_target()`，跨 K2 / v1 / 息屏 / 临时 Root 全通路执行 `adj>=700` 无损冷页 `MADV_PAGEOUT`。
- **【P0 精修】Linux `6.12` `oplus_bsp_zram_opt` 原厂 `threshold1=100` 漂移自愈回 `180`**：
  - 实机捕获 Linux `6.12.69` 默认 `vm_swappiness_threshold1=100` / `threshold2=120`；升级 `oplus_zram_opt_swappiness_drifted_core(cur_val, want_swap, kernel_capped_100)` 与 `src/ballast_sysfs.c` `s_zopt_capped_100` 实测位图——首次发现 `100 != 180` 主动自愈写回 `180`，仅在实测内核拒绝 `>100` 时才置位宽容 `100`，兼顾 Linux 6.12 满血自愈与旧内核零空转。
- **【P1 冲突同步】`zero_elsa` 冲突模块全栈识别**：
  - 在 `policy/packages.json` `conflict_shield_regex` 与 `ksu/{service,customize,start_temp_root}.sh` 回退正则中同步加入 `zero[_-]?elsa`。

## Fluorine_r6 (versionCode 1064) — `一加 Ace 3 (PJE110 / OP5CF9L1)` ColorOS 17 满血深配 + `oplus_bsp_zram_opt` 动态阈值根修 + `cosa` 零冻醒风暴 + `v1` 400+ 大户标冷（45 机型认证）
- **【P0 根修全系 ColorOS `oplus_bsp_zram_opt` 动态阈值锁死 `vm_swappiness=60` 与乒乓自愈】**：
  - `一加 Ace 3 (PJE110 / OP5CF9L1)`（ColorOS 17.0.0 `Android 17` · 骁龙 8 Gen 2 12G · Linux `5.15.180` `v1 /dev/memcg + v2 freeze`）实机诊断暴露：此前仅写 `vm_swappiness` 与 `swappiness_threshold1/2_size=0` 而未同步 `vm_swappiness_threshold1/2`（保持 `60`），致使内核 `/proc/oplus_mem/dynamic_swappiness=60 0 60 0` 在任意 ZRAM 用量下反向将 `vm_swappiness` 与 `kswapd_swappiness` 压回 `60`，引发 `VM_REPAIRS=30` 乒乓自愈并拖慢 kswapd 匿名页回收；
  - `ksu/common.sh`、`ksu/service.sh`、`ksu/customize.sh`、`ksu/start_temp_root.sh`、`ksu/check.sh` 与纯 C 守护 `src/ballast_core_logic.h` (`oplus_zram_opt_swappiness_drifted_core()`) + `src/ballast_sysfs.c` 全栈同步：在写入 `swappiness_para` 前先将 `vm_swappiness_threshold1/2`、`vm_swappiness`、`hybridswapd_swappiness` 与 `direct_vm_swappiness` 同步至有效水位（自动兼容内核 `>100` 钳位至 `100` 并带防自旋回读拒绝掩码，卸载 100% 还原原值）。
- **【P0 终结 `com.oplus.cosa` 循环冻醒风暴（`LSP_THAW_WAKES=41`、`THAW_LAT_MAX_MS=10096ms`）】**：
  - 将 `com.oplus.cosa` 纳入 SSOT 免冻白名单与 LSPosed `CORE_PROTECTED_PKGS`（完整保留 `cage_64_bg` 与 `is_cached_oem_ui_cold_target()` 在 `adj>=700` 下的无损冷页 `MADV_PAGEOUT`），彻底消除 10 秒解冻延迟毛刺且不损失一分内存压榨收益。
- **【P1 `v1 /dev/memcg` 永久 Root 后台巨兽 (`adj=400..499` 且 `RssAnon>=80MB`) 温和标冷】**：
  - `src/ballast_core_logic.h` (`RECLAIM_PASS_V1_DYNAMIC`)：针对 `v1 /dev/memcg` 内核上停留在 `adj=400..499`（非感知后台服务/近期应用带，如抖音 `435` 占 `371MB Anon`）的非核心非白名单大户（`>=80MB`），永久 Root 放行温和 `MADV_COLD` 标冷（临时 Root 严守 `adj>=500`、`<80MB` 与 `adj<=300` 绝不触碰）。
- **【P1 45 机型完美适配认证 + 一加 Ace 3 生态护航】**：
  - 正式认证 `一加 Ace 3 (PJE110 / OP5CF9L1)`（**45 机型认证**）；保护今日壁纸 (`btm.m.todaywallpaper`)、爱玩机工具箱 (`com.byyoung.setting`) 与《蜡笔小新：煤炭镇的小白》(`com.crunchyroll.gv.shinchanshiroandcoal.game`) 前台零抖护航。

## Fluorine_r5 (versionCode 1063) — `一加 Ace 2 (PHK110 / OP5913L1)` ColorOS 15.0.2 满血深配 + `v1` 巨型缓存 2:1 无损压榨 + `qesdk` `uid1000` 瘦身（44 机型认证）
- **【P0 根治 `v1 /dev/memcg` 巨型深度缓存大户 (`>=160M` Anon, `adj>=900`) `swap >= anon` 漏压】**（`src/ballast_core_logic.h`）：
  - **实机抓现行**：一加 Ace 2（`PHK110` / `OP5913L1`，ColorOS 15.0.2 `Android 15` · 骁龙 8+ Gen 1 `SM8475` 16G · Linux `5.10.226` `v1 /dev/memcg + v2 freeze`）实测中，巨型深度缓存应用（如 `com.larus.nova` `adj=940`, **`211.4 MB` RssAnon / `217.7 MB` VmSwap**）在无 `memory.high` 软笼的 `v1` 内核上因 `swap_kb >= anon_kb` 触发 `RECLAIM_PASS_V1_DYNAMIC` 提前停压，导致 211 MB+ 闲置匿名页常驻物理内存；
  - **零风险精修**：永久 Root 下仅针对 `adj >= 900` 且 `anon_kb >= 160 MB` 的巨型深度缓存大户，将 `v1` 停压阈值由 `1:1` 放宽至 `2:1`（`swap_kb >= anon_kb * 2`），单机可从 400MB+ 级后台大户额外释放 150–200 MB+ 物理运存；临时 Root 及中小进程仍严格维持 1:1 零抖动。
- **【P0 高通 `vendor.qti.qesdk.sysservice` (`uid=1000`, `54.5M` Anon) 无损瘦身】**（`policy/packages.json` + `src/ballast_proc.c`）：
  - 新增 `vendor.qti.qesdk.sysservice` 至 SSOT `uid1000_oem_64`（`U64`: `36 -> 37`）与 `is_safe_oem_cold_target()`，跨 `v1`/`v2` 高通设备无损压出冷匿名页。
- **【P1 44 机型认证 + ColorOS GKD+ / 玩机生态 / ProShot 相机护航 + `sd8_universal_game` 共存】**（`policy/packages.json` + `src/ballast_main.c` + `BallastPolicy.java` + `ksu/service.sh` + `ksu/customize.sh` + `ksu/start_temp_root.sh`）：
  - 正式收录第 44 款实机认证机型：**`一加 Ace 2 (PHK110 / OP5913L1)`**（按 `model=PHK110` 优先匹配，兼容 `device_faker` 机型代号伪装）；
  - 全栈保护 `li.songe.gkd.plus`（补齐 ColorOS 保护 + `core_guard` + LSPosed `CORE_PROTECTED_PKGS`）、`cn.rkbkosp.oppopushguard`、`com.op.aod.enhance`、`io.github.dearendwang.watchhelper`、`top.mmjz.floatingclouds`（兼入 `transient_overlays`）及 `io.github.a422015028.screenshot`（兼入 `transient_overlays`）；
  - 专业手动相机 `com.riseupgames.proshot2` 纳入前台零抖护航（`k_fg_guard_pkgs` + `k_realtime_exempt_pkgs` + `GAME_OR_CAMERA_TOKENS` `"proshot"`）；
  - `coexist_perf_regex` 全量同步新增 `sd8_universal_game` 识别（透明标记 `(vm-locked)`）；
  - 新增 `Fluorine_r5` 原生 C 自检（`--test-fluorine-r5`, `rc=1194`）、宿主 C 单元测试与离线 Shell 回归断言。

## Fluorine_r4 (versionCode 1062) — `OPPO A6s (PLT120 / OP5E1EL1)` ColorOS 17 8G 满血深配 + `zstdn_o` 自动择优 + 双开 GMS 160M / 相册 130M 无损压榨（43 机型认证）
- **【P0 ColorOS 17 `zstdn_o` 自动择优支持（8G 机立省 ~350–450 MB 物理内存）】**（`ksu/common.sh` + `ksu/service.sh`）：
  - **实机抓现行**：OPPO A6s（`PLT120` / `OP5E1EL1`，天玑 6300 `MT6835` 2.4GHz · 8G RAM · ColorOS 17.0.0 · Linux `6.18.21`）内核 `comp_algorithm` 暴露 `lzo-rle lzo [lz4] zstd zstdn_o`（仅有 `zstdn_o`，无 `zstdn`），且主频 `2400000 kHz < 2600000 kHz`，导致旧版 `select_best_zram_alg()` 自动回退选 `lz4`（实测压缩比仅 **`2.36x`**，2.15 GB 原始换出吃掉 **`932 MB`** 物理内存）；
  - **根修**：`select_best_zram_alg()` 在 `zstdn` 之后立即优先择优 ColorOS 17 NEON 硬件加速 **`zstdn_o`**（压缩比 ~4.0x），`select_best_recomp_alg()` 同步纳入 `zstdn_o` 识别，8G 机型可直接多腾出 **~400 MB** 真实可用物理内存。
- **【P0 解锁主空间 SensorGuard 对双开 999 GMS (`160 MB`) 的连带阻塞】**（`src/ballast_core_logic.h` + `src/ballast_cage.c` + `src/ballast_proc.c`）：
  - **实机抓现行**：主空间 GMS (`uid=10108`) 常驻被动定位/活动传感器进入 `active_guards` 后，因按包名匹配，导致 UID-only 软笼回退连带跳过双开 999 GMS（`uid=99910108`：`com.google.android.gms` **`102.7 MB`** + `com.google.android.gms.unstable` **`57.3 MB`**，`adj=250`，合计 **`160 MB` Anon**）；
  - **零风险精修**：新增纯逻辑门控 `is_sensor_guarded_clone_or_gms_reclaim_ok_core()`——严守 `cgroup.freeze` 100% 禁冻与 UID `memory.high=max` 零阻塞，不碰 `adj<=200`、临时 Root 或录音/通话态，仅对永久 Root 下分身 UID (`>=100000`) 与 GMS 的 `adj>=250` 进程放行无损 `MADV_PAGEOUT`；同步将 `com.google.android.gms.unstable` 纳入 `is_cached_oem_ui_cold_target()`。
- **【P0 ColorOS 17 相册 `adj=100` (130M) + 查找手机/闹钟无损瘦身】**（`src/ballast_reclaim.c` + `src/ballast_proc.c`）：
  - `com.coloros.gallery3d` 后台常驻 `adj=100`（实测 **`130.2 MB` Anon**）新增离前台/非相机游戏期无损 `MADV_PAGEOUT`（触发 `>=80M`，保留 **`48 MB` 温热地板**，前台打开相册或拍照/游戏时 100% 跳过）；
  - 新增 `com.coloros.findmyphone`（`adj=500`, `61.9M`）纳入 `is_safe_oem_cold_target()`（保持 100% 核心保护/免冻免杀）及 `com.coloros.alarmclock`（`adj=955`, `74.8M`）纳入 `is_cached_oem_ui_cold_target()`（严守 `adj>=700` 无损换出，绝不影响闹钟响铃）。
- **【P1 43 机型认证 + 天玑 6300 / 云鸣潮 / Moonlight / 手柄映射护航】**（`policy/packages.json` + `src/ballast_main.c` + `BallastPolicy.java` + 测试套件）：
  - 正式收录第 43 款实机认证机型：**`OPPO A6s (PLT120 / OP5E1EL1)`**（ColorOS 17 · 天玑 6300 8G · Linux `6.18.21`）；
  - SSOT 新增护航 `com.mediatek.mt6835.gamedriver`、官方 Moonlight 串流 `com.limelight`（兼入 `k_fg_guard_pkgs` & `k_realtime_exempt_pkgs`）、手柄映射空间 `com.qx.gamepadspace`（兼入 `transient_overlays`）及鸣潮云游戏 `com.kuro.cloudgame`（兼入 `k_fg_guard_pkgs` + `GAME_OR_CAMERA_TOKENS`）；
  - 新增 `Fluorine_r4` 原生 C 自检（`--test-fluorine-r4`, `rc=1193`）、宿主 C 断言与离线 `zstdn_o` 实时 BusyBox 回归测试。

## Fluorine_r3 (versionCode 1061) — `一加 Ace 6 至尊版 (PMB110 / OP64D7L1)` ColorOS 17 满血深配 + 传感器护航 OEM 闲置无损压榨解锁 + `Aurora_clear` 墓碑冲突识别（42 机型认证）
- **【P0 根治 `SensorGuard` 误挡厂商闲置框架无损冷页换出（解锁 `pantanal:analyzer` 90.7M + `sceneservice` 79.8M + `deepthinker`）】**（`src/ballast_core_logic.h` + `src/ballast_cage.c` + `src/ballast_proc.c` + `src/ballast_antibloat.c`）：
  - **实机抓现行**：一加 Ace 6 至尊版（`PMB110` / `OP64D7L1`，ColorOS 17.0.2 `Android 17`，天玑 9500 `MT6993`，16G RAM，Linux `6.12.69` `uid-mem+pid-freeze`）诊断报告显示，ColorOS 厂商后台框架（`com.oplus.pantanal.ums`、`com.coloros.sceneservice`、`com.oplus.deepthinker`、`com.coloros.weather.service`）因常驻计步/地理围栏被动传感器长期位于 `active_guards`，导致旧版在 UID-only 软笼回退与 K2 冷热页分级中**连带跳过无损 `MADV_PAGEOUT`**——致使 `com.oplus.pantanal.ums:analyzer`（`adj=999`, **`90.7 MB`** Anon / 0 Swap）与 `com.coloros.sceneservice`（`adj=800`, **`79.8 MB`** Anon / 0 Swap）等 ~247 MB 闲置匿名页常驻物理内存不换出；
  - **零风险精修**：新增纯逻辑门控 `is_sensor_guarded_oem_reclaim_ok_core(is_oem_cold, adj, audio_capture, temp_root)`——严格维持 `cgroup.freeze` 100% 禁冻与 UID `memory.high=max` 零节流，也不触碰 `adj<=499` 活跃会话或录音/通话期间；仅对永久 Root 下的已纳管 OEM 闲置进程（`adj>=500`）放行无损 `MADV_PAGEOUT`（K2 + `update_uid_cage_smart_direct` 混合回退双轨同步生效），并将 `com.oplus.pantanal.ums:analyzer` 与 `com.coloros.sceneservice` 同步纳入 `is_cached_oem_ui_cold_target()`（兼顾临时 Root `adj>=700` 无损瘦身）及息屏 OEM 换出清单。
- **【P0 第三方墓碑 `Aurora_clear` / `/sys/fs/cgroup/aurora_frozen` 冲突检测全栈闭环】**（`policy/packages.json` + `ksu/service.sh` + `ksu/customize.sh` + `ksu/start_temp_root.sh`）：
  - `PMB110` 实测检测到 `Aurora_clear` 模块在 `/sys/fs/cgroup/aurora_frozen/` 下独立抢占 cgroup 冻结，却未被旧版 `conflict_shield_regex` 捕获；
  - 在 SSOT `conflict_shield_regex` 与三处 Shell 回退正则中同步补入 `aurora[_-]?clear|aurora[_-]?frozen`（并补齐 `service.sh`/`start_temp_root.sh` 的 `zram_tuner` 同步），同时在开机自启、热更新与临时 Root 模式均增加运行态 `/sys/fs/cgroup/aurora_frozen` 目录探测告警，确保状态面板与 WebUI 透明呈现双墓碑冲突。
- **【P1 42 机型认证 + 无名调音 DSP 护航 + 回归验证】**（`BallastPolicy.java` + `policy/packages.json` + `src/ballast_selftest.c` + `tools/test_host_c_logic.py` + `tools/test_shell_offline.py`）：
  - 正式收录第 42 款实机认证机型：**`一加 Ace 6 至尊版 (PMB110 / OP64D7L1)`**（ColorOS 17 · 天玑 9500 16G）；
  - SSOT 全量护航音频调校组件 `com.wuming.soundtune`（配合既有 `com.cyletix.cyime` 仓输入法、`com.sukisu.nova`、`com.mediatek.mt6993.gamedriver` 与 `bin.mt.plus.canary` 保护）；
  - 新增 `Fluorine_r3` 原生 C 自检（`--test-fluorine-r3`, `rc=1192`）、宿主 C 单元测试与离线 Shell 回归断言。

## Fluorine_r2 (versionCode 1060) — `Xiaomi 15 (24129PN74C / dada)` HyperOS 4.0 满血深配 + `v1` 软笼 `adj>=250` 解锁双开 GMS 218M + `aiservice`/`miwallpaper`/`uid1000` 500M+ 压榨（41 机型认证）
- **【P0 根治 `memcg-v1-soft` 软笼 `adj=250..499` 漏压（解锁双开 GMS 218 MB 与全系 v1 软笼）】**（`src/ballast_core_logic.h` + `src/ballast_cage.c`）：
  - **实机抓现行**：Xiaomi 15 (`dada`, HyperOS 4.0 `Android 17`, Linux `6.6.118`, `v1 /dev/memcg + v2 freeze` 无 `/proc/<pid>/reclaim`) 实测发现，`apply_v1_soft_cage_for_pkg()` 在无 `/proc/<pid>/reclaim` 时对 `process_madvise` 回退硬编码了 `adj >= 500`，导致落在 `adj=250..499` 的已纳管软笼大户——例如双开 999 GMS（`uid=99910131`, `adj=250`, `com.google.android.gms` `113.8 MB` + `.persistent` `104.5 MB` = **`218.3 MB` Anon / 仅 `5.9 MB` Swap**）——全部跳过；
  - **核心修复**：新增无依赖门控 `is_v1_soft_cage_madvise_adj_ok_core(adj, is_frozen, temp_root)`：永久 Root 放行已纳管 `k_cage_*` 目标至 `adj >= 250`（无损 `MADV_COLD`/`MADV_PAGEOUT`，零冻结零杀进程），临时 Root 仍严守 `adj >= 500` 安全底线。
- **【P0 HyperOS 4.0 `com.xiaomi.aiservice` (`:bert` 115M+158M DMABUF / `:ocr` 110.3M+93M DMABUF) 补齐压榨】**（`src/ballast_proc.c` + `src/ballast_antibloat.c`）：
  - 此前 `is_safe_oem_cold_target()` 仅收编 `com.xiaomi.aicr` / `com.xiaomi.aiasst.service` 而遗漏 `com.xiaomi.aiservice`，导致 `:ocr`（`adj=200`, `110.3 MB` Anon / `1.4 MB` Swap）与 `:bert`（`adj=730`, `114.9 MB` PSS）长期免于无损压榨；现补齐入 `is_safe_oem_cold_target()`、`is_cached_oem_ui_cold_target()`（`:bert`/`:ocr`）及息屏无损换出表，单模块额外压出 ~180 MB。
- **【P0 HyperOS 4.0 `uid=1000` Top-10 三巨头无损瘦身（`251.4 MB` Anon / 仅 `4.7 MB` Swap）】**（`policy/packages.json` + `src/ballast_proc.c` + `src/ballast_antibloat.c`）：
  - 实机 `uid=1000` 共 107 进程合计 `2,405 MB` Anon，新增 **`com.miui.notification`**（`adj=743`, `95.8 MB` Anon，标记 `is_ui_capable_uid1000_pkg` 严避 `adj==0` 通知设置前台）、**`com.xiaomi.trustservice`**（`adj=743`, `81.7 MB` Anon，同步入白名单/护航永不禁用冻结）与 **`com.miui.securitycore`** 主进程（`adj=743`, `73.9 MB` Anon，补全此前仅有 `.remote` 的缺口）进入 `uid1000_oem_64` 与无损冷页瘦身。
- **【P0 HyperOS 4.0 `com.miui.miwallpaper`（`adj=100`, `118.1 MB` Anon）离桌面无损压榨】**（`src/ballast_reclaim.c`）：
  - 对标 ColorOS `com.heytap.colorfulengine`，在息屏或离开桌面且非游戏/相机期执行 `MADV_PAGEOUT`（`80 MB` 触发，保留 `48 MB` 温热地板，回桌面零卡顿，额外释出 ~70 MB）。
- **【P1 `Xiaomi 15 (24129PN74C / dada)` 41 机型认证 + 讯飞/小米安全输入法硬红线补齐 + `zram_tuner` 冲突识别】**：
  - 将 `com.iflytek.inputmethod.miui`（讯飞小米定制版）与 `com.miui.securityinputmethod`（小米安全键盘）全栈补齐至 `is_known_ime_pkg()`、SSOT 保护及 App/WebUI 防变砖红线 `HARD_UNDISABLEABLE`（90 项 100% 对齐）；
  - 全栈护航 `com.xiaomi.hm.health`（Zepp Life 穿戴）与 `li.songe.gkd`（同步写入 `lsp.core_protected` 防 Athena/PEM 误杀）；前台游戏护航新增 `com.rockstargames.gtasa.de`（`rockstargames`）；`conflict_shield_regex` 扩容识别 `zram_tuner`；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **41 款 Xiaomi 15（`24129PN74C` / `dada`，骁龙 8 至尊版 16G · HyperOS 4.0 · Linux `6.6.118` · `v1 /dev/memcg + v2 freeze`）**。

## Fluorine_r1 (versionCode 1059) — 元素 9（氟）大版本里程碑 · 全栈深度自检清零与 3 项边界加固（40 机型认证）
- **【全栈深度自检通过（0 红线违规 · 0 编译器扩展告警 · 100% SSOT/WebUI 一致性）】**：
  - 全仓 11 个 C 翻译单元通过 `-Wall -Wextra -Wshadow -Wundef -Wformat=2` 零告警校验；唯一 `opendir("/proc")`（`src/ballast_proc.c`）、全部 `opendir`/`closedir` 严格配对、全仓 0 CRLF、`ballast_selftest.c` 0 处 `N % 256 == 0` 退码隐患；
  - SSOT 跨集合零禁用冲突（`core_guard`/`default_wl`/`lsp.core_protected` 与 `disable` 交集全空），Java 与 WebUI `HARD_UNDISABLEABLE` 88 项红线 100% 对齐，40 款认证机型零重复型号/代号，DEX 零禁用 Hook（`PowerGroup`/`mPidsSelfLocked`/`AlertDialog`），QQ 群号严格仅存于内部跳转 URI。
- **【P1 修复空闲深缓存巡检（`sweep_idle_cached_user_apps_for_freeze`）Top-4 占槽饿死与日志刷屏】**（`src/ballast_core_logic.h` + `src/ballast_freeze.c`）：
  - 新增无依赖辅助 `is_uid_in_blocked_set_core()` 并在已有进程快照内零额外 syscall 预扫不可冻 UID（任意非 `:push` 进程满足 `!is_adj_safe_to_freeze(adj)`，如主进程在 `adj=800`/`500` 而子 WebView 处于 `adj=940`），同时前置过滤 `is_known_ime_pkg` / `is_dynamic_a11y_or_vpn_pkg` / `swb_freeze_cooldown_active` / `is_uid_net_active_fast`；
  - 彻底杜绝不可冻多进程应用长期霸占每轮 4 席冻结名额并反复刷出 `【活跃服务保护】` 日志，确保 4 席全部精准留给真正可冻的 `adj>=900` 后台大户。
- **【P2 修复 K2 Top-24 `USAGE_GENTLE` / `USAGE_DEEP` 遥测计数虚高】**（`src/ballast_reclaim.c`）：
  - 引入槽位标签 `item_usage_tag[WORKER_MAX_ITEMS]`，待整轮快照扫描完成、Top-24 最终胜出名单确定后再统一累加 `g_rt.usage_gentle` / `g_rt.usage_deep`，消除被 `slot < 0` 拒收或被更大内存进程挤出队列后的重复虚计。
- **【P2 热更新 `dirty_ratio` 原子四节点备份加固】**（`ksu/common.sh`）：
  - `ballast_prepare_daemon_vm()` 改为优先调用 `ballast_save_dirty_vm` 原子备份 `dirty_bytes` / `dirty_ratio` / `dirty_background_bytes` / `dirty_background_ratio` 四兄弟节点（精简内核缺失兄弟节点时安全回退单节点），与 `service.sh` 及 `uninstall.sh` 恢复逻辑 100% 一致。
- **【元素 9 里程碑升级引导】**：版本代号由 `Oxygen` 晋升至 **`Fluorine_r1`（`versionCode=1059`）**，首次打开自动完整过一遍三段式 OOBE 启动动画与 40 机型认证检查。

## Oxygen_r9 (versionCode 1058) — `realme GT8 Pro (RMX5200 / RE6030L1)` 实机满血深配 + K2 Top-24 防高 PID 饿死 + 空闲缓存巡检防 482% CPU 自旋（40 机型认证）
- **【P0 根治 K2 冷热页分级高 PID 饿死（全机型额外回笼 500–800 MB 物理内存）】**（`src/ballast_core_logic.h` + `src/ballast_reclaim.c`）：
  - **实机抓现行**：`realme GT8 Pro (RMX5200)` 运行 `Oxygen_r8` 实测发现，`run_smart_cold_page_pass()` 原按 `/proc` 升序遍历并在 `job.item_cnt < 16` 时提前截断，导致前 16 个低 PID 40–60 MB 小进程占满配额，彻底饿死 PID > 20,000 的 200+ MB 内存大户（如 `quicksearchbox` 224.4M、`mms_service` 185.8M、`mms` 159.4M、`metis` 142.2M、`smartsidebar:ui` 116.1M、`assistantscreen` 115.0M、`leisu.sports` 635.9M）；
  - **核心修复**：将 `WORKER_MAX_ITEMS` 由 `16` 扩容至 **`24`**，并新增无依赖优先槽选择器 `select_k2_top_anon_slot_core()` 扫描全量快照始终保留 **RssAnon 最大的 Top-24 目标**（零额外 syscall，彻底消除高 PID 饿死）。
- **【P0 新增空闲深缓存（`adj>=900`）定期冻结巡检，拦截热更新/静默自启后台 CPU 自旋大户】**（`src/ballast_core_logic.h` + `src/ballast_freeze.c` + `src/ballast_main.c`）：
  - 实机捕获某后台应用 `com.qaxsoddv.oxeyp` 在 `adj=940` 下疯狂占用 **482% CPU（累计 31 分钟）**，因热更新重启守护后未再次切过前台而漏出 `pending_q` 冻结队列；
  - 新增 `is_cached_sweep_freeze_candidate_core()` 与 `sweep_idle_cached_user_apps_for_freeze()`（常驻 Root 专属、非游戏前台、每次最多 4 包、严格要求 `is_user_app_uid` + `adj>=900` + `RssAnon>=40MB` + 存活 `>=60s`，复用完整 `freeze_pkg_procs()` 的 Binder/eBPF 防断流/传感器/`MAX_FROZEN`/白名单/60s 宽限护栏），在 300s 周期巡检与息屏时自动收编预存后台自旋与滞留缓存大户。
- **【P0 ColorOS 17 `com.android.mms:mms_service`（`adj=100`, `185.8 MB` Anon）无损压榨】**（`src/ballast_reclaim.c`）：
  - `run_smart_cold_page_pass()` 新增 `com.android.mms:mms_service` 非游戏/非短信前台无损 `MADV_PAGEOUT`（`64 MB` 触发，保留 `32 MB` 温热地板，零冻结不断短信，单进程压出 ~150 MB）。
- **【P1 修复热更新保留旧配置 2 项真实缺陷（实机捕获）】**（`ksu/customize.sh` + `ksu/common.sh`）：
  - 热更新选择「保留旧配置」时自动回写 `_OLD_ROM_LOCKED` 至 `ksu_mem_opt.rom_locked_pkgs`，彻底修复热更新后 `check.sh` 误报 `[FAIL] com.oppo.ctautoregist 未禁用`；
  - 热更新重启守护前自动只读重扫 `/data/adb/modules/*` 刷新 `ballast_conflict_mods`，使共存调度模块（如 `extreme_gt` / `fgetpriority` / `scene_systemless`）免重启即刻显示在状态面板；
  - `common.sh` `ballast_prepare_daemon_vm()` 补齐 `/proc/sys/vm/vfs_cache_pressure` 与 `/proc/sys/vm/dirty_ratio` 备份，确保免重启热更新即可立即激活漂移自愈。
- **【P0 `realme GT8 Pro (RMX5200 / RE6030L1)` 认证与小布输入法/穿戴桥全栈护航（40 机型认证）】**：
  - 全栈高危补护 ColorOS 17 官方小布输入法 **`com.xiaobu.input`** 进入 SSOT、`is_known_ime_pkg()` 及 App/WebUI 防变砖红线 `HARD_UNDISABLEABLE`；
  - 全栈保护华为/小米穿戴流体云桥接与 ColorOS 扩展：`io.github.maimaiguanfan.watchlink`（WatchLink）、`io.github.miam1ku.mibandoplusbridge`（Miband-OPlusBridge）、`dev.englishchargingisland`、`com.zuyqa.launchermodule`、`io.github.colorprivacyguard`（消除反复冻醒循环）、`io.github.muort521.screenshot`；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **40 款 realme GT8 Pro (`RMX5200` / `RE6030L1`，骁龙 8 Elite Gen 5 16G · ColorOS 17 · Linux 6.12.69 · `zstdn`)**。

## Oxygen_r8 (versionCode 1057) — 根治“压不住/可用物理内存下降”双轨解耦 + 5 份实机报告深度压榨适配（39 机型认证）
- **【P0 根治可用物理内存下降：冻结安全与 UID 软笼/回收安全彻底解耦】**（`src/ballast_core_logic.h` + `src/ballast_proc.c` + `src/ballast_cage.c` + `src/ballast_reclaim.c` + `src/ballast_zram.c`）：
  - **根因定位**：自 `Nitrogen_r6` 起 `uid_inspect_safety()` 将所有 UID 校验统一收紧为 `is_adj_safe_to_freeze(adj)`（仅放行 `700..799` / `>=900`），导致带有常规后台服务的国产应用（`adj=400..699` / `800..899`，如实机捕获的抖音 `430`、网易邮箱 `500`、AI 服务 `500`/`800`）全部跳过 UID 软笼、动态兜底软笼、Tier 2 `memory.reclaim` 与 ColorOS/HyperOS `memory.force_swapout_percent=85` + `force_shrink_file=80`；
  - **双轨修复**：新增 `is_adj_safe_for_uid_reclaim_or_cage_core()`（`adj > 200`）与 `uid_inspect_reclaim_safety()`，将 **冻结路径**（`ballast_freeze.c` / WSS 冻结，维持严格 `700..799`/`>=900` 零 Binder 死锁）与 **无损软笼 / `memory.reclaim` / `force_swapout_percent=85` + `force_shrink_file=80` 路径**（`ballast_cage.c` 4 处 + `ballast_reclaim.c` Tier 2 + `ballast_zram.c` 批量换出）彻底解耦，仍严格拦截 `adj<=200` 前台/可见/感知、`:push`、关键系统、桌面、输入法与传感器护航进程。
- **【P0 恢复高可用物理内存甜点门控（不伤零黑屏与临时 Root 稳定性）】**：
  - **手动一键清理 `drop_caches=3`/`1` 门控**（`src/ballast_core_logic.h` + `ksu/ram_compact.sh`）：由 `<50%` 上调至 **`<65%`**，手动点击在 65% 以内充分释放可回收 PageCache + Slab（`>=65%` 仍保留热码页仅 `drop_caches=2`）；
  - **冻结温热地板与 `inactive_only` 门控**（`compute_freeze_warm_floor_and_mode_core()`）：`MemAvailable < 65%` 且未触发内核真实回填抖动（`ar_bias > -20`）时保持满血全量压缩（8G/12G `16 MB` / 16G `24 MB`），仅真实回填抖动或超充裕 `>=65%` 启用温热地板护甲；
  - **`TRIM_MEMORY_COMPLETE` 门控**（`should_send_complete_trim_core()`）：纯冷门应用（`USAGE_COLD`，常驻 Root 专属）由 `<45%` 放宽至 **`<55%`**；
  - **AMS 缓存池与空进程回收**（`ksu/service.sh` + `BallastPolicy.java`）：由 `16/24/32`（上限 `24/36/48`、15min）收紧至 **`12 / 18 / 24`**（上限 **`18 / 27 / 36`**，`max_empty_time_millis=600000` 10min），快速回笼空壳进程内存。
- **【P0 5 份实机报告深度压榨、防误杀与漂移自愈（新增 4 款认证 -> 39 机型认证）】**：
  - **一加 12 (`PJD110` / `OP5929L1`，ColorOS 17 16G)**：新增非游戏/非桌面期 `com.coloros.smartsidebar:edgepanel`（`adj=100`, **`173.6 MB`** Anon / 0 Swap -> 保留 `32 MB` 地板，无损压出 ~140 MB）；将 `com.android.settings` / `com.android.settings:*`（`91.2 MB`）与 `com.oplus.notificationmanager`（`72.4 MB`）纳入 `adj>=700` 无损冷页瘦身；前台游戏护航新增 `com.dogbytegames.otrnext`、`com.rusergames.overpeak`。
  - **REDMI K100 Pro Max (`M098FE` / `songyuan`，HyperOS 4.0 `OS4.0.9.0` 复测深化)**：全栈高危补护 HyperOS 4.0 官方小米输入法 **`com.xiaomi.type`**（`default_ime`, `94.1 MB`）进入 `packages.json`、`is_known_ime_pkg()` 及 App/WebUI 防变砖红线 `HARD_UNDISABLEABLE`；新增 `com.xiaomi.aicr:coreService`（`adj=100`, `62.9 MB` -> `24 MB` 地板）与 `com.miui.wmsvc`（`uid=1000`, `57.5 MB` -> `uid1000_oem_64`）；`ksu/check.sh` 识别 HyperOS 滑动动态水位 `persist.miui.slide.wmark=70` 消除误报 FAIL。
  - **realme Neo8 (`RMX8899` / `RE6402L1`，ColorOS 17 16G SM8845 Linux 6.12)**：正式认证（原厂关 MGLRU 安全适配 + 支付宝沙箱子进程与设置后台瘦身），前台游戏护航新增 `com.mudgames.dirtontires`。
  - **OPPO Find X8s (`PKT110` / `OP5DCBL1`，ColorOS 17 16G MT6991 `dsh-rootd`)**：`src/ballast_sysfs.c` `guard_vm_drift()` 新增 `vfs_cache_pressure=100` 与 `dirty_ratio=15` 主动防漂移锁定自愈（彻底消除 `c17_performance` 篡改导致的 `check.sh` 2 项 FAIL）；`com.heytap.health` 主进程纳入 `adj>=700` 无损瘦身（严守精确匹配不伤 `:transport`）；前台护航新增腾讯先锋云游戏 `com.tencent.gamematrix.ngr`。
  - **Redmi K50 至尊版 (`22081212C` / `diting`，MIUI 14 Android 13 12G SM8475)**：`com.mi.health` 主进程纳入 `adj>=700` 深度缓存无损瘦身（严守精确匹配不伤 `:device`）；全栈保护穿戴表盘 `tech.pingx.watchface`；前台护航新增 `com.gnsbt.Shgame.bilibili`。

## Oxygen_r7 (versionCode 1056) — `realme GT7 (RMX6688 / RE602AL1)` 深度适配 + ZRAM 压缩算法锁定 5 层根因闭环修复（35 机型认证）
- **【P0 根治“ZRAM 压缩算法锁定不生效、自动切换回其他算法”全链路 5 层闭环】**：
  - **1. 双配置先行持久化**（`ksu/switch_zram_alg.sh`）：将 `sync_conf_zram_alg "$REQ_ALG"` 提前至 `calc_headroom_ok` / `swapoff` / `reset` 之前执行，并同步写入 `ksu_mem_opt.conf` 与 `/data/system/ballast/lsp.conf`（通过 `ballast_daemon lsp-set ZRAM_ALG`），彻底根治因内存余量不足熔断（`deferred_low_mem`）或设备忙失败时日志提示“已保存配置”却实际未落盘，以及 `lsp.conf` 残留 `ZRAM_ALG=auto` 重启/重载时反覆写用户锁定的缺陷；非 `mtk_zram` 硬件锁场景下不再因瞬态核锁抹除用户意图。
  - **2. Sysfs `comp_algorithm` 权限锁 + 20s 异步漂移自愈**（`ksu/service.sh` + `ksu/switch_zram_alg.sh` + `ksu/uninstall.sh`）：用户显式锁定非 `auto` 算法且开启冲突屏蔽时自动 `chmod 0444 /sys/block/zram0/comp_algorithm` 拦截外部性能模块/厂商服务偷改（写入前与卸载时自动恢复 `0644`）；开机 20s 异步复查补齐 `comp_algorithm` 漂移检测，即便外部模块（如 `extreme_gt_ab`）或 ColorOS `osense.compress` 保持 `disksize` 不变仅篡改压缩算法也能即时拉起安全热切自愈。
  - **3. Pure-C 守护运行态主动防漂移自愈锁**（`src/ballast_core_logic.h` + `src/ballast_sysfs.c` + `src/ballast_main.c`）：新增 `should_heal_zram_alg_drift_core()` 与 `guard_zram_alg_drift()`，每 60s 巡检用户显式锁定的非 `auto` 算法，运行中若被外部篡改且无前台护航/临时 Root/硬件锁/核锁/切换锁冲突，按 180s 冷却与单算法最多 3 次上限自动异步热切自愈并计入 `VM_REPAIRS`。
  - **4. 升级跨文件保留 App 锁定算法**（`ksu/customize.sh`）：升级读旧配置时同步读取 `/data/system/ballast/lsp.conf` 中的 `ZRAM_ALG=`，避免 App 内锁定的算法在刷入更新包后丢失回退为 `auto`。
  - **5. App 遥测双向同步防反覆写**（`apk/src/com/ballast/lsp/MainActivity.java`）：即使 `ksuOverridesModified=true`，在非 App 主动热切 8s 窗口外检测到守护 `ZRAM_ALG_CONF` 发生外部变更（WebUI/CLI 锁定）时自动同步至本地 `conf.zramAlg` 并持久化，杜绝后续操作其他开关时反把外部锁定冲回 `auto`。
- **【P0 `realme GT7 (RMX6688 / RE602AL1)` 深度适配与 ColorOS 17 `adj=100` 172M+ 无损压榨（35 机型认证）】**：
  - `src/ballast_reclaim.c`：`run_smart_cold_page_pass()` 在非游戏期新增 3 项 ColorOS 17 `adj=100` 无损 `MADV_PAGEOUT` 压榨目标（零冻结零查杀，保留温热地板）：`com.oplus.pantanal.ums`（`106.9 MB` Anon / 0 Swap -> 保留 `32 MB` 地板，流体云交互零影响）、`com.heytap.accessory`（`85.1 MB` Anon / 0 Swap -> 保留 `28 MB` 地板，手表耳机蓝牙不断联）、`com.oplus.midas`（`uid=1000`, `64.5 MB` Anon / 0 Swap -> 保留 `24 MB` 地板），单机额外无损压出 **~172 MB RssAnon**；
  - `policy/packages.json`：全栈核心保护新增 `com.android.rm.globalgames.overlay`（realme 游戏助手覆层）；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **35 款 realme GT7 (`RMX6688` / `RE602AL1`，天玑 9400+ 12G · ColorOS 17 · Linux 6.6.118 · zstdn 4.41x)**。

## Oxygen_r6 (versionCode 1055) — 全链路深度自检 18 项 P0–P2 核心缺陷修复与安全加固（34 机型认证）
- **【P0 级安全/防漏冻/数据一致性缺陷修复 (4 项)】**：
  - **禁用名单恢复启用追踪修复**（`BridgeClient.java` + `ksu/webroot/app.js`）：改用 `awk -v p="$p" '$0 != p'` 替代 `grep -Fvx && mv`，彻底修复取消禁用**最后一个**应用时 `grep` 返回 1 导致记录残留及 `.tmp` 泄漏的问题；针对 `system_server` 属主的 `/data/system/ballast/user_disabled` 改用根安全临时文件 + `cat > "$UD"` 原地覆写，杜绝 root `mv` 篡改属主/SELinux 上下文导致后续零 Root 写入失败。
  - **ColorOS/HyperOS 批量换出 `clean_bg_uid` 与双开前台安全门控**（`src/ballast_zram.c` + `ksu/ram_compact.sh`）：`ram_zram_writeback()` 严格要求 `should_allow_uid_force_swapout_core(clean_bg_uid, ...)` 后才允许写整组 `memory.force_swapout_percent=85`，含 `:push`/`:MSF` 或活跃 `adj<=200` 进程的混合 UID 自动回落至精准逐 PID 回收（绝不伤推送与前台双开）；同步接入 `should_skip_uid_in_bulk_swapout_core()` 按 `app_id` 保护双开桌面/输入法并独立判定双开 UID 前台态（同时保留分身幽灵 SystemUI 可压榨）；Shell 兜底与 `ram_deep_idle` 同步对齐两段式 memcg 探测与 `_uid_cgroup_safe` 门控。
  - **防 `MAX_FROZEN` 溢出永久漏冻**（`src/ballast_freeze.c`）：在调用 `set_freeze_pid()` / `set_freeze_uid_cg()` 前强制检查 `can_record_frozen_entry_core(g_rt.frozen_cnt, MAX_FROZEN)`，彻底杜绝冻结表满后内核已冻结却未入账导致切回无法解冻。
- **【P1 级跨层可靠性、16KB 页对齐与多根 Cgroup 缺陷修复 (9 项)】**：
  - `SettingsBridgeServer.java`：拆分 `DISABLED_USER` 与 `DISABLED` 为独立 `try/catch` 防止 `SecurityException` 吞掉兜底；引入 `sUserDisabledLock` + 内存缓存消除并发快速调用覆盖丢记录；新增 `BallastPolicy.parsePkgSetUnlimited()`（上限 512）突破原先 64 包截断。
  - `src/ballast_zram.c`：移除 `u1_dirs[]` 首命中 `break;` 并引入 `seen_u1_pids[256]` 去重，修复 Android 16/17 & HyperOS 4.0 分裂 `/system/uid_1000` + `/apps/uid_1000` 拓扑下漏扫 `/apps/uid_1000` 的问题。
  - `SystemGuardHooks.java`：广播与 `bindServiceLocked` 4 处 Hook 先调用 2ns 节流的 `scheduleFrozenCacheRefreshIfNeeded()` 再判断 `sCachedFrozenPkgs.isEmpty()`，修复用户关闭广播过滤/防互拉后冻结态缓存饿死漏唤醒的问题。
  - `src/ballast_proc.c`：`collect_uid_pids_fast()` 补齐 `/sys/fs/cgroup/system` 目录；`uid_inspect_safety()` 为分身 UID (`>=100000`) 放行主用户前台误拦，闭环多开独立治理。
  - `src/ballast_reclaim.c`：`/proc/<pid>/maps` 兜底 `process_madvise` 截断长度改为 `align_madvise_cap_len_16k_core()` 严格 16KB 对齐，消除 16KB 页大小内核 `EINVAL`。
  - `src/ballast_antibloat.c`：`sysui_pid` 探测增加 `e->uid_ok && e->uid < 100000`，避免双开幽灵 SystemUI 劫持主 SystemUI `MADV_COLD` 老化目标。
  - `ksu/ballast_probe.sh`：修正桥接状态路径为 `/data/system/ballast/lsp_status`（优先于 `lsp_status.prop` 兜底）。
  - `src/ballast_main.c` + `src/ballast_freeze.c` + `ksu/tombstone_daemon.sh`：180s `bg_deny` 巡检补齐传感器护航与 30s 支付/IM 刚切后台宽限，Shell 兜底 `kill_if_bg` 改为逐 PID 跳过 `:push`/`:MSF`（移除 `am force-stop`）。
- **【P2 级策略对齐、低内存泄压阀与 UI/日志卫生修复 (5 项)】**：
  - `ksu/webroot/app.js`：`HARD_UNDISABLEABLE` 防变砖红线与 `BallastPolicy.java` 全部 66 项系统/权限/输入法 + 全部桌面 100% 对齐并纳入离线自动化校验。
  - `OemKillGuardHooks.java` + `BallastPolicy.java`：Athena 守护启动从持久文件回灌计数防重启归零，并新增 `shouldBlockColorOsAthenaKill()` 低内存紧急放行阀（非核心 `<20%`、核心 `<10%` 放行）。
  - `MainDialogsController.java` + `MainActivity.java`：禁用角标计数补齐 `MATCH_ALL` 兜底并在 `onResume()` 自动刷新，外部修改即时同步。
  - `src/ballast_proc.c`：`is_safe_oem_cold_target()` 改用 `proc_belongs_to_pkg()` 精确包/子进程边界匹配（补齐 `com.miui.securitycenter.remote`，消除 `com.oplus.sau`/`com.hihonor.id` 前缀误命中）并清理旧版日志代号。

## Oxygen_r5 (versionCode 1054) — `OPPO Find X9 Ultra (PMA120 / OP61BDL1)` 深度适配 + ColorOS 17 `metis` / `GoogleSearch` / `sau` / 健康守护 500M+ 无损压榨（34 机型认证）
- **【P0 ColorOS 17 `adj=100` / `adj=201` 530M+ 深度无损压榨】**（`OPPO Find X9 Ultra` SM8850 Linux 6.12 实机第 6.2/6.3 节捕获）：
  - `src/ballast_reclaim.c`：`run_smart_cold_page_pass()` 新增非游戏期无损 `MADV_PAGEOUT` 收编 `com.oplus.metis`（`adj=100`, **`205.4 MB`** Anon，保留 `48 MB` 地板，释放 ~157 MB）、`com.google.android.googlequicksearchbox:search`（`adj=100`, **`125.0 MB`** Anon，搜索前台自动跳过，保留 `32 MB` 地板，释放 ~93 MB）及 `com.oplus.sau`（`uid=1000`, `adj=100`, **`97.4 MB`** Anon，保留 `24 MB` 地板，释放 ~73 MB）；
  - `src/ballast_proc.c`：`is_safe_oem_cold_target()` 新增 `com.heytap.health:SportDaemonService`（穿戴设备常驻 `adj=201`, **`110.3 MB`** Anon，无损压实冷页但不冻结不断联）及 `com.oplus.sau`。
- **【P1 跨境钱包 / ColorOS 插件 / 音游零抖护航 + 34 机型认证】**：
  - `policy/packages.json`：新增保护 `com.google.android.apps.walletnfcrel`（Google Wallet NFC）、`hk.alipay.wallet`（AlipayHK）、`io.github.coloros.sidebarhold` 与 `io.github.uchihastesla.breenocallvoice`；
  - `src/ballast_main.c` + `BallastPolicy.java`：新增 `com.PigeonGames.Phigros`（Phigros）、`game.taptap.TeamPhigrim.Phigrim`（Phigrim）音游与 `com.tencent.ngame.chty` 进入前台零卡顿护航；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **34 款 OPPO Find X9 Ultra (`PMA120` / `OP61BDL1`，骁龙 8 Elite Gen 5 16G · Linux 6.12 · zstdn 3.98x)**。

## Oxygen_r4 (versionCode 1053) — `OPPO Find X8s+ (PLB110 / OP5DCDL1)` & `iQOO Neo 11 (V2520A / PD2520)` 深度压榨与双开幽灵 SystemUI (200M) 根治（33 机型认证）
- **【P0 根治 ColorOS 双开/多开 998/999 幽灵 `com.android.systemui` 200M 泄漏】**（`OPPO Find X8s+` 实机捕获 `uid_99910222` 102.5M + `uid_99810222` 97.6M，`adj=915`）：
  - `src/ballast_core_logic.h` + `src/ballast_reclaim.c`：新增纯 C 策略 `compute_clone_cached_systemui_reclaim_bytes_core()`，严格限定 `uid >= 100000`（仅分身用户，绝不触碰主用户 0）且 `adj >= 700` 深度缓存态执行无损 `MADV_PAGEOUT`（保留 24MB 温热地板、零冻结零查杀），双开场景直接无损压出 **~152 MB RssAnon**。
- **【P0 ColorOS 17 `colorfulengine` (127M) & 流量推送 + OriginOS 6 `250M+` 深度冷页压榨】**：
  - `src/ballast_reclaim.c`：非桌面、非游戏/相机期间新增收编 `com.heytap.colorfulengine`（`adj=100`, `127.1 MB` Anon，保留 48MB 温热地板）与 `com.vivo.nightpearl`（`adj=100`, `68.7 MB` Anon，保留 28MB 温热地板）；
  - `src/ballast_proc.c`：`is_safe_oem_cold_target()` 补入 `com.oplus.trafficmonitor`（`56.4 MB`）、`com.vivo.abe`（`85.9 MB`）、`com.vivo.pie`（`71.0 MB`）、`com.vivo.nightpearl`；`is_cached_oem_ui_cold_target()` 补入 `com.vivo.wallet`（`adj=999`, `95.5 MB` Anon）与 `com.vivo.weather`（`adj=999`, `60.9 MB` Anon），仅深度缓存期无损 `MADV_PAGEOUT`、零冻结零查杀、NFC 刷卡零延迟。
- **【P1 第三方 AOD & UE5 游戏护航 + 33 机型认证】**：
  - `policy/packages.json`：新增保护 OriginOS 第三方息屏显示 `com.qihang.aod` & `com.qihang.aod.vivobridge`；
  - `src/ballast_main.c` + `BallastPolicy.java`：新增保护 `com.elementagames.silverpalace.google`（白银之城 UE5）前台零卡顿护航；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **32 款 OPPO Find X8s+ (`PLB110` / `OP5DCDL1`)** 与第 **33 款 iQOO Neo 11 (`V2520A` / `PD2520`)**。

## Oxygen_r3 (versionCode 1052) — `一加 Turbo 6 (PLU110 / OP60F0L1)` 深度适配 + ColorOS 17 负一屏 `iflows_main` 与钱包深度缓存无损压榨（31 机型认证）
- **【P0 ColorOS 17 负一屏子进程 `iflows_main` (`adj=100`, 77.4 MB Anon) 无损冷页瘦身】**（`一加 Turbo 6` 实机第 6.2 节捕获）：
  - `src/ballast_reclaim.c`：`run_smart_cold_page_pass()` 在 `com.coloros.assistantscreen` 基础上新增 `com.coloros.assistantscreen:iflows_main`（非桌面、非游戏/相机前台时 `>=48MB` 触发无损 `MADV_PAGEOUT`，保留 `28MB` 温热地板，单进程无损释放 ~49 MB RssAnon）。
- **【P1 欢太钱包 (`com.finshell.wallet`) 深度缓存无损冷页回收】**：
  - `src/ballast_proc.c`：`is_cached_oem_ui_cold_target()` 新增 `com.finshell.wallet`（`adj=800`, `54.9 MB` Anon），仅在 `adj >= 700` 深度缓存态执行无损 `MADV_PAGEOUT`，绝不冻结/不查杀/不触碰 NFC 活跃刷卡 (`adj <= 200`)。
- **【P1 游戏/模拟器前台零卡顿护航 + 31 机型认证】**：
  - `src/ballast_main.c` + `BallastPolicy.java`：新增保护 `com.hottagames.yh.laohu`（异环 UE5）与 `com.xiaoji.egggame`（盖世游戏）进入前台零卡顿护航（`k_fg_guard_pkgs` / `GAME_OR_CAMERA_TOKENS`）；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **31 款一加 Turbo 6 (`PLU110` / `OP60F0L1`，骁龙 8s Gen 4 16G 165Hz · ColorOS 17 · 可用 63%)**。

## Oxygen_r2 (versionCode 1051) — `Redmi K70E (2311DRK48C / duchamp)` 深度适配 + HyperOS 4.0 小爱子进程/商店守护/相册 250M+ 无损瘦身（30 机型认证）
- **【P0 HyperOS 3/4 深度缓存子进程 250M+ 无损冷页瘦身】**（`Redmi K70E` 实机第 6.2 节捕获）：
  - `src/ballast_proc.c`：`is_cached_oem_ui_cold_target()` 将精确 `strcmp("com.miui.voiceassist")` 扩展覆盖 `com.miui.voiceassist:*` 全子进程，新增无损 `MADV_PAGEOUT` 收编 `com.miui.voiceassist:provider`（`adj=905`，`73.8 MB` Anon）、`com.miui.voiceassist:voice_trigger`（`adj=905`，`68.7 MB` Anon）、`com.xiaomi.market:guard`（`adj=905`，`59.5 MB` Anon）、`com.miui.mediaeditor`（`adj=905`，`47.7 MB` Anon）及 `com.miui.gallery`（对齐 ColorOS 相册），**仅在 `adj >= 700` 深度缓存态触发、零冻结零查杀、绝不干扰活跃语音唤醒与相册前台**，单机额外无损释放 **250–300 MB RssAnon**。
- **【P0 豆包输入法全链路护航 + 防误禁红线补全】**：
  - `policy/packages.json` + `src/ballast_proc.c` + `BallastPolicy.java` + `ksu/webroot/app.js`：将 `com.bytedance.android.doubaoime`（豆包输入法）补齐至 `java_policy.core_protected`、C 守护 `is_known_ime_pkg()` 及 App/WebUI 禁用名单防变砖红线 `HARD_UNDISABLEABLE_PKGS`（同时同步 `com.oplus.android.launcher.overlay.tablet` 至 WebUI 红线），彻底避免误冻、误杀或误禁默认输入法。
- **【P1 `HyperOptimize_Tatsh` 冲突共存自愈 + `com.neko.aodfull` 护航 + 30 机型认证】**：
  - `policy/packages.json` + `ksu/service.sh` + `ksu/start_temp_root.sh`：`coexist_perf_regex` 新增 `hyperoptimize`，自动识别 `HyperOptimize_Tatsh` 并上锁 VM 参数（拦截 `watermark_scale_factor` 漂移至 50）；
  - `policy/packages.json`：新增保护第三方息屏显示增强 `com.neko.aodfull`；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **30 款 Redmi K70E (`2311DRK48C` / `duchamp`，天玑 8300-Ultra 12G · HyperOS 4.0 · v1/v2 混合拓扑)**。

## Oxygen_r1 (versionCode 1050) — Oxygen 大版本首发 · `OPPO Pad 3 (OPD2405 / OP6159L1)` 深度适配 + 144Hz/2.8K 平板 OOBE 99% CPU 根修（29 机型认证）
- **【P0 根修：彻底消除高刷大屏/平板 OOBE 引导页 99% CPU 与 130MB dmabuf 后台空转重绘】**（`OPPO Pad 3` 2800×2000 144Hz 实机诊断捕获）：
  - `MainActivity.java`：在 `showOnboardingPortal()` 与 `onResume()` 中，当不透明三段式 OOBE 引导页覆盖全屏时强制暂停底层 `seasonalView.stop()`，待点击进入主界面 (`onPortalTriggered` / `onFlowFinished`) 再无缝恢复，消除被遮挡时 `com.ballast.lsp` 满核空转并牵连 `surfaceflinger` (37%) / `composer` (22%) 飙高的问题；
  - `SeasonalOverlayView.java`：限帧跳过时改用 `Choreographer.postFrameCallbackDelayed(this, waitMs)` 替代每帧空唤醒（144Hz 下 UI 线程唤醒频次直降 4 倍），并将大屏粒子上限由 `34/28` 收敛至 `26/22`，兼顾视觉通透与零热耗。
- **【P1 `OPPO Pad 3 (OPD2405 / OP6159L1)` 深度适配与平板/串流护航（29 机型认证）】**：
  - `policy/packages.json` + `BallastPolicy.java`：新增保护 ColorOS 17 平板桌面覆层 `com.oplus.android.launcher.overlay.tablet`（同步纳入 `core_procs`、核心保护与禁用名单防变砖红线）及低延迟串流 `com.limelight.qiin`（Moonlight-Qiin）；
  - `src/ballast_main.c` + `BallastPolicy.java`：将 `com.limelight.qiin` 与 `com.neowizgames.game.browndust2` 纳入前台零卡顿护航（`k_fg_guard_pkgs` / `GAME_OR_CAMERA_TOKENS`），并将 `com.limelight.qiin` 加入实时免打扰白名单（`k_realtime_exempt_pkgs`），保障 144Hz 串流零掉帧；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **29 款 OPPO Pad 3 (`OPD2405` / `OP6159L1`，天玑 8350 8G · zstdn 5.05x 高压缩 · 可用 57%)**。
- **【P2 诊断脚本兼容性修复】**：
  - `ksu/ballast_probe.sh`：采集第三方模块 `module.prop` 版本号时自动 `tr -d '\r'` 清洗 Windows 回车符，杜绝报告内模块列表出现孤立 `\r` 折行污染。
- **【Oxygen 大版本里程碑继承】**：完整集成 `Nitrogen` 全系列能力——含可视化「应用禁用名单 (`pm disable / enable`)」、App 零 Root 桥接 + WebUI + 卸载全还原、激进冷页无损压榨、双开/多开 998/999 分身治理、临时 Root 软重启护航与在线更新 (`updateJson`)。

## Nitrogen_r25 (versionCode 1049) — 新增全链路「应用禁用名单」（`pm disable / enable` · 零 Root 桥接 + WebUI + 卸载自动恢复）
- **【控制面板 App 可视化「应用禁用名单」（零 Root LSPosed 桥接优先 + Root `su` 兜底）】**：
  - `MainActivity.java` + `MainDialogsController.java`：「禁用名单与系统维护」新增 **「应用禁用名单」** 入口，实时展示当前已禁用应用计数；点击打开液态玻璃多选面板，**当前已禁用应用自动置顶高亮并默认勾选**，支持中英文/包名实时搜索与系统应用切换——**勾选即刻执行 `pm disable` 彻底停用并隐藏桌面图标，取消勾选即刻 `pm enable` 恢复启用**；
  - `SettingsBridgeServer.java` + `BridgeClient.java`：新增 `ACT_SET_APP_DISABLED` 零 Root `system_server` 桥接（严格鉴权仅限 `com.ballast.lsp` 调用），直接通过 `PackageManager.setApplicationEnabledSetting()` 毫秒级无感执行并校验真实启用态，未激活 LSPosed 时自动降级 Root `su` 执行 `pm disable-user --user 0` / `pm enable` 并实时反馈受系统保护不可禁用项。
- **【铁律防变砖红线 + 卸载 100% 自动恢复】**：
  - `BallastPolicy.java`：新增 `isHardUndisableable()` 与 `diffDisableList()`，自动过滤并硬拦截系统核心 (`android`/`systemui`/`phone`/`settings`/权限与安装器)、所有桌面 Launcher、全部输入法、微信、Ballast 自身与所有 Root/LSPosed 管理器，彻底杜绝误禁变砖；
  - `ksu/uninstall.sh`：卸载（含早启动延迟 `service.d` 恢复）前自动将零 Root 桥接记录 `/data/system/ballast/user_disabled` 合并入 `ballast_disabled_by_me`，卸载模块时一键 `pm enable` 还原全部由 Ballast 禁用的应用。
- **【KernelSU WebUI 同步支持】**：
  - `ksu/webroot/index.html` + `style.css` + `app.js`：新增 **「应用禁用名单」** 卡片，实时拉取已禁用应用列表并支持一键 **「取消禁用」**，以及输入包名一键 **「立即禁用 (`pm disable`)」**（内置同名防变砖红线与 `ballast_disabled_by_me` 同步）。

## Nitrogen_r24 (versionCode 1048) — 3 项 P0 根修 + `REDMI K100 Pro Max` / `Xiaomi 14 Ultra` / `OPPO Find N5` 深度压榨（28 机型认证）
- **【P0 根修 #1：修复 `Nitrogen_r19..r23` 全机型 `check.sh` 自检误报 `rc=151` + 构建期静态防线】**：
  - `src/ballast_selftest.c`：移除 L1834 误写的 `!is_core_proc_name("com.kaixin.ksu")`（所有 Root 管理器位于 `k_default_whitelist` 而非 `k_core_procs`，此前导致 `return 1175` 截断为 `rc=151`），保留 `!is_whitelisted_pkg("com.kaixin.ksu")`；
  - `tools/build_all_nitrogen_r24.py`：新增构建期静态交叉校验，自动验证 `ballast_selftest.c` 中每一条 `is_core_proc_name` / `is_whitelisted_pkg` / `is_transient_overlay` 正向断言均真实存在于 `policy/packages.json`，彻底杜绝同类误报上线。
- **【P0 根修 #2：修复 `ballast_probe.sh` `settings list global` 触发 `Argument list too long`】**：
  - `ksu/ballast_probe.sh` & `ksu/system/bin/ballast_probe`：重构 `_settings_list()` 改为流式临时文件输出（移除 `printf '%s\n' "$_sl"` 避免超 128KB 爆 `ARG_MAX`），并对匹配行执行 `awk '{print substr($0, 1, 240)}'` 截断防止超长 JSON 污染报告。
- **【P0 根修 #3：修复多开/双开（998/999）GMS 等分身软笼逃逸（`OPPO Find N5` 实机捕获）】**：
  - `src/ballast_core_logic.h` + `src/ballast_cage.c`：新增 `should_use_clone_uid_activity_only_core(uid)`（`uid >= 100000`），分身 UID 仅按自身 UID cgroup 判定前台活跃态，不再因主用户 0 GMS 常驻 `adj=100` 而将空闲分身 `uid_99810114`/`uid_99910114`（`adj=955/965`，合计 `223MB RssAnon`）永久放行 `max`；并在 `apply_system_mem_cages()` 中直接展开多开克隆 UID，彻底消除共享 UID 查表漏网。
- **【HyperOS 3/4 (`songyuan` / `aurora`) & ColorOS 17 (`OP5DC1L1`) 深度压榨与护航（28 机型认证）】**：
  - `src/ballast_reclaim.c`：`run_smart_cold_page_pass()` 新增 HyperOS 4.0 非游戏 `adj=100` 无损冷页压实目标：`com.miui.securitycenter:ui`（`140.0MB`、`>=80MB` 触发保留 `48MB` 地板，手机管家前台自动跳过）、`com.google.android.googlequicksearchbox:interactor`（`122.8MB`，保留 `32MB`）、`com.xiaomi.aicr:cognitionService`（`109.8MB`，保留 `32MB`）；
  - `src/ballast_proc.c`：`is_safe_oem_cold_target()` 补入 `com.milink.service`（`267.6MB`）与 `com.xiaomi.misettings`（`257.5MB`）；`is_cached_oem_ui_cold_target()` 补入 `com.xiaomi.market`、`com.miui.voiceassist`（`128.3MB`）与 `com.google.android.gms`（仅在 `adj>=700` 深度缓存期无损 `MADV_PAGEOUT`，绝不触碰主用户 `adj=100` GMS）；`is_known_ime_pkg()` 补入 `com.qianwen.ime`；
  - `policy/packages.json` + `ksu/service.sh` + `ksu/start_temp_root.sh`：新增 `bose[_-]?lowpower` 共存调度识别；新增保护 `me.yuki.fina`（FinaSU）、`com.qianwen.ime`（千问输入法）、`io.wallpaperengine.weclient`（Wallpaper Engine）、`com.custom.foldkit`（Find N5 折叠屏助手）、`com.samsung.android.app.watchmanager`、`com.samsung.accessory.zenithmgr` 与 `com.oasisfeng.island`；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **26 款 REDMI K100 Pro Max (`M098FE` / `songyuan`)**、第 **27 款 Xiaomi 14 Ultra (`24031PN0DC` / `aurora`)** 与第 **28 款 OPPO Find N5 (`PKH110` / `OP5DC1L1`)**。

## Nitrogen_r23 (versionCode 1047) — `一加 Ace 7 Pro (PMS110 / OP64F1L1)` 深度适配 + 临时 Root 深度缓存 OEM 无损压榨（25 机型认证）
- **【`一加 Ace 7 Pro` (`PMS110` / `OP64F1L1` · SM8850 骁龙 8 Elite Gen 5 16G · ColorOS 17.0.2 · Linux 6.12.69) 深度压榨与 25 机型认证】**：
  - `src/ballast_reclaim.c`：`run_smart_cold_page_pass()` 新增 ColorOS 17 侧边栏 UI `com.coloros.smartsidebar:ui`（实测 `adj=100`、`112.1MB RssAnon` / `31.7MB VmSwap`）非桌面/非游戏无损 `MADV_PAGEOUT`（`>=64MB` 触发、保留 `32MB` 温热地板，侧边栏呼出零卡顿、绝不冻结或强杀）；
  - `src/ballast_proc.c`：`is_cached_oem_ui_cold_target()` 补入 `system:ui`（`uid=1000`、`adj=945`、`51.7MB RssAnon`，仅在 `adj>=700` 深度缓存期无损压实）；
  - `policy/packages.json`：`coloros.protected` 新增 `dev.dsh.coloros.gamerefresh`（高刷模块伴生 App 保护）；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **25 款 一加 Ace 7 Pro (`PMS110` / `OP64F1L1` · ColorOS 17 · SM8850 16G)**。
- **【临时 Root 零风险深度缓存 OEM 瘦身 + 共存模块同步 + `--zram` 余量放行】**：
  - `src/ballast_core_logic.h` + `src/ballast_cage.c`：新增 `is_temp_root_safe_cached_oem_reclaim_core()`，允许临时 Root 在亮屏 + 低温 (`thermal<2`) + 非游戏 + 非抖动下，对**严格深度缓存（`adj>=700`、`RssAnon>=40MB`）**的安全 OEM 进程（如本机 `com.coloros.phonemanager` `76.8MB`、`com.oplus.securitypermission` `56.4MB`、`system:ui` `51.7MB`、`com.android.settings` `40.8MB`）执行温和 `64MB` 步进无损 `MADV_PAGEOUT`（单轮上限 6 个，0 冻结、0 `uid=1000` 软笼）；
  - `ksu/start_temp_root.sh`：新增只读扫描共存/冲突模块写入 `ballast_conflict_mods`（修复本机 `c17_performance` 共存时 `CONFLICT_MODS=` 空白），并将 `--zram` 安全门控扩展支持 `MemAvailable > SwapUsed + 2.5GB` 余量判断（默认无 `--zram` 仍 100% 不碰 ZRAM）。

## Nitrogen_r22 (versionCode 1046) — 激进压榨回归（零临时 Root 退化）+ 活跃后台服务无损换出 + 冲突检测全同步
- **【P0 补回不可冻后台服务（`adj=400..699` / `800..899`）无损冷页压实（常驻 + 临时 Root 双受益）】**：
  - `src/ballast_core_logic.h` + `src/ballast_freeze.c`：新增 `is_adj_safe_to_bg_reclaim_only(adj)`（严格要求全包无 `adj < 400` 前台/可见/可感知/备份进程）；当应用仅因含 `adj=400..699`（含 ColorOS `adj=430..435` 保活进程、`SERVICE_ADJ=500`）或 `800..899`（`SERVICE_B_ADJ`）而免冻结时，**继续坚持不冻结（零 Binder/Service 卡死风险）**，但不再直接跳过回收，而是立即执行无损冷匿名页换出（保留 `>=24MB` 温热地板，临时 Root 下严格遵循亮屏+低温+防抖+免冻结红线）。
- **【P0 回归激进冻结与长冻 WSS 深压（仅在真实高回填 `ar_bias <= -20` 或极高余量时启动柔化护甲）】**：
  - `src/ballast_core_logic.h` + `src/ballast_reclaim.c`：冻结温热地板改为 `16MB`（8G/12G）/ `24MB`（16G），将 `inactive_only` 余量触发门槛由 `40%` 抬高至 `55%`（12G）/ `58%`（16G）（真遇回填抖动 `ar_bias <= -20` 且 `>=30%` 仍瞬时启动 `24/36/48MB` 防黑屏护甲）；
  - 长冻 WSS（`rounds >= 1`，静置约 5 分钟以上）在非抖动期（`ar_bias > -20`）自动突破 `inactive_only` 限制，深度压实 `inactive_anon + active_anon` 至紧地板（`wss_mode == 2` 同步对齐）。
- **【P1 手动一键清理、冷门应用 GPU 瘦身与 8G PSI 救场提速】**：
  - `src/ballast_core_logic.h` + `src/ballast_zram.c` + `src/ballast_cli.c` + `ksu/ram_compact.sh`：手动一键清理（`broom`/`both`）`drop_caches=3` / 尾段 `drop_caches=1` 门槛由 `<30%` 放宽至 `<50%`（仅在 `>=50%` 极充裕余量时转 `drop_caches=2` 保热 `.dex/.so`）；临时 Root 仍严格跳过 `compact_memory=1`；
  - `should_send_complete_trim_core()` 对纯冷门应用（`USAGE_COLD`，常驻 Root 专属）的 `TRIM_MEMORY_COMPLETE` 门控由 `<30%` 放宽至 `<45%`；
  - 8G 档全局 PSI 救场参数由 `30s/<24%`（perf）/ `45s/<20%`（lowpower）收紧至 `20s/<28%` / `35s/<24%`，抖动期退让降至 `45s`、应急强收红线抬升至 `<15%`。
- **【P1 对照 `Carbon_r6` 审查发现的 3 处同步细节全部补齐】**：
  - `ksu/service.sh`：第三方冲突墓碑扫描循环补齐 `nep.timeline.freezer`，兜底 `_re_shield` / `_re_coexist` 正则与 `policy/packages.json` 完全对齐；
  - `ksu/uninstall.sh`：主脚本与延迟卸载恢复脚本 `PATH` 均补齐 `:/data/adb/.rs_bin`（对齐 ModulesToolbox）；
  - `ksu/ram_notify_daemon.sh`：同步头部版本号标注。

## Nitrogen_r21 (versionCode 1045) — `一加 Ace 5 至尊版 (PLC110 / OP60EDL1)` 实机认证 + `com.oplus.appplatform` 无损冷页压榨（24 机型认证）
- **【`一加 Ace 5 至尊版` (`PLC110` / `OP60EDL1` · ColorOS 17 · 天玑 9400+ 16G) 深度适配与 24 机型认证】**：
  - `src/ballast_proc.c`：`is_safe_oem_cold_target()` 补入 `com.oplus.appplatform`（`uid=1000`、`53.0MB RssAnon` / `VmSwap=8.7MB`），与既有 `uid1000_oem_96` 软笼协同换出冷匿名页；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **24 款 一加 Ace 5 至尊版 (`PLC110` / `OP60EDL1` · ColorOS 17 · MT6991 天玑 9400+ 16G)**；
  - 配合 `Nitrogen_r19/r20` 已落地的 Binder 渐进退避与 60s 限流，同步消除本机 `com.heytap.market` 同步 Binder 延迟每 5s 刷屏现象。

## Nitrogen_r20 (versionCode 1044) — `OPPO Find X7 (PHZ110 / OP5661L1)` & `Redmi K20 Pro 尊享版 (raphael)` 深度压榨 + 冲突墓碑盲区补齐（23 机型认证）
- **【P0 第三方墓碑冲突检测盲区补齐（`raphael` 实机捕获）】**：
  - `policy/packages.json`：`conflict_shield_regex` 新增 `zencore`（命中创建 `/sys/fs/cgroup/zencore_freezer/` 的 ZenCore 冻结模块）；
  - `src/ballast_proc.c`：`is_conflict_tombstone_app_pkg()` 补充 `nep.timeline.freezer`（补齐此前仅匹配 `nep.timeline.cfreezer` 的漏报，提醒用户关闭重复墓碑以消除 2s+ 解冻延迟）。
- **【P0/P1 `OPPO Find X7` & `Redmi K20 Pro 尊享版` 无损压榨与护航（23 机型认证）】**：
  - `src/ballast_proc.c`：`is_cached_oem_ui_cold_target()` 新增 `com.heytap.health:SportDaemonService`（OPPO Find X7 实测 `adj=925`、`121.9MB RssAnon`、`VmSwap=2.5MB`，仅在深度缓存 `adj>=700` 时无损 `MADV_PAGEOUT`，运动活跃期 100% 跳过）；`is_safe_oem_cold_target()` 补入 `com.android.quicksearchbox`、`com.xiaomi.aiasst.service`、`com.heytap.colorfulengine`；
  - `src/ballast_reclaim.c`：HyperOS 4.0 全局搜索 `com.android.quicksearchbox`（`adj=100`）接入非桌面/非游戏无损 `MADV_PAGEOUT`（保留 32MB 温热地板，与 ColorOS/OriginOS 全局搜索对称）；
  - `policy/packages.json` + `src/ballast_proc.c`：新增 OType 第三方输入法 `com.himegiku.otype` 核心保护、白名单与 `is_known_ime_pkg()`；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **22 款 OPPO Find X7 (`PHZ110` / `OP5661L1` · ColorOS 17 · 天玑 9300 16G)** 与第 **23 款 Redmi K20 Pro 尊享版 (`raphael` · HyperOS 4.0 · SM8150 12G)**。

## Nitrogen_r19 (versionCode 1043) — 内置在线更新 (`updateJson`) + `realme GT8 (RMX6699 / RE6400L1)` & `一加 13 (PJZ110 / OP5D0DL1)` 深度压榨（21 机型认证）
- **【内置在线更新（KernelSU / Magisk / APatch）】**：
  - `ksu/module.prop` 末尾内置 `updateJson=https://cdn.jsdelivr.net/gh/menhdaoshuu/Ballast@main/update.json`（经 `service.sh` 开机自检改写 `description=` 时完整保留不丢失）；
  - `tools/build_all_nitrogen_r19.py` 每次构建同步自动生成与版本号强一致的 `update.json` 与 `changelog.md` 并纳入交叉审计，方便仓库一键发布在线更新。
- **【P0 根治 `com.coloros.securityguard` 同步 Binder 延迟空转（106 次）与通用退避】**：
  - `policy/packages.json` + `src/ballast_proc.c`：将 `com.coloros.securityguard` 纳入 `default_whitelist` 与 `is_safe_oem_cold_target()`（继续保留 96MB 软笼与无损冷页换出，彻底消除在一加 13 上每 5s 触发同步 Binder 延迟导致的 106 次无效唤醒）；
  - `src/ballast_main.c` + `src/ballast_freeze.c`：将同步 Binder 延迟重试从固定 5s 升级为 `5s -> 10s -> 15s -> 20s -> 25s -> 30s` 渐进退避，并增加同包名 60s 日志限流。
- **【P0/P1 ColorOS 17 `adj=100` 全局搜索 / 流体云配置无损压榨 + 21 机型认证】**：
  - `src/ballast_reclaim.c`：`com.heytap.quicksearchbox`（一加 13 实测 `140.5MB RssAnon` / `0.2MB Swap`、`adj=100`）与 `com.oplus.pantanal.ums:cardconfig`（真我 GT8 实测 `87.6MB RssAnon` / `4.0MB Swap`、`adj=100`）接入非桌面/非游戏无损 `MADV_PAGEOUT`（保留 `32MB` 温热地板，桌面及游戏/相机期 100% 跳过）；
  - `src/ballast_proc.c`：新增 `com.heytap.cloud`（`106.4MB RssAnon`、`adj=800`）至 `is_safe_oem_cold_target()`；新增 `com.fxliang.foxy`（小狐狸 Rime 输入法）与 `com.carlson.lyraime`（LyraIME）至 `is_known_ime_pkg()`；
  - `policy/packages.json`：保护 **Kaixin KSU** (`com.kaixin.ksu`，修复在真我 GT8 上被墓碑冻结)、`com.fxliang.foxy` 与 `com.carlson.lyraime`；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **20 款 realme GT8 (`RMX6699` / `RE6400L1` · ColorOS 17 · SM8750 12G)** 与第 **21 款 一加 13 (`PJZ110` / `OP5D0DL1` · ColorOS 17 · SM8750 16G)**。

## Nitrogen_r18 (versionCode 1042) — 全版本更新启动动画引导（含小版本与热修）
- **【全版本更新启动动画引导】**：
  - `apk/src/com/ballast/lsp/BallastPolicy.java`：将 `ONBOARDING_REQUIRED_VERSION_CODE` 改为动态绑定 `VERSION_CODE`，并将 `shouldShowOnboarding(...)` 升级为任意 `versionCode` 变化（`lastSeenVersionCode != currentVersionCode`）或完整 `versionName` 变化均触发一次 3 阶段启动动画与适配/认证引导（不再局限于大代号升级或固定版本号门槛）；
  - `apk/src/com/ballast/lsp/MainActivity.java`：新增 `onboarding_seen_version_name` 持久化键，与 `onboarding_seen_codename` / `onboarding_seen_version_code` 协同记录；每次更新（含小版本 `r17 -> r18 -> r19`、热修、回滚）首次打开均完整播放引导，完成进入主页后日常重开不再重复；
  - `apk/test/com/ballast/lsp/BallastPolicyTest.java`：补充 9 项全场景单元测试，覆盖首次安装、小版本升级、同版本免重复、同 `versionCode` 热修、版本回退与大代号升级。

## Nitrogen_r17 (versionCode 1041) — Android 14–18 零 Hook 屏态软重启终极根修 + 全机型自检 `rc=144` 根修 + `realme GT6 (RMX3800 / RE5C4FL1)` 深度压榨（19 机型认证）
- **【P0 终极加固临时 Root 软重启第二屏零卡顿（对照 `Nitrogen_r7` 稳定基线）】**：
  - `apk/src/com/ballast/lsp/BallastHookEntry.java` + `SettingsBridgeServer.java`：在 Android 14–18（`SDK >= 34`）上**完全取消对 `PowerManagerService`、`PowerGroup` 与 `Notifier` 的任何 Xposed 方法 Hook**（避免 `Notifier.onGlobalWakefulnessChangeStarted` 在 `PowerManagerService.mLock` 内被反优化引发第二屏亮度下降/黑屏看门狗重启），改为 `system_server` 启动 `T=+45s` 后通过异步 `BroadcastReceiver` 监听 `ACTION_SCREEN_ON/OFF` 并由 `PowerManager.isInteractive()` 初始化屏态；
  - `apk/src/com/ballast/lsp/SystemGuardHooks.java`：移除 `ActivityManagerConstants.updateConstants` 锁内回调 Hook（仅保留 `updateMaxCachedProcesses` + `updateMaxEmptyTimeMillis`，避免软重启早启期 `DeviceConfig` 写入在 `AMS` 全局锁内重入）；
  - `src/ballast_cage.c`：`run_uid1000_oem_madvise_fallback()` 跳过启动期（`is_startup`）同步 `process_madvise`，延后至稳态 180s 周期执行；
  - `ksu/service.sh`：`wait_android_framework_ready()` 中 `service check activity/package` 增设 `timeout 3` 防 `servicemanager` 重启期偶发阻塞。
- **【P0 全机型自检 `rc=144`（`1168 % 256`）根修】**：
  - `src/ballast_selftest.c` 第 1783 行将 `!is_vital_system_proc("com.xiaomi.cameramind")` 修正为 `!is_core_proc_name("com.xiaomi.cameramind")`，彻底消除 `r14/r15/r16` 在真机 `check.sh` 上触发的 `rc=144` 误报。
- **【P0/P1 `realme GT6` (`RMX3800` / `RE5C4FL1` · ColorOS 17 · SM8650 12G) 深度压榨与 19 机型认证】**：
  - `src/ballast_reclaim.c`：将 ColorOS 负一屏 `com.coloros.assistantscreen`（实测 `200.3MB RssAnon`、`adj=100`、`VmSwap=2.6MB`）接入非桌面/非游戏无损 `MADV_PAGEOUT`（`>=64MB` 触发、保留 `48MB` 温热地板，亮屏桌面与游戏/相机期 100% 跳过），单此项在 `zstdn 4.89x` 下实省约 `120MB` 物理内存；
  - `src/ballast_proc.c`：`is_cached_oem_ui_cold_target()` 新增 `com.oplus.pantanal.ums:cardconfig`（`86.0MB`、`adj=905`，即使 `PANTANAL_MODE=max` 仍可对深度缓存配置子进程无损压榨）与 `com.android.vending:background`（`74.6MB`、`adj=965`）；
  - `policy/packages.json` + `src/ballast_proc.c`：补入 `com.heytap.themestore`（`79.4MB`）至 `cage_96_bg` + `coloros.restrict` + `is_safe_oem_cold_target()`；补入 `com.oplus.rom.server`（`54.7MB`、`uid=1000`）至 `uid1000_oem_64`；保护 `com.limelight.root`（Root 管理器）；
  - `ksu/post-fs-data.sh` + `ksu/common.sh`：将 `/data/adb/.rs_bin` 纳入 `PATH` 与 `resetprop` 探测链，全面兼容 **ModulesToolbox (`rs_core`)**；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **19 款 realme GT6 (`RMX3800` / `RE5C4FL1` · ColorOS 17 · SM8650 12G)**。

## Nitrogen_r16 (versionCode 1040) — `dsh-rootd` 临时 Root 软重启卡第二屏全链路根修
- **【P0 根修 `service.sh` 软重启 `sys.boot_completed=1` 穿透冲击 `system_server`】**：
  - `ksu/service.sh` 新增 `wait_android_framework_ready()`（在 `sys.boot_completed=1` + `sleep 15` 之后二次核验：`init.svc.bootanim != running/restarting`、`service.bootanim.exit != 0`、`init.svc.zygote != restarting/stopped`、`pidof system_server` 连续 3s 稳定且 `service check activity` / `package` 均 `found`，若检测到中途正处于第二屏动画则再安全缓冲 5s，180s 上限兜底防死等），彻底杜绝 `dsh-rootd` 软重启半途轰炸 `device_config`/`pm`/`appops`/`am`；
  - `ksu/service.sh` `apply_sys_mem_cages()` 在 `_IS_SOFT_REBOOT=1` 时跳过 `am send-trim-memory system_server BACKGROUND` 与 `com.android.systemui BACKGROUND`；
  - `ksu/post-fs-data.sh` 读取 `/proc/uptime`，当 `>= 120s`（软重启）时跳过 `lmkd.reinit=1`，与 `service.sh` 跳过 `lmkd --reinit` 严格对齐；
  - `ksu/ram_notify_daemon.sh` 新增 `_rn_fw_ready()`（核验 `bootanim` 退出与 `system_server` 存活），软重启期间自动静默等待，不再冲击重启中的 `NotificationManagerService`。
- **【P0 彻底消除 Android 14–18 `PowerManagerService.*Locked` / `PowerGroup.*Locked` 锁内 Hook】**：
  - `apk/src/com/ballast/lsp/BallastHookEntry.java` 修复 `r15` 中 Tier 1 仍抢先命中 Android 15–17 `PowerManagerService.wakeUpPowerGroupNoUpdateLocked` / `goToSleepPowerGroupNoUpdateLocked` 的遗漏：将轻量无锁 `com.android.server.power.Notifier` 提升为全局 Tier 1，彻底移除 `PowerManagerService.*PowerGroupNoUpdateLocked` 与全部 `PowerGroup.*Locked` Hook，仅在 `SDK_INT < 34` 时保留旧版 `wakeUpNoUpdateLocked` 兜底，且前 35s 启停静默窗内不派发 `scheduleTopFlush()`；
  - `apk/src/com/ballast/lsp/BallastPolicy.java` + `SystemGuardHooks.java` 新增跨软重启会话校验 `isFrozenSnapshotFreshForSession(fileUp, sessionInitUp, nowUp)`（丢弃 `fileUp < sessionInitUp` 的软重启前残影）并为 `isTargetFrozenByBallast()` 增加 35s 启动静默期。
- **【P1 Pure-C 守护零残影退避 + `dsh-rootd` 软重启型临时 Root 识别】**：
  - `src/ballast_main.c` + `src/ballast_core_logic.h`：软重启触发解冻、守护启动与优雅退出时立即调用 `mirror_frozen_pids_to_lsp()` 清空磁盘 `frozen_pids`；新增零开销 Bionic 属性检测 `is_bootanim_running_fast()` 与 `should_defer_startup_caging_core()`，监测到软重启第二屏或 `system_server` 未就绪时跳过首轮套笼并静默避让 `60s`；
  - `ksu/ballast_probe.sh`（同步 `ksu/system/bin/ballast_probe`）新增 `/data/adb/modules/dsh-rootd` 与进程检测，准确输出文件名 `临时Root` 及报告详情 `临时Root (dsh-rootd 软重启LKM)`。

## Nitrogen_r15 (versionCode 1039) — `OP5D76L1 (OPPO Pad 3 Pro)` 软重启卡顿根修 + `Redmi K70 (vermeer / HyperOS 4.0)` 深度适配（18 机型认证）
- **【P0 根修 Android 17 / ColorOS 17 卡软重启隐患（`OP5D76L1` 反馈定位全链路加固）】**：
  - `ksu/service.sh` `shield_conflicting_modules()` 在等待 `sys.boot_completed=1` 之前不再执行 7 次同步 `pm list packages -e` Binder IPC，全面替换为零 Binder 毫秒级直读 `/data/system/packages.list`，彻底消除早启/软重启期与 `PackageManagerService` 锁争用；
  - `src/ballast_core_logic.h` + `src/ballast_proc.c` + `src/ballast_main.c` 新增 **Pure-C 软重启零干扰护航**（`eval_soft_reboot_guard_core()` + `find_system_server_pid_fast()`，零新增 `opendir("/proc")`）：一旦监测到 `system_server` 退出或 PID 变更，毫秒级全量解冻已冻进程与残留冻结组、抬高全部软笼为 `max`、清空待冻队列并静默避让 `60s`，确保软重启全程零干扰；
  - `apk/src/com/ballast/lsp/SystemGuardHooks.java` 移除 `AMS.<init>` 期冗余的 `ActivityManagerConstants` 构造函数 Hook，并为 `scheduleFrozenCacheRefreshIfNeeded()` / `notifyWakeupIfFrozenAsync()` 增加进程启动前 `35s` 静默期（同时覆盖冷启动与软重启风暴）；
  - `apk/src/com/ballast/lsp/BallastHookEntry.java` `hookScreenState()` 改为优先挂接无锁通用 `Notifier.onGlobalWakefulnessChangeStarted`，将 `PowerGroup.*Locked` 退为 Tier 3 兜底并缓存 `mGroupId` 字段（不再在 `PowerManagerService.mLock` 内反射调用 `getGroupId()`）；
  - `src/ballast_cage.c` `try_coloros_stream_file_shrink()` 避开 `8G` 低内存档与 `AR_BIAS <= -15` 抖动退让期，防止 `8G` 平板额外触发文件页重缺页抖动。
- **【P0 根修真机自检 `rc=45` + 探针 `tr` 吞字与 `[FAIL]` 截断（`vermeer` 实机诊断）】**：
  - `src/ballast_selftest.c` 根修 `rc=45`：对齐 `eval_cage_slot_step_ex()` 对 `adj=150` 可感知槽位的 `256MB` 安全底限验证，并新增全 `3×3` 内存×压力档非可感知 `LIGHT/DEEP < trigger` 严密矩阵校验；
  - `ksu/ballast_probe.sh`（同步 `ksu/system/bin/ballast_probe`）将第 90 行改为全平台零歧义 `tr '\000' ' ' | awk '{gsub(/\t/, " "); printf "%s%s", (NR>1?" ":""), $0}' | tr -cd ' -~'`，彻底杜绝 Android Toybox `tr '\0\n'` 误吞字母 `n`；并将 `check.sh` 汇总改为先全量打印 `[FAIL]` 再输出最多 30 条 `[SKIP]`。
- **【P1 `Redmi K70 (23113RKC6C / vermeer)` 深度适配与 18 机型认证】**：
  - 新增 `should_run_screenon_wx_push_reclaim_core()` 接入 `src/ballast_main.c` 亮屏 `300s` 巡检：常驻 Root 非游戏/非抖动/非高温下每 `900s` 对膨胀的 `com.tencent.mm:push` 执行温热地板（保留 `28MB`）无损换出，绝不冻结或杀推送；
  - `src/ballast_proc.c` `is_known_ime_pkg()` 新增 `com.baidu.input_` 前缀识别（完美兼容修改版百度输入法如 `com.baidu.input_midouyinjingxja`）；
  - `apk/src/com/ballast/lsp/SeasonalOverlayView.java` 手机端雪花/樱花环境粒子锁至丝滑 `60fps`（`16_000_000L` ns），削减一半 120Hz `RenderThread` 负载与 HyperOS `perfmgr` 日志噪音（平板维持 30fps、春节烟花保持原生高帧）；
  - `BallastPolicy.CERTIFIED_DEVICES` 正式认证第 **18 款 Redmi K70 (`23113RKC6C` / `vermeer` · HyperOS 4.0 · SM8550)**，同步修正 `ksu/customize.sh` 两处尾部旧版本号显示。

## Nitrogen_r14 (versionCode 1038) — `Xiaomi 18 Pro Max (madrid / HyperOS 4.0 / Android 17 / Linux 6.18)` 深度适配与 `/system/uid_1000/pid_*` 根修
- **【P0 根修 Android 17 / HyperOS 4.0 `/sys/fs/cgroup/system/uid_1000/pid_*` 全链路写丢】**：
  - `src/ballast_proc.c` `resolve_pid_cgroup_dir()` 补入系统 UID（`should_probe_system_cgroup_for_uid_core(uid)`，`uid < 10000`）第 3 候选路径 `/sys/fs/cgroup/system/uid_%d/pid_%d`，彻底打通永久 Root 下 `madrid` 等 Android 17 机型 8 大 `uid=1000` 臃肿服务（安全中心 `.remote`/主进程/`:cache`/`.power`、电量和性能、小米互联、投屏、Joyose，实测 ~617 MB RssAnon）的真 Per-PID 软笼与 `memory.reclaim`；
  - `src/ballast_cage.c` `apply_uid1000_oem_pid_cages()` 改为全量遍历 `/system/uid_1000`、`/apps/uid_1000` 与 `/uid_1000` 三目录并实测 `memory.high` 可写性：若 `pid_*/memory.high` 不可写则绝不分配虚假软笼槽位，自动回退至 180s 无损 `smaps process_madvise(MADV_PAGEOUT)`；
  - 同步将 `/sys/fs/cgroup/system/uid_1000/pid_*/memory.high` 覆盖至 `ballast_probe.sh`（同步 `system/bin/ballast_probe`）、`check.sh`、`service.sh` 看门狗、`customize.sh`、`start_temp_root.sh` 与 `uninstall.sh`（含父级 `/system/uid_1000/memory.high=max` 守护）。
- **【P1 修复旗舰软件 ZRAM `auto` 倒挂：无 `zstd`/`lz4k` 时优选 `lzo-rle` 高于 `lz4`】**：
  - `ksu/common.sh` `select_best_zram_alg()` 与 `ksu/check.sh` 在「无二级重压缩 + 旗舰算力（`>=2.6GHz`）」分支将择优顺序由 `zstd → lz4k → lz4 → lzo-rle` 调整为 **`zstd → lz4k → lzo-rle → lz4`**（天玑 `mtk_zram` 硬件加速独立分支不受影响），避免将 SM8975 / Linux 6.18 原厂 `lzo-rle`（实测 `3.07x–3.62x` 压缩比）降级为 `lz4`。
- **【P1 HyperOS 4.0 三大常驻/缓存大户精准无损压榨 + 影像 AI 保护】**：
  - `com.miui.personalassistant`（小米负一屏 `122.2 MB RssAnon`、`adj=100`）：接入 `ballast_reclaim.c` 非桌面/息屏无损 `MADV_PAGEOUT`（`>=64MB` 触发、保留 **`48 MB`** 温热地板，桌面亮屏与游戏/相机期 100% 跳过，绝不冻结不杀）并加入 `is_safe_oem_cold_target()`；
  - `com.xiaomi.market:widgetProvider`（`81.7 MB RssAnon`、`adj=925`）：纳入 `is_cached_oem_ui_cold_target()`（仅 `adj>=700` 无损冷页换出，不杀小组件）；
  - `com.milink.crossdeviceservice`（`74.4 MB RssAnon`、`adj=200`）：纳入 `default_whitelist` + `cage_96_bg` + `is_safe_oem_cold_target()`（不冻不杀，仅后台冷页换出）；
  - `policy/packages.json` 补齐 `com.xiaomi.cameramind`（影像 AI 守护，112 MB RSS）全栈保护与 `com.miui.powerinsight`（电量统计）`cage_64_bg` 治理。

## Nitrogen_r13 (versionCode 1037) — 全链路深度自检闭环：打通短/长后台与 `both` 零黑屏切回、桌面零穿透与自检/探针全加固
- **【P1 封堵 `CMD=both` 尾部 `drop_caches=1` 漏口】**：
  - `src/ballast_cli.c` 与 `ksu/ram_compact.sh` 在 `both` 模式结束后不再无条件写入 `drop_caches=1` 清空热 PageCache，改为统一受 `< 30%` 真实低余量门控（`should_drop_caches_full_core()`），彻底闭合 WebUI / Action / 通知栏划掉一键压缩后的热代码页保护。
- **【P1 闭合长后台（2~7 分钟+）`WSS` 温热地板 + Tier 1 Per-PID `inactive_only` 对齐】**：
  - 新增 `compute_wss_reclaim_budget_core()` 接入 `run_wss_frozen_reclaim_pass()`（含 `wss_mode=2` smaps 路径）：12G/16G 高余量（`>= 40%` 或 `AR_BIAS <= -20 && >= 30%`）下，冻结多轮后仍保留 `48–64 MB` 温热 UI 工作集地板且仅回收 `inactive_anon`，彻底根治「挂久了切回黑屏加载」；仅当真实可用 `< 30%` 时回落 `16MB` 满血压榨；
  - Tier 1 Per-PID `reclaim_pid_smart_ex_opt()` 正式启用 `f_inact`（读取 `memory.stat` 的 `inactive_anon`），与 Tier 2 UID-only 100% 口径对齐。
- **【P1 消除桌面期 `hiboard` / `globalsearch` K2 穿透】**：
  - `ballast_reclaim.c` 先命中包名再在分支内判定 `(screen_off || !is_launcher_pkg(cur_app))`，亮屏处于桌面时必定 `continue` 100% 跳过，绝不穿透至普通 K2 128MB 压实。
- **【P2 自检 256 倍数退出码防护 + 探针字面 ASCII `tr` 加固】**：
  - 新增 `normalize_selftest_exit_code_core()` 并在 `ballast_cli.c` 统一归一化自检返回码 + 打印 stderr 真实错误码，同时清理 `ballast_selftest.c` 中 4 处 `256` / `1024`（`v % 256 == 0`）返回值并纳入构建审计永久红线；
  - `ballast_probe.sh`（同步 `system/bin/ballast_probe`）将第 90 行替换为零歧义字面 ASCII 范围 `tr '\0\n' '  ' | tr -cd ' -~\t'`，不依赖旧版 Toybox 八进制范围解析。

## Nitrogen_r12 (versionCode 1036) — `V2548A (PD2548 / OriginOS 7)` 深度适配、自检 `rc=36` 与探针 Toybox 根修
- **【P0 根修 `check.sh` 误报 `rc=36`】全机型真机自检零异常**：
  - 精准定位 `src/ballast_selftest.c` 第 71 行因早期 `Beryllium_r9/r10` 版本号全局替换遗留的时间戳字面量漂移（`next_cage_transition_delta_sec(1010)` 被误改为 `1012`，导致 `1030 - 1012 = 18 != 20` 在所有实机上必返 `rc=36`）；现已精确还原 `1010`，在 `run_v695_selftest()` 入口归零基准 `g_cfg` 字段防宿主配置污染，并补写 `1010 -> 20s` / `1012 -> 18s` 专项回归断言（`rc=1158`）。
- **【P0 根修探针 Toybox `tr` 吞字 + 第 8 节冗余扫描截断】**：
  - Android Toybox `tr` 不支持 POSIX 字符类 `[:print:]`，导致 `ballast_probe.sh` 第 90 行把第 4/5 节的 Cgroup/ZRAM 数值与字母误删成乱码；现改为全平台兼容八进制 ASCII 可打印区间 `tr '\n\000' '  ' | tr -cd '\040-\176\t'`（同步 `ksu/system/bin/ballast_probe` 并纳入离线 `busybox sh` 实测）；
  - 第 8 节扩展运行中厂商守护扫描关键词（补齐 `epm|abe|vmdri|power_opt|mem_opt`，上限 `60 → 80`），并移除系统冗余包扫描中过宽的厂商前缀（`vivo|bbk|oplus|miui|xiaomi|samsung|meizu`），改为精准遥测/广告/冗余关键词（上限 `60 → 100`），杜绝列表在字母 `c` 处被截断。
- **【P1 OriginOS 7 (`PD2548` / MT6993 / 12G) 精准压榨与保护】**：
  - 新增 `compute_non_game_oem_hub_reclaim_bytes_ex_core()` 接入 `ballast_reclaim.c` K2 扫描：在非游戏期对 `adj=100` 常驻的 `com.vivo.gamecube:assistantui`（`113.3MB PSS / 49.9MB RssAnon`，保留 `32MB` 地板）、以及非桌面/息屏期对 `com.vivo.hiboard`（`115.1MB PSS / 63.6MB RssAnon`，保留 `32MB` 地板）与 `com.vivo.globalsearch`（`47.9MB RssAnon`，保留 `24MB` 地板）执行无损 `MADV_PAGEOUT`（绝不冻结不杀、游戏/桌面活跃时 100% 跳过）；
  - `com.vivo.hiboard` / `com.vivo.globalsearch` 加入 `is_safe_oem_cold_target()`；`com.vivo.assistant`（含 UI 前台豁免）与 `com.vivo.ai.gptagent` 纳入 `uid1000_oem_64`；验证 `com.android.settings:SettingsExProvider`（`adj=925`）前缀匹配 `uid1000_oem_64` 且不误豁免；
  - `policy/packages.json` 为 OriginOS 补齐 `com.mediatek.mt6993.gamedriver` 保护；冲突检测新增 `nep.timeline.cfreezer`（cFreezer）与 `com.idaodan.clean.master`（C 运行态 + Shell 开机 + 模块正则三端同步）；
  - 新增认证第 **17 款 vivo (`V2548A` / `PD2548` · OriginOS 7 · MT6993)**。

## Nitrogen_r11 (versionCode 1035) — `PLG110 (OP5E11L1)` 再深度适配：零黑屏极速切回、冲突墓碑 App 实时检测与游戏空间/SystemUI 压榨
- **【P0 根治切回黑屏】基于 `OP5E11L1` 实机 `48.9 GB swapin` / `34.3 GB file refault` / `PSI full=11.1` 日志三板斧根治**：
  - `should_drop_caches_full_core()` 接入 `ballast_zram.c` 与 `ksu/ram_compact.sh`：物理可用 `>= 30%` 时执行 `drop_caches=2`（仅清 Slab/dentry，绝不清空热 `.dex/.so`/APK PageCache 代码页），消除 `CMD=both` 后 3 秒 `135 MB/s` 换入风暴与黑屏加载；仅 `< 30%` 真吃紧时使用 `drop_caches=3`；
  - `compute_freeze_warm_floor_and_mode_core()` 接入 `ballast_reclaim.c`（Tier 1 Per-PID 与 Tier 2 UID-only）：12G/16G 档在物理可用 `>= 40%` 或 `AR_BIAS <= -20` 抖动退让期，冻结瞬间改为**仅抽 `inactive_anon` 不动刚用过的 `active_anon`**，且保留 **`48–64 MB` 温热 UI 工作集地板**（低余量 `<30%` 仍恢复 `24–32MB` 满血压缩）；
  - `should_send_complete_trim_core()` 接入 `ballast_freeze.c` `complete_trim_before_freeze()`：仅当 `PRESSURE_TIGHT` **且真实可用内存 `< 30%`** 时才发送 `TRIM_MEMORY_COMPLETE` 销毁图形上下文，杜绝空着 50%–60% 物理内存时拆掉 EGL 管线导致切回黑屏重绘。
- **【P1 冲突防护升级】新增非模块形态冲突墓碑 App 实时检测（直击 `org.aliveclean` 104MB + 27MB 显存冲突）**：
  - `ksu/service.sh` 开机扫描与 `src/ballast_proc.c` 单次 `/proc` 快照顺带检测运行中的 `org.aliveclean` / `cn.endureblaze.freezer` / `me.bingyue.IceBox` / `com.catchingnow.icebox` / `com.oasisfeng.greenify`（0 额外 `/proc` 遍历），自动拼接 `xxx(app-conflict)` 至 `CONFLICT_MODS` 并在日志告警（绝不擅自停用用户 App）。
- **【P1 精细压榨】`com.oplus.games` 非游戏期压实 + `SystemUI` 息屏标冷门槛 `320MB → 280MB`**：
  - `compute_non_game_oem_hub_reclaim_bytes_core()` 接入 `ballast_reclaim.c` K2 扫描：前台未运行游戏（`!fg_guard`）时对 `adj=-700` 常驻的 `com.oplus.games`（`230MB PSS / 121.7MB RssAnon`）执行无损 `MADV_PAGEOUT` 并保留 `48MB` 温热地板（绝不冻结不杀、打游戏 100% 跳过），预计安全释放 `~60–80 MB`；
  - `compute_systemui_cold_budget_bytes()` 门槛由 `320MB` 调整为 `280MB`（保留 `224MB` 热页，仅息屏无损 `MADV_COLD`），精准覆盖 `OP5E11L1` 实测 `315.8MB` SystemUI，预计再省 `~50–70 MB`。

## Nitrogen_r10 (versionCode 1034) — 自检闭环精修：天玑 `comp_mode` 三端统一、`com.oplus.cosa` 游戏助手安全收紧与 `v1` 阈值对齐
- **【P1 口径统一】天玑 `comp_mode` 硬件 ZRAM 识别在 C / `service.sh` / `ballast_probe.sh` 三端完全对齐**：
  - `ksu/service.sh` 在 `/sys/block/zram0/comp_mode` 可读时改为以方括号激活态（`[hwonly]`/`[hybrid]`/`[kcompressd:hw]`/`[ndc:hwonly]`/`[ndc:hybrid]`）为权威判据，彻底避免 `[swonly]` 纯软压天玑机型在开机 `auto` 阶段被 `ezram_feature=1` 或 `Ezr>0` 误判锁死 `lz4`，同时补齐 `[kcompressd:hw]` / `[ndc:hwonly]` / `[ndc:hybrid]` 硬件通道保护；仅无 `comp_mode` 节点时才回退 `ezram_feature=1` / `Ezr>0`；
  - `ksu/ballast_probe.sh`（同步 `ksu/system/bin/ballast_probe`）将裸通配 `*hwonly*` 改为字面方括号精确匹配，消除 `[swonly]` 机型报告中 ZRAM 能力项误标 `⚠️` 的问题。
- **【P1 安全收紧】游戏助手 `com.oplus.cosa` 移入 `is_cached_oem_ui_cold_target()`（`adj>=700`）**：
  - 将 `com.oplus.cosa` 从 `is_safe_oem_cold_target()`（允许 `adj>=200`）收紧至 `is_cached_oem_ui_cold_target()`（仅退出游戏深度缓存 `adj>=700` 且 `RssAnon>=40MB` 时无损 `MADV_PAGEOUT`，游戏运行及短暂切回桌面/微信 `adj=200` 保活期间绝不触碰，杜绝侧边栏缺页延迟）。
- **【P2 一致性与去重】`V1_DYNAMIC` 缓存子进程 40MB 对齐 + `ballast_core_logic.h` 清理重复工具函数**：
  - `RECLAIM_PASS_V1_DYNAMIC` 下 `is_cached_oem_subproc` 阈值由 `48MB`（`49152ULL`）对齐到 `40MB`（`40960ULL`），与 `RECLAIM_PASS_K2` 保持一致；
  - 删除重复的 `ballast_core_has_substr()`，统一复用已有 `ballast_cstr_find()`。

## Nitrogen_r9 (versionCode 1033) — `PLK110 (OP60FFL1)` 混合拓扑深度适配、`v1` 微信 400+ 小程序无损压榨与准确度修复
- **【P1 压榨】`v1 /dev/memcg` 微信重度子进程 `adj>=400` 无损冷页压实（`OP60FFL1` 实机捕获）**：
  - 新增 `compute_v1_wechat_reclaim_bytes_core()` 并接入 `ballast_cage.c` Stage 1.5：将 `:appbrand*` / `:xweb*` / `:tools` 压实门槛从 `adj>=700` 放宽至 `adj>=400`（严格避开前台活跃态与 `:push`，绝不强杀小程序），并对 `>=160MB` 巨型小程序持续压实至 `swap >= 2*anon`，直击 ColorOS `adj=432..435` 驻留的 `813 MB` / `345 MB` 小程序与 `235 MB` XWeb（预计释放 350–500 MB）。
- **【P1 补全】12306 `:tools` 修剪 + `uid=1000` 安全中心治理 + 穿戴与冲突完善**：
  - `classify_idle_subproc_sig()` 与 `trim_wechat_idle_subprocs()` 新增 `com.MobileTicket:tools` 闲置修剪（保留主进程与 `:push` 购票提醒）；
  - `com.oplus.safecenter` 加入 `uid1000_oem_64`、`is_safe_oem_cold_target()` 与 `is_ui_capable_uid1000_pkg()`（前台免碰、后台 `adj=975` 无损冷页换出）；
  - 永久白名单新增穿戴同步应用 `io.bandpilot.app`，冲突检测正则补入 `aliveclean`；
  - 新增认证第 **16 款 OnePlus / 移植 (`PLK110` / `OP60FFL1`)**。
- **【P2 准确度修复】混合拓扑探测与息屏 Slab 日志**：
  - `ballast_probe.sh` 修正 `cgroup.controllers` 为空且 `/dev/memcg/apps` 存在时误标 `uid-mem+pid-freeze (Cgroup v2)` 的缺陷，准确标为 `v1 /dev/memcg + v2 freeze` 并补全 `/dev/memcg/apps/memory.force_swapout` / `force_shrink_anon` 探测；
  - `ballast_antibloat.c` 修复 `need_4h` 恰逢亮屏跳过 Slab 采样时误输出 `Slab=温热免清(0MB)` 的问题（明确输出 `亮屏跳过`）。

## Nitrogen_r8 (versionCode 1032) — Find X9 (`PLJ110`) 与 Pad 3 Pro (`OPD2401`) 深度适配、8G PSI 防正反馈振荡与全机型自检 1076 根修
- **【P0 根修】彻底消除全机型 `check.sh` 假 `[SKIP] Pure-C 原生引擎未启用`**：
  - 精准定位 `src/ballast_selftest.c` 的 `Lithium_r2` 用例执行 `POWER_PROFILE=perf` 后未还原 `g_cfg.freeze_delay`（被污染为 `10`），导致 `L1434` 断言 `g_cfg.freeze_delay != 12` 必返 `1076`；现已保存并还原 `freeze_delay`/`cage_grace_sec`，同时 `check.sh` 拆分二进制缺失 (`[SKIP]`) 与自检异常 (`[FAIL] rc=...`)。
- **【P0 根修】打破 8GB 设备「全局 PSI 救场 ↔ AR 抖动退让」正反馈振荡（`OPD2401` 实机捕获）**：
  - 新增 `should_run_global_psi_reclaim_core()` 与 `compute_global_psi_params_core()`：当闭环回收已触发 `AR_THRASH` 时，暂停 `global_psi_rescue` 内的 `ram_force_reclaim()`（仅保留轻量闲置子进程修剪与 `zram0/compact`，除非跌破 `<10%` 极限悬崖）并将救场冷却退避至 `60s`；同时将 8G 档全局 PSI 触发水位由 `36%/15s` 校准为 `24%/30s`（低功耗 `20%/45s`），根治 8GB 设备每 15 秒循环换出引发的高 `swapin` 抖动与软笼全放开。
- **【P1 修复】天玑 `comp_mode=[swonly]` 下 `ZRAM_HW_LOCKED=1` 误锁（`PLJ110` 实机捕获）**：
  - 新增 `is_mtk_zram_hw_active_comp_mode_core()` + `is_zram_hw_locked_live()`，解析 `/sys/block/zram0/comp_mode` 仅当 `[hwonly]`/`[hybrid]`/`[kcompressd:hw]`/`[ndc:hwonly]`/`[ndc:hybrid]` 激活时锁定硬件 `lz4`；`[swonly]` 纯软压模式正确解锁 `zstd` 高压缩（高负载 ZRAM 省 150–250 MB 物理内存）。
- **【P1 深度压榨】ColorOS 17 流媒体零抖清文件页 + 子进程精准瘦身 + 平板保护**：
  - `ballast_cage.c` 新增 `try_coloros_stream_file_shrink()`：对全部进程 `adj>=250` 的后台流媒体大户（抖音/快手等），在混合后台路径或触发软笼退让时按 180s 冷却温和触发 `memory.force_shrink_file=60`（0 `high_events` 零卡顿），终结几十万次 `memory.high` 顶撞；
  - `classify_idle_subproc_sig()` 新增快手极速版 `:push_v3`（`138 MB PSS`）与支付宝 `:tools`（`181 MB RSS`）闲置修剪；`com.eg.android.AlipayGphone:widgetProvider` 纳入 `is_cached_oem_ui_cold_target()` 仅在 `adj>=700` 且 `RssAnon>=40MB` 时走无损 `MADV_PAGEOUT`（绝不杀小组件）；
  - `policy/packages.json` 与 `ballast_proc.c` 补齐 `com.oplus.wifibackuprestore`（`uid1000_oem_64` + 冷页目标）、`com.oplus.cosa`、`com.oplus.dmp`、`com.heytap.quicksearchbox` 治理，并新增 OPPO 平板手写笔管理器 `com.oplus.ipemanager` 与跨屏互联 `com.oplus.padconnect` 永久保护；
  - `ballast_probe.sh` 排除 `/proc/ccci_*` 二进制基带节点并过滤非打印字符，彻底根治 MTK 机型诊断 `.md` 报告混入二进制字节的问题；
  - 新增认证第 **14 款 OPPO Find X9 (`PLJ110` / `OP5E17L1`)** 与第 **15 款 OPPO Pad 3 Pro (`OPD2401` / `OP5D76L1`)**。

## Nitrogen_r7 (versionCode 1031) — 深度适配反馈闭环、官方 QQ 群免暴露跳转与安装交互精简
- **【官方 QQ 交流群一键跳转（App 内不暴露群号）】**：
  - 在引导页深度适配采集结果卡片、机型检测底部与主界面工具页新增一键跳转官方 QQ 交流群入口（`AndroidManifest.xml` 声明 `<queries>` 兼容 QQ / TIM），仅内部使用 `mqqapi://` 跳转协议；界面按钮、提示文本、Toast 与剪贴板反馈摘要均不暴露原始群号。
- **【非认证机型引导交互重构】**：
  - 将深度适配采集结果卡片前置至机型卡片正下方并自动滚回顶部展示；
  - 互换非认证机型底部两个按钮的位置与视觉权重：**上方蓝底主按钮（52dp）为「深度适配 / 重新采集深度适配报告」**，**下方浅蓝描边次按钮（48dp）为「继续」**；已认证的 13 款完美适配机型（含 OPPO Find X9 Pro `PLG110`）自动保持「继续」为主按钮；
  - 新增 `ONBOARDING_REQUIRED_VERSION_CODE = 1031` 版本门槛：安装 `Nitrogen_r7` 后无论全新安装还是从旧版（含 `Nitrogen_r1~r6`）覆盖升级，每台设备首次打开均完整体验一遍 3 阶段引导与启动动画，完成后自动记录不再重复弹出。
- **【刷入交互文案精简】**：
  - 删除 `customize.sh` 全部安装选项中的「无倒计时」「请按音量键确认」「按音量键」等冗余提示词，保留清晰简洁的 `[音量+]` / `[音量-]` 选项行。

## Nitrogen_r6 (versionCode 1030) — 全面安全加固、可靠性清零、Linux <6.8 可用内存恢复与真机体验修复
- **【P0 卸载可靠性彻底修复】早期启动 `service.d` 延迟还原（`uninstall.sh`）**：
  - 针对 KSU / Magisk / APatch 在 `post-fs-data` 早期启动阶段运行 `uninstall.sh`（此时 `pm` / `settings` / `appops` / `am` 尚未启动）的缺陷，自动检测 `sys.boot_completed=1 && pm path android`；若处于早期启动，则保留 `ballast_disabled_by_me` / `ballast_recents_orig` / `original/` 并暂存 `common.sh` + `policy_tables.sh`，自动部署一次性自毁脚本 `/data/adb/service.d/ballast_uninstall_restore.sh` 待开机框架就绪后 100% 还原并自清，杜绝卸载后禁用组件/权限残留。
- **【P0 预设与推送安全修复】温和保守预设为默认与回退 + 保留推送**：
  - `customize.sh` `[00]` 默认预设与无音量键回退均改为**温和保守预设**（`OPT_DENY_QQ=0; OPT_DENY_ALIPAY=0`），不再默认强杀 QQ/支付宝；
  - 移除 `service.sh` 与 `customize.sh` 对 `BG_DENY_PKGS` 内小米/OPPO/魅族/vivo 厂商推送组件的静默 `pm disable`（并在升级时自愈恢复旧版禁用记录）；
  - `kill_bg_pkg_procs()` / `sweep_ghost_autostart_pkgs()` 豁免 `:MSF` / `:push` 等推送子进程，`compute_pending_q_eff_delay_core()` 对用户手动加入 `BG_DENY` 的 IM/支付应用提供 `>=30s` 验证码切换宽限期。
- **【P0 防死冻双保险】启动残留解冻 + 零轮询退避看门狗**：
  - `ballast_daemon` 启动即执行 `thaw_all_orphan_frozen_cgroups()`（零 `opendir("/proc")`）清理异常残留 `cgroup.freeze=1` / `freezer.state=FROZEN`；
  - `service.sh` 以零 CPU 阻塞 `wait` 看门狗守护 `ballast_daemon`，异常崩溃时立即全量解冻并恢复 `memory.high=max` 再按 `5s..30s` 退避拉起（1h 最多 5 次防崩溃环）。
- **【P1 冻结与唤醒安全加固】**：
  - `is_adj_safe_to_freeze()` 将冻结门槛收紧为仅冻 `PREVIOUS_APP_ADJ (700..799)` 与 `CACHED (>=900)`，严禁冻结活跃后台服务（`SERVICE_ADJ=500`、`SERVICE_B_ADJ=800`、`BACKUP_APP_ADJ=300` 等），改走温和软笼防同步调用挂起；
  - `freeze_pkg_procs()` 调序为 **先 `reclaim` → 后只读 Binder 事务检查 → 立刻 `cgroup.freeze=1`**，消除耗时的回收期 Binder TOCTOU 竞态；
  - `SystemGuardHooks.java` 全部 3 条广播 Hook 分支补齐**广播唤醒桥**（放行广播自动触发 `notifyWakeupIfFrozenAsync`），修复 `bindServiceLocked` 关链式拦截时误阻断唤醒桥的缺陷，并将 `notifyWakeupByAuthorityIfFrozenAsync()` 改为零堆分配 `BallastPolicy.authorityMatchesPkg()`；
  - `kill_pid_safe_verified()` 改为先 `pidfd_open(pid)` 钉死任务再校验 `/proc/<pid>/cmdline`，彻底闭合 PID 复用竞态；`read_pid_cgroup_frozen_state()` 优先读取 `cgroup.events`（含父级 UID 继承冻结态）防误摘冻结表。
- **【P1 相对 `Carbon_r5` 自检 5 项退步一并清零】**：
  - 修复 Linux `<6.8`（不支持 `swappiness=200`）Per-PID 冻结回收配额被文件缓存吃掉导致可用内存偏低的问题（改走受控纯匿名 `process_madvise(MADV_PAGEOUT)` 或 `memory.current` 基准回退）；
  - 修复 `unfreeze_pkg_procs()` Per-PID 场景解冻计数翻倍与空唤醒污染延迟指标；
  - 修复 `SeasonalOverlayView` 将手机端季节彩蛋误限至 30fps 的退步（仅对大屏高分平板 `isLargeCanvas` 启用帧率节流，手机恢复原生 60/120Hz 丝滑）；
  - 修复 `ram_compact.sh:597` `deep_idle` 分支漏加 `! ballast_is_hyperhold` 守卫与 Worker K2 极老非 GKI 内核兜底；
  - 编译切换 `-Os -flto -ffunction-sections -fdata-sections -Wl,--gc-sections`，`ballast_daemon` ELF 体积从 `414 KB` 骤降至 `~348 KB`（释放 `>65 KB` 余量）。

## Nitrogen_r5 (versionCode 1029) — 荣耀 MagicOS 第六大深度适配 + Hyperhold 零冲突 + 4 机型全量压榨（Magic6 / RMX3850 / 小米 18 Pro Max / 小米平板 9 Pro Max 玄戒 O3）
- **【P0 修复】荣耀 Hyperhold 三重冲突彻底根治（`BVL-AN00` 实机复现）**：
  - `is_sane_zram_orig_bytes()` 与 `switch_zram_alg.sh` / `ballast_cli.c` / `parse_zram_mm_stat_saturation()` 全面拦截 Hyperhold `mm_stat` `$1` 64 位下溢（实测 `17592186043864 MB` = $2^{44}-526\text{ MB}$），自动回退 `/proc/swaps` / `SwapUsed`，恢复 ZRAM 算法热切与压缩率统计；
  - `is_hyperhold_eswap_active()` / `ballast_is_hyperhold()` 通过 `/dev/memcg/memory.eswap_avail_buffers` 与 `memory.eswap_stat` 精准识别荣耀/华为 Hyperhold，全链路禁止改写 Hyperhold `memory.avail_buffers`（消除 `VM_REPAIRS=30` / `allocstall` 拔河），并禁止向 Hyperhold Eswap `dm-*` 写入标准 `zram0/writeback`（消除 `Write-error on swap-device` 与 `WB_TODAY_MB` 虚报）。
- **【P0 适配】荣耀 MagicOS (`magicos`) 升格为第 6 大专属深度适配 ROM**：
  - 全链路识别 `ro.build.version.magic` / `com.hihonor.android.launcher`（`customize.sh` / `service.sh` / `check.sh` / `BallastPolicy.classifyRomAdaptation` / `ballast_probe.sh`），立刻停止误冻 `com.hihonor.hnpanpayservice`（荣耀支付/NFC）与 `com.hihonor.securitypluginbase`，将 `com.hihonor.android.pushagent` 纳入 `VENDOR_PUSH_BROKERS`，`com.baidu.input_hihonor` / `com.hihonor.secime` 纳入 IME 识别，`com.hihonor.hiboard` 纳入可选负一屏，`com.hihonor.appmarket` / `baidu.browser` / `awareness` / `searchservice` (`uid=1000`) 等纳入软笼与冷页压榨；
  - `collect_pkg_uids_with_clones_fast()` 增补荣耀平行空间/应用分身 **User `128`**（实测 `uid=12810252` 双开微信）。
- **【跨机型通用大户子进程压榨】**：`classify_idle_subproc_sig()` 与 `trim_idle_isolated_webview_subprocs()` 新增支付宝 `:lite*`（小程序分级 `adj 250..899` 无损 `MADV_PAGEOUT`，`adj>=900` 清理，`:push` 绝对豁免）与 `:gpu_process`/`:sandboxed_privilege_process`（化解实测支付宝 3.27 GB PSS 虚胖）、酷安 `:xg_vip_service`（146 MB）、QQ `:gameservice`（72.3 MB）、夸克 `sandboxed_process*`（162 MB）与荣耀浏览器 `:swan*`（79 MB），并打通克隆 UID 子进程清理。
- **【ColorOS 15 `memcg-v1-soft` 补齐分身 999 与潘塔纳尔（`RMX3850`）】**：`apply_memcg_v1_soft_cages()` 纳入 `k_cage_pantanal` 并通过 `collect_pkg_uids_with_clones_fast()` 遍历分身 UID（直击 999 分身 545 MB `com.oplus.metis` 与 114 MB `com.oplus.aiunit`），增补 `com.oplus.ota` 冷页目标。
- **【Linux 6.18 HyperOS 4.0 临时 Root & 玄戒 XRing O3 专属优化（`madrid` / `yingtian`）】**：
  - `start_temp_root.sh` 启动备份并关闭 THP（`[always]` → `never`，停止时无痕还原），修复 Linux 6.18 `[FAIL] 透明大页未关闭`；
  - 将临时 Root 亮屏安全动态 `process_madvise` 压榨同步扩展至 `per-pid` Cgroup v2（化解 `madrid` 面对 4.33 GB `Inactive(anon)` 仅压 23 MB ZRAM）；
  - 保护小米 18 Pro Max 背屏 `com.xiaomi.subscreencenter` 与小米平板 9 Pro Max 工作台桌面 `com.xiaomi.cadlauncher` / `com.xiaomi.cajlauncher`；细化 `com.miui.securitycenter:ui`（UI 豁免）及 `com.miui.securitycenter.power` / `com.miui.securitycore.remote` / `com.xiaomi.mi_connect_service`（`uid=1000` 64MB 软笼）；`coexist_perf_regex` 纳入玄戒 `xrs_o3_native`；
  - `SeasonalOverlayView` 增加 30/45fps 帧率节流与高分平板粒子上限，彻底化解高刷大屏 `RenderThread` 27–34% CPU 告警；修缮 `ballast_probe.sh` Top-5 `cmdline` 短命进程报错并增补 Hyperhold `eswap` 节点采集。
- **【完美适配认证机型扩至 13 款】**：新增 **荣耀 Magic6（`BVL-AN00` / `HNBVL-AN00`）**、**realme（`RMX3850` / `RE5C39L1`）**、**Xiaomi 18 Pro Max（`M154FF` / `madrid`）** 与 **Xiaomi Pad 9 Pro Max（`M367FC` / `yingtian` · 玄戒 O3）**。

## Nitrogen_r4 (versionCode 1028) — OPPO PMW110 (OP659BL1 / 天玑 9500 MT6993 / ColorOS 17) 实机深度压榨与硬件 EZRAM 兜底
- **【流媒体臃肿子进程压实】**：`classify_idle_subproc_sig()` 流媒体分支新增精准 `:bm` 后缀与 `:diskclean`（永久 Root 下 `adj>=600` 安全清退、`adj 250..599` 无损 `MADV_PAGEOUT`；临时 Root 全程无损 `MADV_PAGEOUT`），直接压实抖音 `com.ss.android.ugc.aweme:bm`（216.9 MB PSS）与 `:diskclean`（197.5 MB PSS），合计可直省 ~350–414 MB PSS。
- **【小布助手 & ColorOS 17 系统大户无损瘦身】**：
  - `is_safe_oem_cold_target()` 新增 `com.heytap.speechassist`（保留白名单不冻不杀，K2 在非前台/非麦克风采集/非活跃传感器态无损 `MADV_PAGEOUT`，化解 536.2 MB PSS 闲置膨胀）；
  - 补齐 `com.oplus.battery` / `com.oplus.battery:ui`（`uid=1000` 96MB 软笼 + `is_ui_capable_uid1000_pkg` 前台 `adj=0` 豁免）、`com.coloros.colordirectservice`（275.5 MB RSS 小布识屏）与 `com.coloros.ocrscanner`（`cage_64_bg` + 冷页压实）。
- **【移植输入法与跨品牌手表生态防误杀】**：全栈策略（`is_known_ime_pkg` / `core_guard` / `default_whitelist` / `transient_overlays` / `cage_160_bg` / `coloros.protected` / `lsp.core_protected` / `tombstone_daemon.sh`）纳入 `com.op1us.keyboard`，并同步将 `com.vivo.health` 加入 `lsp.core_protected` 防跨品牌穿戴常连受干扰。
- **【天玑 `mtk_zram` 硬件 EZRAM 第 3 级兜底】**：`service.sh` 补充 `/proc/meminfo` `Ezr > 0` 检测，在无 `ezram_feature` / `comp_mode` 的天玑 6.12 内核上依旧 100% 识别并原地保留零 CPU 硬件 LZ4（实测 2.92x 压缩率）。
- **【认证机型扩至 9 款】**：`BallastPolicy.CERTIFIED_DEVICES` 新增 **OPPO `PMW110`（`OP659BL1` · 天玑 9500 · ColorOS 17）**，完美适配名录增至 9 款。

## Nitrogen_r3 (versionCode 1027) — realme RMX3888 (RE5C37) & OnePlus PLQ110 (OP6113L1) ColorOS 17 实机压榨与临时 Root 深度补强
- **【多开 998/997/996 分身全打通】**：`collect_pkg_uids_with_clones_fast()` 扩展至 `{999, 998, 997, 996, 950, 150, 10}` 并扩充全链路 UID 缓冲至 12 槽，一次性覆盖三开/多开微信与 QQ 分身（如 `RMX3888` 实测 `uid_10358` + `uid_99910358` + `uid_99810358` 三实例 1.28 GB Anon 的同步冷页回收、微信 `:push` 热集瘦身、冻结与解冻）。
- **【QQ 臃肿下载/空间子进程精准瘦身】**：`classify_idle_subproc_sig()` 新增 `com.tencent.mobileqq:TMAssistantDownloadSDKService`、`:qzone` 与 `:openSdk`（永久 Root 下 `adj>=600` 安全清退、`adj 250..599` 无损 `MADV_PAGEOUT`；临时 Root 全程无损 `MADV_PAGEOUT`；`:MSF` 推送红线严格豁免），直接化解 `PLQ110` 实测单子进程白占 538.6 MB Anon 的痛点。
- **【临时 Root + UID-only Cgroup v2 亮屏压榨补盲 & `kswapd_swappiness` 同步】**：
  - 从 `apply_memcg_v1_soft_cages()` 抽出 `apply_v1_dynamic_madvise_pass()`，使临时 Root 在 ColorOS 17 UID-only Cgroup v2 上也能安全运行亮屏动态后台压实（严格门控：亮屏 + `thermal<2` + 非抖动 + 上限 8 个 + 64–96MB `MADV_PAGEOUT`/`MADV_COLD` + 跳过 IM/支付/白名单/`uid=1000`/OEM，彻底消除 `COLD_RECLAIMS=0` 盲区）；
  - `start_temp_root.sh` 同步备份、写入并优雅还原 ColorOS `/proc/oplus_mem/swappiness_para` 与 `/proc/oplus_healthinfo/swappiness_para` 的 `kswapd_swappiness`，消除原厂 `kswapd_swappiness=90` 拖后腿；`check.sh` 同步展示 `kswapd=` 实时读数。
- **【ColorOS 17 策略与大户精修】**：
  - `policy/packages.json` 全量收录 `com.sukisu.ultra`（`core_guard`、`default_whitelist`、5 ROM `protected` 及 LSPosed `CORE_PROTECTED_PKGS` 同步纳入 `me.weishu.kernelsu` / `com.sukisu.nova` / `com.sukisu.ultra` / `com.resukisu.resukisu`）；
  - 将 `com.coloros.filemanager` 由 `cage_96_always` 拓宽至 `cage_160_bg`（消除实测 `high_events=1336` 节流）；
  - 新增 `vendor.qti.frameworks.utils`（`uid=1000` 64MB 软笼 + 冷页目标）、`com.oplus.dmp`（临时 Root/未禁用态冷页目标）与 `com.coloros.codebook`（`adj>=700` 无损冷页目标）。
- **【认证机型扩至 8 款 & `zstdn_o` 说明】**：`BallastPolicy.CERTIFIED_DEVICES` 新增 **OnePlus `PLQ110`（`OP6113L1` · SM8750 · ColorOS 17）** 与 **realme GT5 Pro `RMX3888`（`RE5C37` · SM8650 · ColorOS 17）**，完美适配认证机型增至 8 款；补齐 `zstdn_o` ZRAM 算法中文说明。

## Nitrogen_r2 (versionCode 1026) — OnePlus PLZ110 / ColorOS 17 / Android 17 实机深度适配与双开分身全打通
- **【P0 修复】根除 `ballast_selftest.c` `1076` 误报（消除全机型 `check.sh` 假 `[SKIP] Pure-C 原生引擎未启用`）**：`run_v695_selftest()` 在测试 `init_kernel_epoll()` 后正确关闭并重置 `g_rt.epfd = -1`，修复 `Carbon_r5` 以来实机执行 `--test-*` 必返 `1076` 的回归；同步将 `MAX_PROC_SNAP` 从 `1536` 扩至 `2048` 适配 Android 17 1,100+ 任务数。
- **【P0 适配】Android 17（SDK 37）两大系统框架 Hook 修复**：
  - `AmsCachedLock`：反射字段缓存 + 动态扫描兼容 Android 17 `ActivityManagerConstants` 改名字段（`MAX_EMPTY_TIME_MILLIS` / `mMaxEmptyTimeMillis` / OEM 变体），并补挂 `updateMaxEmptyTimeMillis`、`updateConstants` 与构造入口，彻底消除 `W4(NoSuchFieldError)`，将 ColorOS 17 默认 `3600000000ms`（1000 小时）空进程滞留重新锁回 `900000ms`（15 分钟）；
  - `ScreenState`：建立 Android 12–18 三层兼容链（`PowerManagerService` → `PowerGroup.wakeUpLocked/sleepLocked/dozeLocked/setWakefulnessLocked` → `Notifier.onGlobalWakefulnessChangeStarted`），彻底消除 Android 17 `SKIP:no_method`。
- **【P0 压榨】双开分身（User 999 / Dual Messenger 950 / Secure Folder 150 / Work Profile 10）全链路覆盖 + 微信 `:push` 无 `memory.reclaim` 温和瘦身**：
  - 新增 `compute_clone_uid_for_user()` 与零 `/proc` 扫描的 `collect_pkg_uids_with_clones_fast()`，一次性打通 `reclaim_wechat_push_cold_pages`、`reclaim_pkg_anon`、`freeze_pkg_procs`、`unfreeze_pkg_procs`、`kill_bg_pkg_procs` 与 `set_pkg_mem_high_bytes`（解决双开微信/双开 QQ 999 分身漏压、漏清退、漏冻结）；
  - `reclaim_wechat_push_cold_pages()` 新增 Tier 2 受控预算 `process_madvise(MADV_PAGEOUT)`（`compute_wechat_push_madvise_budget_bytes()`：28MB 热集保底、单次上限 64MB、300s 冷却、绝不冻结不套软笼），解决 ColorOS 17 / OriginOS / OneUI 无 per-PID `memory.reclaim` 时双开两枚 `:push` 白占 345 MB 的顽疾。
- **【P1 深度适配】OnePlus `PLZ110`（`OP64DDL1`）收录认证机型 #6 + ColorOS 17 专属大户压实**：
  - `BallastPolicy.CERTIFIED_DEVICES` 新增 OnePlus `PLZ110`（`OP64DDL1` · SM8850 · ColorOS 17），完美适配机型扩展至 6 款；
  - `policy/packages.json` 与 C 端新增 `com.oplus.securitypermission`（`uid=1000` 64MB 软笼 + `is_ui_capable_uid1000_pkg` 前台 `adj=0` 豁免），新增 `is_cached_oem_ui_cold_target()` 统一覆盖 `com.coloros.gallery3d`、`com.oplus.screenshot` 与 `:edgelighting`（仅 `adj>=700` 无损冷页压实）；`【前台静默护航】` 日志改为精准打印多窗内实际命中护航的游戏/相机包名。
- **【P1 探针修复】`ballast_probe.sh` 4 处 Android Toybox 兼容修复**：`\s` → `[[:space:]]`（修复 `conf` 输出为空）、`ls -l` `$9` → `$NF`（完整列出 `uid_X` 33 个节点名）、`grep -c || true`（消除双零 `0\n0`）、精准识别 `uid-mem+pid-freeze` 拓扑及 Oplus 厂商节点并消除 Top 5 `memory.events` 报错刷屏。

## Nitrogen_r1 (versionCode 1025) — 全新大版本首版：一体包内置 APK、三段式 120Hz 引导与 9 章节深度适配探针
- **刷入一体包（内置正式签名版 LSPosed APK）**：刷机包直接内嵌与独立版字节一致的 v1/v2/v3 签名 APK（`apk/Ballast_LSPosed.apk`），首次安装与“沿用配置极速升级”均支持音量键自主选择安装/覆盖更新或跳过；采用 `cmd package / pm install -r -S` 三段式 SELinux 安全流式安装，兼容 Recovery 预约开机后一次性安装，受阻或签名冲突时自动导出至 `/storage/emulated/0/Download/`。
- **App 三段式首次启动向导 & 120Hz 传送门动效（跨大版本自动触发 + 「进阶」底部一键重播）**：
  - **阶段一「适配与权限检测」**：实时并发探测 6 项指标（机型/ROM 适配、内核能力与引擎适配、KSU 守护、LSPosed 桥接、独立线程 Root `su`、应用列表权限），受限项支持直达系统设置返回自动复检；
  - **阶段二「完美适配机型检测」**：内置 5 款实机诊断报告校准的完美适配名录（OPPO Find X9 Pro `PLG110`、REDMI Turbo 4 Pro `25053RT47C`、Redmi K60 `23013RK75C`、vivo/iQOO `V2507A`、Galaxy S23 Ultra `SM-S9180`），命中则高亮认证直通「继续」，未命中则在「继续」下方提供一键 **「深度适配」** 采集按钮；
  - **阶段三「`「 Ballast 」` 一切准备就绪 + 120Hz 传送门破屏」**：复刻 OriginOS Ocean 同款珊瑚红 `#FF4F68` 7 层 3D 阶梯残影 `「` `」` 爆裂展开，衔接 ColorOS 15/16 皇家蓝圆钮破屏与 `2.38x → 1.00x` 主界面景深着陆；动画期临时锁定同分辨率最高刷新率（120/144Hz）并消除整屏 `saveLayer`，结束后自动释放零静态功耗。
- **全量 9 章节 Markdown 深度适配诊断探针 (`ballast_probe.sh`)**：100% 对齐 9 章节内核与内存诊断规范（`/proc/cmdline`、Slab Top 8、GPU/DMA-BUF、`zram0/comp_mode`、全品牌专项节点、Cgroup `uid-only`/`uid+pid`/`v1` 与 `in_active_bg` 排查、UID→包名软笼清单、单次 `awk` Top 25 精细表与 `uid=1000` Top 10、默认桌面/输入法、日志去重与 9 项内核能力矩阵 + 一句话结论）；默认及 App 按钮 100% 纯只读，手动传入 `--with-compact` 支持永久 Root 受控 T0/T1/T2 漂移对比。
- **完整继承 `Carbon_r6` 内核与框架全量升级**：`memory.reclaim` `-EAGAIN` 语义修复与 `swappiness=200` 探测、0ms 极速解冻与单常驻 `pthread` 分块回收 Worker、LSPosed 零锁 I/O 异步 `thaw_req` 生命周期唤醒桥、`workingset_refault_anon` + PSI AIMD 单应用闭环、统一数据目录 `/data/adb/ballast/`。

## Carbon_r6 (versionCode 1024) — 极速解冻、内核 `-EAGAIN` 语义修复与单应用 AIMD 闭环精修版
- **【P0 修复】`memory.reclaim` `-EAGAIN` 部分回收语义与零穿透防线**：新增 `write_mem_reclaim_raw()` / `write_mem_reclaim_fast()` 在 `close()` 前完整保留 `errno`，将内核部分回收返回的 `-EAGAIN` 正确判为“本轮已尽力完成”（推进 WSS 轮次与 10s UID 冷却，按 `memory.current` 差值准确记录实回收 MB），并以 `saw_pid_reclaim_node` / `saw_rec_node` / `saw_pnode` 硬门控彻底杜绝 `reclaim_pid_smart_ex_opt`、微信 `:push` 热集瘦身与 `ballast_zram.c` 穿透回退到全量 `/proc/<pid>/reclaim` `"anon"`；同时支持 Linux 6.8+ `memory.reclaim` `swappiness=200` 懒探测与 `EINVAL` 缓存回退（能力位图新增 `rec_swp`）。
- **【P1 升级】0ms 极速解冻与单常驻 `pthread` 分块回收 Worker**：移除切应用解冻前硬编码的 80ms/50ms `nanosleep`，并将 `top_changed` 解冻/解笼提前到 WSS 与 K2 周期任务之前；新增纯值管道 IPC 的单常驻 `pthread` 后台 Worker（保持单 PID 不破坏脚本/信号、零 `binder` 继承问题、零锁竞争），将 WSS 与 K2 大批量回收按 32–64MB 小块下沉，一旦 `_Atomic fg_gen` 前台代数变化立刻中断让路；新增 `THAW_LAT_LAST_MS`/`THAW_LAT_MAX_MS`/`THAW_SAMPLES`/`WORKER_ABORTS` 实时观测。
- **【P1 防脑裂】C 守护核验 + LSPosed 零锁 I/O 异步 `thaw_req` 生命周期唤醒桥**：严格维持 C 守护为唯一 `cgroup.freeze` 写入者；C 守护在 WSS 与心跳微解冻前核验内核真实冻结态，自动摘除已被系统解冻的进程防反向误冻；LSPosed 侧通过纯内存冻结集 + `sIoHandler` 异步写 `/data/system/ballast/thaw_req`（息屏 `inotify` 同样秒唤醒），在合法 `startService`/`bindService`/`ContentProvider`/`ActivityRecord` 唤醒时原子通知 C 守护解冻抬笼；并在 `lsp_status` 新增只读 `CACHED_OPT_USE_FREEZER` 探测字段。
- **【P2 升级】`workingset_refault_anon` + Cgroup PSI 停顿驱动的单应用 AIMD 闭环**：解冻 10s 切回学习优先采样 Cgroup v2 `workingset_refault_anon`（UID-only 自动去重防翻倍）与 `memory.pressure` `some total=` 微秒增量，仅在 Cgroup v1 回退 `majflt`，并按真实 `sysconf(_SC_PAGESIZE)` 归一化兼容 16KB 页机型；以每应用 AIMD `depth_pct (25%..100%)` 取代粗暴二元冷却锁（高回填快速减半、安静切回缓慢加深）。
- **刷入一体包内置 LSPosed APK（音量键一键装/更）**：将正式 v1/v2/v3 签名版 `Ballast_LSPosed.apk` 直接合入 `Ballast_Carbon_r6_Unified.zip`（`apk/Ballast_LSPosed.apk`）；刷入时自动检测本机已装版本与 LSPosed 框架状态，无论首次安装还是“沿用配置极速升级”，均由音量键自主选择安装/覆盖更新或跳过；采用 `cmd package / pm install -r -S` 流式安装彻底绕过 Android 11–17 SELinux 对 `/data/adb/` 的读取限制，支持 Recovery 刷入自动预约开机后一次性安装，安装受阻或签名冲突时自动导出至 `/sdcard/Download/` 并清理模块内副本。
- **回归测试补强**：`test_host_c_logic.py` 新增 17 条本地原生 C 断言（总计 172 条），`test_shell_offline.py` 新增内置 APK 三段流式安装/临时清理/签名冲突导出离线回归（总计 65 条），`ballast_selftest.c` 新增 `--test-carbon-r6` 回归与 `Carbon_r6` 探针，`BallastPolicyTest` 新增 `thaw_req` 格式化与非法包名拒收测试。

## Carbon_r5 (versionCode 1023) — 极净统一目录收口、ELF `.bss` 瘦身与跨进程告警打通版
- **统一运行与配置目录 `/data/adb/ballast/`**：将原先散落在 `/data/adb/` 根目录的全部 31 项模块配置、日志、运行态、缓存、锁、备份快照（`original/`）与评测目录（`metrics/`）统一收口至 `/data/adb/ballast/`；`common.sh` 新增 `ballast_migrate_legacy_data_dir()`（拒跟符号链接、冲突列表按行去重合并、目录安全合并），`customize.sh` / `post-fs-data.sh` / `service.sh` / `action.sh` / `start_temp_root.sh` / `switch_zram_alg.sh` / `uninstall.sh` 全链路自动无痛迁移，老版本升新后 `/data/adb/` 零残留；C 守护、WebUI 与 APK 同步切换并保留只读向后兼容回退。
- **C 守护 `.bss` 零占位瘦身（-200 KB）**：将 `g_cfg`/`g_ar`/`g_br`/`g_rt` 四个领域封装结构体回归 `.bss` 零初始化，并在 `main()` 入口统一调用 `ballast_init_default_state()` 初始化非零默认值，消除重构引入的 ~199 KB `.data` 磁盘膨胀，`ballast_daemon` 回归 ~376 KB 精简体积（运行态语义 100% 等价）。
- **ColorOS 桌面 Hook 跨进程警告上报**：`ColorOsLauncherMemHook` 通过 `ACT_LAUNCHER_READY`（带 5s 节流与 `warn_class` 字段）将桌面进程异常桥接回 `system_server` 并记入 `HookDiagnostics.recordWarnClass("ColorOsLauncherMem", ...)`，使 App「Hook 健康自检」与 `check.sh` 可实时看到桌面侧警告。
- **回归测试补强**：`test_shell_offline.py` 新增统一目录迁移、列表去重合并与卸载全清理沙箱回归；`BallastPolicyTest` 与 `ballast_selftest.c` 补齐 `Carbon_r5` 路径、初值与跨进程警告断言，新增 `--test-carbon-r5` 探针。

## Carbon_r4 (versionCode 1022) — 可观测性与主机单测收口版
- **App 内置「Hook 健康自检」液态玻璃可视化面板**：在「进阶」页系统框架增强顶部新增「Hook 健康自检」状态行，同时支持在「基础」页顶部的 `LSP xx Hook` 胶囊一键点开详情；按 `异常 → 按需跳过 → 运行正常` 分组呈现全部 12+ 系统 Hook 挂载状态与中文说明，支持一键复制完整报告 + 原始 `HOOK_DIAG`。
- **Host C 离线单测单源覆盖补齐**：将 8 桶 `smaps` VMA 分类器（含 JIT 优先于 `[anon:dalvik-` 与扩展名边界判定）及 Recents `DEEP_BG` 快速冻结延迟核心（含 2s 安全下限、手动延迟/白名单/IM支付/传感器/`bg_deny` 全护栏）下沉至零 libc `ballast_core_logic.h`，由 ARM64 守护与 PC 端 x86_64 宿主单测共享同一份真源（`test_host_c_logic.py` 新增 30 条实时本地 C 断言，总计 152 条）。
- **审计收口与版本对齐**：修正 `MainDialogsController.java` 注释笔误，新增 `--test-carbon-r4` 探针（100% 向后兼容 `--test-carbon-r3` 及全部历史探针），`BallastPolicyTest` 补齐 `HookDiag` 解析/分组/格式化全分支回归测试。

## Carbon_r3 (versionCode 1021) — 极净模块化瘦身重构版（零行为改动）
- **纯 C 引擎 7 → 11 正交子模块**：`ballast_reclaim.c` 拆分为 `ballast_reclaim.c` + `ballast_cage.c` + `ballast_zram.c`；`ballast_main.c` 拆分为 `ballast_main.c` + `ballast_bridge.c` + `ballast_cli.c`（历史 `--test-*` 链折叠为静态表查找）；`-O3 -flto` 产物与 `Carbon_r2` 字节级等价（372,096 B），全树唯一 `opendir("/proc")` 保持不变。
- **Java LSPosed & UI 11 → 15 精简类**：`BallastHookEntry.java` 拆分为 `BallastHookEntry` + `SettingsBridgeServer` + `SystemGuardHooks`；`MainActivity.java` 拆分为 `MainActivity` + `BallastWidgets` + `MainDialogsController`；`javac -Werror` 零警告。
- **Shell 复用收拢（零新增文件）**：`customize.sh` 与 `service.sh` 重复的包缓存、前台判定、AppOps 放行/限制与微信三系统推送保活收拢至 `common.sh`，保持 17 脚本清单与全部离线回归 100% 通过。

## Carbon_r2 (versionCode 1020) — 深度审计加固与退步根治版
- **【P0 修复】多进程音频/定位/VPN 与双开安全自愈**：`SensorGuardHooks` 改用 `WeakReference<IBinder>` 追踪定位/浮层 Binder，`appDiedLocked` 仅触发防抖异步死 Binder 清理（`!isBinderAlive()`），彻底杜绝主 UI 进程被 LMK 回收时误清 `:play`/`:locationservice`/`:service` 活跃护栏与跨用户双开冲突。
- **【P1 修复】`lsp.conf` 零覆写 12 键启动合并**：`BallastPolicy.parseLspConfIntoSpec` + `mergeBootLspConf` 完整解析含 `RAM_TIER`/`FREEZE_DELAY`/`FREEZE_DELAY_MODE`/`CAGE_GRACE_SEC` 在内的全部 12 键，严格区分 `XSharedPreferences` 加载态与 Direct-Boot 兜底，不覆写 `action.sh`/KSU 刷机配置，不复活已清空的 `USER_WHITELIST`。
- **【P1 修复】锁安全 Recents `DEEP_BG` 闭环**：改挂 `ActivityTaskSupervisor.removeTask`（已持有 `mGlobalLock` 且直接获 `Task` 对象），严格过滤显式最近任务划掉（`killProcess && removeFromRecents && remove-task/recent`），绝不误伤 `finishAndRemoveTask()` 支付/登录跳板；C 端统一 `compute_pending_q_eff_delay()` 遵循手动延迟与全量白名单、保留 2s 安全下限并唤醒亮屏 `epoll`（息屏 0 唤醒）。
- **【P1 修复】Android 12–16 精确 `WMS.relayoutWindow` 参数定位**：基于缓存的声明参数类型查找 `WindowManager$LayoutParams + 3`（Android 12 索引 6，Android 13–16 索引 5），根治 Android 12 误读 `requestedHeight` 的隐患。
- **【P2 完善】全量 Hook 诊断、8 桶 `smaps` JIT 归因与前端接入**：`HookDiagnostics` 覆盖全部 12+ Hook 并打通至 App JSON 诊断与 `check.sh`；修复 `[anon:dalvik-jit-code-cache]` 误入 `JAVA_HEAP` 与已退出 PID 空行，App 体检页与 WebUI 均直接接入 `top-mem --detail --json`；修复 `ballast_sysfs.c` / `bridge_restorecon()` `SIGCHLD` 恢复顺序与残余 `grep -qx` 字面量匹配。

## Carbon_r1 (versionCode 1019) — 新大版本
- **LSPosed Java Hook 模块化**：拆分 `SensorGuardHooks.java`、`OemKillGuardHooks.java`、`ColorOsLauncherMemHook.java`、`HookDiagnostics.java`。
- **Matrix 风格生命周期与可见性护栏**：旧项驱逐、`onProcessDied` 自愈、`WMS.relayoutWindow` O(1) 浮层可见过滤、`removeTask` 事件驱动 `DEEP_BG`（120s TTL）。
- **按需 8 桶内存归因**：新增 `ballast_daemon top-mem --detail [--json]`（Java/Native/Code/Stack/Graphics/Other/Swap/dmabuf）。
- **稳态与安全加固**：`waitpid(-1, NULL, WNOHANG)` 回收子进程、`grep -Fqx/-Fvx`、freezer v1 `THAWED` 卸载清理、`gen_policy.py --check`、`read_bridge_file` EINTR 循环、`cgroup.procs` 路径去重。
- **100% 保留 Boron_r2 多窗/分屏全链路修复**：ColorOS `pscanvas`/`contentportal`/`thirdkit`、HyperOS `barrage`/`thirdappassistant`、OriginOS `video.floating`/`singularity` 及 OneUI/Flyme 多窗核心包永久保护与升级热自愈；LSPosed `PAUSED` 保活 + `foreground` cpuset 亮屏监听即时解冻。

## r3-fix2 增量说明

### 闭环回收 (Adaptive Reclaim)
- 守护每 20s 读取全局 `/proc/vmstat`（pswpin、workingset_refault_anon/file）与 `/proc/pressure/memory`，以滞回步进方式调节回收偏置（-30 ~ +10，叠加到原固定回收比例上，最终限定在 40% ~ 95%），并同步缩放 K2 冷页单进程步长（基准 96MB，范围 40% ~ 150%）。
- 抖动（PSI some ≥ 10、full ≥ 2、anon 回填 ≥ 8MB/s 或 swap-in ≥ 32MB/s）立即退让并暂停冷页压实；仅在平稳且可用内存低于目标时逐步收紧，每次调节后至少等待 2 个周期。
- 仅依赖全局指标，Cgroup v1 / v2 通用；临时 Root 模式不启用。
- 配置项（`/data/adb/ksu_mem_opt.conf`）：`ENABLE_ADAPTIVE_RECLAIM`（默认 1）、`AR_PSI_HI`、`AR_PSI_LO`、`AR_REFAULT_HI_KBPS`、`AR_REFAULT_LO_KBPS`、`AR_TARGET_AVAIL_PCT`（默认按档位 30/33/36）。

### 评估工具 `ballast_metrics.sh`
- `snap` / `watch`：采集可用内存、P10/P50、回填与 swap-in 速率、PSI、lmkd 查杀、低内存退出等指标到 `Ballast_metrics.csv`。
- `bench`：预热 → 等待 → 切回，测量热启动耗时写入 `Ballast_bench.csv`。
- `ab on|off`：一键切换闭环回收，用于 A/B 对比。
- `ballast_daemon status` 与 `status --json` 同步新增闭环回收与可用内存分布字段。

### r3-fix3：闭环与软笼联动
- 闭环回收检测到抖动时，所有未冻结应用的 `memory.high` 软笼临时放开到 max；偏置为负时软笼按比例放宽（-30 时 ×1.9）。已冻结应用不受影响。
- 正在运行的可感知后台应用（音乐、导航、前台服务，adj 101~200）不再设置 `memory.high`，避免被内核限速；`CAGE_PERCEPTIBLE_EXEMPT=0` 可恢复旧行为。
- 开机后前 5 分钟闭环只放松不收紧。
- 开机冷页换出改为 10 分钟后异步执行，闭环报告抖动时跳过；`BOOT_COLD_RECLAIM=0` 关闭，`BOOT_COLD_RECLAIM_DELAY` 调整延迟秒数。
- `check.sh` 与 WebUI 新增闭环回收状态显示。

### r3-fix4：使用热度表 + 冷门应用 COMPLETE + 冻结工作集回收
- **使用热度表**：LSPosed 端在应用回到前台时按“会话”计数（同一应用间隔 10 分钟以上才算新会话），按半衰期 48 小时衰减，每分钟最多批量写一次 `/data/system/ballast/app_usage`（只记录包名、热度和最近使用时间，卸载模块时删除）。守护每 30 秒检查一次是否更新。
  - 高频应用（热度 ≥ 3.0）：K2 冷页只做温和 MADV_COLD、步长减半，切回更快。
  - 冷门应用（热度 < 1.5）：冻结满 30 分钟后 K2 深度 PAGEOUT（步长 ×2.5，上限 256MB）。
  - 不在表里的应用保持原有行为。`ENABLE_USAGE_HEAT=0` 关闭。
- **冷门应用冻结前 COMPLETE**：冻结前先发 `TRIM_MEMORY_COMPLETE` 释放图形上下文，15 秒后再冻结；同一应用 5 分钟内只发一次。代价是下次打开需要重建渲染上下文。`ENABLE_COMPLETE_TRIM=0` 关闭。
- **冻结工作集分阶段回收**：支持 Per-PID Cgroup v2 时默认启用。冻结 2 分钟后从 64MB 起步，每轮至少间隔 5 分钟，最多 4 轮，单轮上限逐步升至 256MB；按 `inactive_anon × 有效回收比例` 执行 `memory.reclaim`，保留 ≥32MB。高频或高切回代价应用降低回收比例，内存紧张时提高比例，全局抖动、ZRAM 饱和和应用冷却期内暂停。可用 `ENABLE_WSS_RECLAIM=0` 关闭，`WSS_MAX_ROUNDS`（1–8）和 `WSS_RECLAIM_INTERVAL_SEC`（120–3600 秒）调整频率。
- `status` / `check.sh` / WebUI 新增“使用热度”一行。

### r3-fix5：安全加固
- `/data/system/ballast` 属主为 system。守护写 `ksu_state`/`frozen_pids`/`lsp.conf` 改为：`O_DIRECTORY|O_NOFOLLOW` 锁定目录句柄 → `O_CREAT|O_EXCL|O_NOFOLLOW` 建临时文件 → `renameat` 原子替换，不再跟随任何可被替换的路径。
- 读取桥接文件拒绝符号链接、FIFO 和设备文件（防重定向读取与守护卡死）。
- 守护读取 `lsp.conf` 时只接受 LSPosed 端的 12 个键，其余键（如 `BG_DENY_PKGS`）一律忽略。
- Shell（action.sh / service.sh）、WebUI、APK 的 su 兜底不再以 root 按路径 awk/mv/chown 改写桥接目录，统一调用 `ballast_daemon lsp-set KEY VALUE` / `lsp-put`（键白名单 + 值仅限 `[A-Za-z0-9._ -]`）。APK 兜底只在真正写入成功时才回报成功。
- 写应用私有镜像文件前校验其为应用 uid 拥有的普通文件。
- WebUI 写配置前做字符校验；`ballast_metrics.sh` 备用输出目录改为 root 私有的 `/data/adb/ballast_metrics`，并拒绝写入符号链接。

### LSPosed 作用域说明
- 只需勾选 **系统框架 (android)**；ColorOS 机型可额外勾选 `com.oplus.athena`。
- “设定储存空间”(`com.android.providers.settings`) 运行在 system_server 内，LSPosed 不允许单独勾选（勾选后会自动取消）。模块已不再声明它：桥接在系统框架作用域内安装，`SettingsProvider` 层改为在其实例挂载时延迟补挂。

### Beryllium_r1 新增机制 (m1)
- **查杀后立即回收**：限制列表清退、应急 OOMD 改用 `pidfd_send_signal` 发 SIGKILL，紧接 `process_mrelease` 让内核立即回收匿名内存 (5.15+，不支持时自动退回 kill)。子进程清理、厂商进程重置等路径也改用 pidfd 发信号，杜绝 PID 复用误杀。应急 OOMD 由 SIGTERM 改为 SIGKILL。`ENABLE_MRELEASE=0` 关闭立即回收。
- **切回代价学习**：解冻后 10 秒内统计主缺页增量，按应用记录 (EWMA)。代价 ≥ `SWB_HIGH_FAULTS` (默认 3000，约 12MB 换入) 的应用：K2 冷页降为温和、冻结工作集回收减半、不发 COMPLETE。检测到高切回代价后，默认 10 分钟暂停该应用冻结、主动回收和工作集回收。`SWB_COOLDOWN_SEC` 可设为 60–3600 秒，`ENABLE_SWB_LEARN=0` 关闭。
- **按热度挑选查杀对象**：应急 OOMD 在同档候选中优先冷门应用、最后才动高频应用，不修改 `oom_score_adj`、不干预 lmkd。
- **碎片感知规整**：息屏时每 5 分钟读 `/proc/buddyinfo`，高阶 (order≥4) 空闲页占比低于 `FRAG_LOW_PCT` (默认 20%) 才触发一次 `compact_memory`，最快 30 分钟一次。`ENABLE_FRAG_COMPACT=0` 关闭。
- **显存 / dmabuf 体检**：`ballast_daemon top-mem --gpu [--json]`，读取各进程 dmabuf fdinfo (按 inode 去重) 与高通 kgsl 每进程显存，仅在打开体检时执行。WebUI 新增“扫描显存 / dmabuf”按钮，APK 体检对话框同步显示。跨进程共享的缓冲会在每个持有者下重复计数。
- `status` / WebUI 新增“查杀与学习”统计行。
