# zwrt-g7615av5

GitHub Actions 在线编译 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 **ZTE ZXHN G7615AV5**（FTTR Wi-Fi 6 主网关，HW V2.0）固件。

**纯上游编译**：直接克隆上游 `next`，不注入 `files/`、不改任何源码，只用 `.config` 选择机型与插件。plain 版为上游默认配置 + 审计 2 包（不改任何源码、零补丁）；唯一例外是 full 版构建前临时套用 1 个 mac80211 编译兼容补丁（见下），上游修复后即移除。

## 机型信息

| 项 | 值 |
|---|---|
| Target | `zte / zx279133` |
| Profile | `DEVICE_zte_g7615av5` |
| SoC | ZX279133（双核 Cortex-A53）/ 512 MiB DDR3L |
| 存储 | 256 MiB SPI-NAND（16 MiB FIT kernel + 217 MiB 共享 UBI） |
| 光口 | Combo PON（XG-PON / GPON / 10G-EPON，GN28L95 BOSA） |
| 网口 | 1× 2.5G（RTL8226B）+ 3× 1G + 双 USB |
| Wi-Fi | MediaTek MT7916 DBDC Wi-Fi 6（mac80211/mt76 原生驱动） |
| 定位 | 上游标注已实测机型（FTTR 主网关） |

## 构建版本与工作流

只有一个工作流 `Build ZWRT G7615AV5`：用 **matrix 并行构建 plain 与 full 两个变体**（同一上游提交、同一次 run），全部编译完成后由唯一的 publish job 统一发布。

| 变体 | 内容 | Release tag |
|---|---|---|
| plain | 上游默认配置 + 审计插件（2 个包） | `zwrt-G7615AV5-<上游提交日期>-<sha>` |
| full | 额外编入 7 组插件（17 个包） | 同 plain（共用同一 tag / Release） |

两套固件**合并发布到同一个 Release**：plain 为原名，full 版文件名带 `-full` 后缀，可按需选刷。两个变体互不影响：某个变体失败时，已成功的变体仍会正常发布。

**plain 版** = 上游默认配置 + 仅 `luci-app-zte-audit` + `zte-audit` 这 1 组 2 个包（配置里除这两个包外与上游默认完全一致，仍生成 `initramfs.itb`；编译后校验 manifest 中包含这两个包，缺一即失败）。

**full 版额外编入的 7 组插件**（17 个包，都是上游树内置包，无 feed、无源码改动）：

- `luci-app-zte-iptv` + `zte-iptv-omcproxy` + `zte-iptv-msd` — ZTE IPTV（二层桥 / 组播代理 / MSD Hub）
- `luci-app-prism` — 轻量透明代理 + NPU TUN 直通
- `luci-app-flowproxy` — 流量分流
- `mcfast` — 组播入口 eBPF 快转
- `luci-app-lumen` — 轻量纯 C 边缘网关（DNS/DDNS/ACME/TLS 反代/中继）
- `luci-app-zmesh` + `zmeshd` + `zmeshd-ir` + `zmesh-ctl` + `zmesh-agent` + `prplmesh` + `prplmesh-helper` + `wpad-openssl` — 完整 Mesh 套件：ZMesh 控制面（原厂/零注入 EasyMesh / AiMesh / QWRT 纳管 / FTTR 零配置）、受控端微代理与 prplMesh EasyMesh R2 控制器/代理（完整版 wpad 提供 WPS / 802.11k-v-r / STA 模式）
- `luci-app-zte-audit` + `zte-audit` — NPU 协调 L7 行为审计（QUICv2 数据面 / SQM mark / 流式快照）

**临时补丁（仅 full 版）**：上游内核 7.3.9 移除了 `strncpy`，而 backports 6.18.67 的 `net/mac80211/trace.h` 仍在调用它，会导致 modpost 报 `symbol 'strncpy' undefined`。**仅 full 变体**构建前会把仓库内 `patches/442-mac80211-trace-use-strscpy.patch` 拷入上游 `package/kernel/mac80211/patches/build/`（quilt 自动应用，把该调用改为 `strscpy`）；plain 变体不做任何补丁，保持纯上游。这是唯一一处非上游内容，上游修复后删除即可。

