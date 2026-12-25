# RTL9617C builder（PT1570-H10-CU 固件构建）

独立构建仓库：**只放定制件，不放 OpenWrt 源码**。源码在 Actions 里从自己的 fork
`hanley520/rtl9617c-immortalwrt` 按 `SOURCE` 固定 SHA 拉到 `openwrt/` 子目录，再用本仓库的文件单向覆盖。
这样上游随便更新、fork 随便 Sync，**本仓库永不产生同步冲突**。

## 文件清单

| 路径 | 作用 |
|---|---|
| `.github/workflows/build.yml` | 构建 workflow。① clone 源码并 checkout `SOURCE` 固定 SHA 到 `openwrt/`；② 覆盖 config/feeds；③ apt 403 删微软源；④ **产物平铺**（不套 tar.zst）；⑤ **ccache 缓存**（restore 绑 fork 源码 sha，key 末尾 `run_id`）；⑥ Rust 工具链（pon-control 必需）+ 失败时上传逐包日志 |
| `configs/pt1570_h10_cu.config` | 单板 defconfig（`taurus/generic`，设备 `youhua_pt1570_h10_cu_2p5g`）；含 `DEVEL=y`+`CCACHE=y`；2026-12-15 起显式勾选 LuCI、RTL9617C 专属 app、iptv-v2、WireGuard、sftp，并用全局 `CONFIG_LUCI_LANG_zh_Hans=y` 带出简体中文包（luci.mk 生成的 i18n 是 HIDDEN，逐个写 `CONFIG_PACKAGE_luci-i18n-*-zh-cn` 会被 defconfig 丢弃），避免刷完没有 Web 界面 |
| `feeds.conf.default` | feed 配置；前 5 条沿用上游固定 sha；`rtl9617c` 锁 `d7e2e87`（2026-12-25）、`rtl9617c_toys` 锁 `c99f6fc`（2026-12-22）、`zmesh` 锁 `796ee5a`，均避免 submodule 随 main 漂移 |
| `SOURCE` | 源码 SHA（默认 `736fa2b445ee7faeb2e4dfd35c0e0e3a849ea7db`，2026-12-25 22:32 fork HEAD，已含 target 改名 `taurus` 与硬冻结竞态/FE flow 孤立/flowtable UAF 修复）；可用 workflow 输入 `source_sha` 临时覆盖，Release `SOURCE.txt` 记录同一 SHA |

## feed 锁定依据（2026-12-14 首版对比；最新锁见下一节）

> 2026-12-14 首版锁定的历史依据，保留备查；`rtl9617c`/`rtl9617c_toys` 已于 2026-12-25 升级（见下一节）。

- 上游 `crysister/rtl9617c-immortalwrt@master` 与自己的 fork `hanley520/rtl9617c-immortalwrt@master`
  的 `feeds.conf.default` **逐行一致**；两条 rtl9617c feed 都是 `;main` 滚动（上游注释也写明发布时改锁 sha）。
- 前 5 条（packages / luci / routing / telephony / video）上游本来就是固定 sha，**保持不动**。
- 本仓库把 `rtl9617c` 从旧锁 `1633aeb8`（12-11）升到 `d2470347`（12-14 HEAD，
  含 PON/LED、FTTR、IPTV-v2、QoS-v2、Multi-WAN 等更新），`rtl9617c_toys` 从 `;main` 锁到
  `7561dee9`（12-14 HEAD）。已实测 `d2470347` 的 12 个 submodule 全部可拉取。
- 回滚：把两行换回 `^1633aeb8b1a305bf4522eaf9f61f14612ec92061` / `;main` 即可。

## Target 改名 `taurus` 与 2026-12-25 升锁

- 上游 `d9d9316` 把 `target/linux/rtl9617c` 整体改名为 `target/linux/taurus`（`BOARD:=taurus`，覆盖 RTL9617C/9615C/9607DM 家族）；`SOURCE` 升到 fork `736fa2b`（2026-12-25 22:32，含 target 改名后 11 条修复，如 ACE 默认回 0、ni/fe 锁拆分、硬冻结竞态、FE flow 孤立与 flowtable UAF 修复）。
- **必须同步改三处，否则 defconfig 静默丢包/构建目录找不到**：
  1. `configs/pt1570_h10_cu.config`：`CONFIG_TARGET_rtl9617c*` → `CONFIG_TARGET_taurus*`（设备名仍是 `youhua_pt1570_h10_cu_2p5g`，`target/linux/taurus/image/Makefile` 已确认）；
  2. `feeds.conf.default`：`rtl9617c` 从 `3bc3e2ba` 升到 `d7e2e87`（含 `5649317` 全子模块 `@(TARGET_taurus||TARGET_rtl9617c)` 双目标依赖，旧锁的 `@TARGET_rtl9617c` 在 taurus 下会被丢弃）；`rtl9617c_toys` 从 `d51f68d5` 升到 `c99f6fc`（同样改为双目标依赖）；
  3. workflow 打包目录 `bin/targets/rtl9617c/generic` → `bin/targets/taurus/generic`。
- 产物文件名随之由 `*-immortalwrt-rtl9617c-generic-*` 变为 `*-immortalwrt-taurus-generic-*`（见下方触发构建）。
- 同步状态：fork 已快进到上游 `736fa2b`（2026-12-25 22:32），与上游 `crysister/rtl9617c-immortalwrt@master` 一致。

## Mesh feed（2026-12-25 切换为 zmesh）

- PT1570 构建的 Mesh 从旧 `easymesh`（`hanley520/easymesh@main@98321d8`，包 `easymesh`/`luci-app-easymesh`）切到 `zmesh`（同仓库 `zmesh` 分支 `796ee5a` = `fxfall/zmesh` v1.2.0 开源版：`zmeshd`/`zmeshd-ir`/`zmesh-ctl`/`luci-app-zmesh`，7 协议全量内建）。
- `feeds.conf.default` 只保留 `src-git zmesh https://github.com/hanley520/easymesh.git^796ee5a...`；`configs/pt1570_h10_cu.config` 改为 `zmeshd` + `zmesh-ctl` + `luci-app-zmesh` + `CONFIG_ZMESH_BUILD_FULL=y`。
- 依赖核对：`zmeshd` 依赖 `ip-bridge`（基础树 `package/network/utils/iproute2`）与 `zmeshd-ir`，`luci-app-zmesh` 依赖 `rpcd-mod-ucode`（基础树 `package/system/rpcd`），均在 `SOURCE` 源码树中存在。
- 首次刷入：`/etc/config/zmesh` 默认 `enabled=1`、SSID `ZMesh`、口令为空；服务默认未 enable，在 LuCI「网络 → Mesh Network」保存启用（会 `zmeshd enable`），或手动 `uci commit zmesh && /etc/init.d/zmeshd enable && /etc/init.d/zmeshd start`。旧 `/etc/config/easymesh` 不迁移（zmesh 只迁移 `zte_mesh`），需重新配置。
- 回滚：feed 行与 config 换回 easymesh 旧值 + 旧 sha `98321d8` 重建；`easymesh` 与 `zmesh` 运行时互斥，勿同时选。

## 首次配置（一次性）

1. 本仓库 **Settings → Secrets and variables → Actions → New repository secret**：
   - 名字 `RTL9617C_APK_PRIVATE_KEY`
   - 值 = 本地 `../RTL9617C-PT1570/rtl9617c-云构建/private-key.pem` 的**全文**（含 `-----BEGIN...END-----`）
   - ⚠️ 私钥绝不入库，只走 Secret
2. 确认 `.github/workflows/build.yml` 里 clone 的源码地址是自己的 fork（当前 `hanley520/rtl9617c-immortalwrt`）。

## 触发构建

Actions → **Build RTL9617C Firmware** → Run workflow → 填 tag（如 `v0.1`）→ 运行。
产物**平铺**发布到本次 Release，每个文件独立可下载：

- `pt1570_h10_cu-immortalwrt-taurus-generic-youhua_pt1570_h10_cu_2p5g-squashfs-sysupgrade.itb` — 刷机主包
- `pt1570_h10_cu-immortalwrt-taurus-generic-youhua_pt1570_h10_cu_2p5g-initramfs-recovery.itb` — 救援包
- `*-config.buildinfo` — 验证包/ccache 是否编入
- `*-*.manifest` — 查单个包在不在固件里
- `SOURCE.txt` — 源码来自 fork 的哪个 commit；`sha256sums` — 全量校验和

不发布 `packages/`、`rootfs.cpio.gz`、`profiles.json` 等构建元信息。

## 与 fork 的关系（重要）

- **源码 fork** `hanley520/rtl9617c-immortalwrt`：保持跟随上游即可（网页 Sync fork，冲突就命令行 merge），
  **不要再往里塞 build.yml / config / 锁 sha 的 feeds**——那些已经搬到本仓库。
- **本仓库** `hanley520/rtl9617c-builder`：只改这里的文件，每次构建覆盖到现拉的源码副本上。

## 已知坑（workflow 里已处理）

- 微软 apt 源 403 → `Free build space` 步删 4 个 `.list/.sources`
- `feeds update` submodule 失败 → 两条 rtl9617c feed 都锁 sha（上游是 `;main`）；升 sha 前先验证 12 个 submodule 可拉
- `CONFIG_CCACHE` 被 defconfig 静默丢弃 → 必须同时开 `CONFIG_DEVEL=y`
- ccache restore 前缀用 fork 源码 sha（不是 builder 的 `github.sha`），key 末尾带 `github.run_id` → builder 改文档不会让缓存失效；同一源码 SHA 下改 config 也能把新对象增量写回
- 打包找不到目录 → 从 `bin/targets/taurus/generic/` 取文件（2026-12-25 target 改名后路径），不按设备名找子目录
- 上游 fork **没有 `configs/` 目录** → overlay 前先 `mkdir -p openwrt/configs`，否则 `cp` 报 `Not a directory`
- `rtl9617c-pon-control`（PT1570 必选包）用 Rust 编 OMCI 静态库 → workflow 装 rustup + `aarch64-unknown-linux-musl` target；缺 cargo 时 `failed to build`（无详细报错，须看 `logs/`）
- 编译失败时 workflow 会上传 `openwrt/logs/` artifact，直接看逐包日志，不必再跑一轮
- 空仓库 checkout 不到源码 → 第一步显式 `git clone` fork

## 构建验证（2026-12-14）

- Run `49299314716` / tag `v0.1-ccache-test3` **成功**（约 63 分钟），Release 平铺 6 个文件：
  sysupgrade 14.7MB、initramfs-recovery 16.8MB、`*.manifest`、`config.buildinfo`、`SOURCE.txt`、`sha256sums`。
- `config.buildinfo` 实测含 `CONFIG_DEVEL=y` + `CONFIG_CCACHE=y`；`Post Cache ccache` 已保存
  `rtl9617c-ccache-pt1570_h10_cu-a3da175540cd6302efa67b60ed41faab2dc16754`。
- 本轮是首次构建（cache miss）；同一 fork 源码 sha 下次应 restore 命中。

## 相关文档

- `../README.md` — 目录总说明
- `../RTL9617C-PT1570/原厂备份与恢复手册.md` — 刷机前原厂数据留档
- `../.archive/RTL9617C-Actions构建方案调研-归档-20261219.md` — 云构建加速方案调研（归档）