full 版为支持 eBPF（mcfast）额外启用宿主 LLVM 工具链（不再启用内核 BTF）；
编译后会校验 manifest 中 17 个包全部进镜像，缺一即失败。

注：该机型上游默认已含 `zte-fttrd` + `luci-app-zte-fttr` + `zmesh-agent` + `wpad-openssl`（FTTR/Mesh/Wi-Fi 标配）；plain 版保留上游默认，full 版另加 `luci-app-zmesh` + `zmeshd` + `prplmesh` 等 Mesh 控制端与界面（17 个包清单中 `zmesh-agent`、`wpad-openssl` 与上游默认重合）。

## 触发方式

- **Actions → 选工作流 `Build ZWRT G7615AV5` → Run workflow**，一次触发构建 plain + full 两个变体
- 编译成功后**自动发布到 Releases**（tag 见上表），同名 tag 重复构建会覆盖资产
- `tag` 输入可选：留空自动生成（日期取上游 commit 的 UTC 日期；由 prepare job 统一解析一次，所有变体共用），填了则用你的 tag
- 修改 `.md` 或工作流文件本身不会触发构建
- 工作流内分三个 job：`prepare` 解析上游提交并预检 feed pin → `build`（matrix: plain / full）并行编译 → `publish` 一次上传所有已成功变体的 zip、生成 notes；只保留最新 **3 份** Release（按 Release 实际发布时间清理，自定义 tag 的 Release 也计入）

## 产物

同时出现在 **Releases** 和 Actions artifact（保留 30 天）里，**每个变体一个压缩包（`*.zip`）**：

- `*squashfs-sysupgrade.zip` / `*squashfs-sysupgrade-full.zip` — 网页升级（保留配置刷写）；full 版带 `-full` 后缀
  - 压缩包内含：`*squashfs-sysupgrade*.bin`、`*initramfs.itb`（**仅 plain 版提供**）、`*.manifest`、`profiles.json`、`sha256sums`
- 解压后在该目录执行 `sha256sum -c sha256sums` 即可校验固件、manifest 与 profiles.json（`sha256sums` 按最终文件名重新生成）

Release notes 含版本说明（ZWRT 版本 / ImmortalWrt 基线 / 内核）、插件信息（plain 含 2 个审计包、full 含 7 组共 17 个包，按实际发布的变体动态生成）与压缩包 sha256 校验值。

Actions artifact 名为 `zwrt-G7615AV5-{plain,full}-<上游短 SHA>`，Release tag 为 `zwrt-G7615AV5-<上游提交日期>-<上游短 SHA>`。

## 刷机红线

TTL 刷机教程与分区说明见上游 [`docs/README.md`](https://github.com/fxfall/ZWRT/blob/next/docs/README.md)。
本仓库只负责编译，**不保证**刷机安全性；首次刷写务必先 TTL/TFTP 引导 `initramfs.itb`，确认 PON 注册、Wi-Fi 与网口正常后再写 flash。

## 注意

- 免费 runner（2 核 / 14 GB 可用）单次编译约 1–1.5 小时，`timeout-minutes: 355`。
- `dl/` 与 `.ccache` 均做了 actions/cache（ccache 上限 2G，`dl` 与 `ccache` 均按机型+变体分组，同变体复用缓存），第二次起编译明显变快；发布阶段会自动清理旧缓存，按分组各保留最新 1 份。
- 本仓库不保存任何账号密码，属于纯公开构建配置。

## 补发 Release

若某次构建成功但发布步骤失败/被跳过，用 `Backfill release from artifact` 工作流：
需填写 4 个必填项：该次 run 的 **run id**（不是 run number）、Release tag、机型展示名 `device_label`（如 `G7615AV5`）、机型代号 `device`（如 `zte_g7615av5`），runner 会把那次 artifact 直接发成 Release。
上游 `sha` / 版本号优先取自产物里的 meta JSON；若目标 Release 已存在，会先拉取其现有资产再重写 notes，不会丢掉另一变体的记录（发布 job 仍持有 `publish-zte_g7615av5` 锁，与补发流程共用，避免并发写）。
