# MTK 固件云编译（带/不带 WIFI 两条线）

基于 [VIKINGYFY/OpenWRT-CI](https://github.com/VIKINGYFY/OpenWRT-CI)（MIT）裁剪，只保留联发科 MT7986 这一平台，分成 **不带 WIFI（MEDIATEK-WIFI-NO）** 和 **带 WIFI（MEDIATEK-WIFI-YES）** 两套配置，源码用 `VIKINGYFY/immortalwrt` 的 `owrt` 分支——也就是你现在这台 S20M 上跑的那套源码，因为 `supergateway_s20l/s20m/s20p` 这些设备只存在于这个分支，官方 ImmortalWrt 25.12.2 里没有。

产物文件名规则：`设备名-源码所有者-分支-WIFI标记-时间.扩展名`，即

两条线各编哪些机器：

| 配置 | 编的设备 | 说明 |
|---|---|---|
| `MEDIATEK-WIFI-NO` | `supergateway_s20l`、`supergateway_s20m`、`supergateway_s20p` | 负包剔掉 mt76，全部无射频。s20m 就刷这个 |
| `MEDIATEK-WIFI-YES` | `supergateway_s20l`、`supergateway_s20p` | 保留 mt76 驱动。s20m 出厂没有无线硬件，不编 |

`WIFI-NO` / `WIFI-YES` 由配置文件名里的后缀决定，两套配置只有无线驱动这一处差异。`zyxel_ex5700-telenor` 两个版本都不编。

## 相对原仓库改了什么

| 改动 | 说明 |
|---|---|
| 两条线分开 | `MTK-NOWIFI` 工作流编 `MEDIATEK-WIFI-NO`（负包剔除 mt76 驱动）；新增 `MTK-WIFI-YES` 工作流编 `MEDIATEK-WIFI-YES`（保留设备默认无线驱动）。分开是为了让手动触发一次只编一个变体，不用等另一条 |
| 设备表 | NO 编 `s20l/s20m/s20p`；YES 编 `s20l/s20p`（s20m 无无线硬件，编了也白编）；ex5700 两版都不要 |
| 内核打开 BTF | `Config/MEDIATEK-WIFI-NO.txt` 末尾加了 `CONFIG_KERNEL_DEBUG_INFO(_BTF)` 等四行，编出来的内核才有 `/sys/kernel/btf/vmlinux` |
| 编译机加 dwarves | `WRT-CORE.yml` 的 apt 依赖里补了 `dwarves`（提供 pahole），否则生成 BTF 会失败 |
| 编译后校验 BTF | 新增 “Verify Kernel BTF” 步骤，日志里会打印内核 `.config` 的 `CONFIG_DEBUG_INFO*` 以及 vmlinux 有没有 `.BTF` 段 |
| 内置 lucky / rtp2httpd | 配置里加了 `lucky`、`luci-app-lucky`、`rtp2httpd`、`luci-app-rtp2httpd`，`Scripts/Packages.sh` 增加 `sirpdboy/luci-app-lucky` 源 |
| 内置 Docker | 加了 `dockerd`、`containerd`、`runc`、`docker`、`docker-compose`、`luci-app-dockerman`（含中文包）以及 `kmod-veth`、`kmod-nf-ipvs`、`kmod-br-netfilter`、`kmod-ipt-physdev` 等依赖，刷完「服务 → Docker」就能用 |
| 内置 WireGuard | 加了 `kmod-wireguard`、`wireguard-tools`、`luci-proto-wireguard`，刷完「网络 → 接口」直接能建 WireGuard 接口（客户端/服务端都在），不用再手工装包，也不用碰 `network restart` |
| 内置 honk | 新增 `Packages/honk/`：上游官方 release 的静态 `honk-core`（0.1.0-beta.7，aarch64 musl）＋官方 init 脚本、uci 配置、默认 `config.dae`、doona 面板前端，编出 `honk` 与 `luci-app-honk` 两个包；`Scripts/Packages.sh` 会自动把 `Packages/*` 并进 `./package` |
| 触发方式 | 只保留手动 `workflow_dispatch` 和打 tag 触发，去掉了 `Auto-Clean` 依赖链 |

## 怎么用

1. 在 GitHub 新建一个空仓库（私有仓库的 Actions 有免费额度限制，公开仓库更省事）。
2. 把本目录下所有文件（含 `.github`、`Config`、`Scripts`）推到仓库根目录。
3. 进仓库 → **Actions** → 左侧选 **MTK-NOWIFI**（s20l/s20m/s20p，无无线驱动）或 **MTK-WIFI-YES**（s20l/s20p，带无线驱动）→ **Run workflow**。
4. 也可以不用管：两条工作流都挂了定时，**每周五 00:00（北京时间）自动各编一次**，编完自动发 Release。
5. 每个版本只保留**最近 1 个** Release：发布完成后会按 `MEDIATEK-WIFI-NO-VIKINGYFY-owrt-*` / `MEDIATEK-WIFI-YES-VIKINGYFY-owrt-*` 前缀，把更早的 Release 连同 tag 一起删掉（数量由 `WRT-CORE.yml` 里的 `WRT_RELEASE_KEEP` 控制，默认 1）。
   - 勾 `TEST` 只输出配置文件、不编固件，可以先用它验证配置能不能解析。
   - `PACKAGE` 可临时追加 `.config` 片段（换行分隔），比如加自己想要的插件。
4. 首次没缓存约 2–4 小时；之后命中 `staging_dir` 缓存会快不少。
5. 编完自动建 Release（tag 形如 `MEDIATEK-WIFI-NO-VIKINGYFY-owrt-<时间>`），固件在 Release 和该次 run 的 artifact 里都有。

## 刷机前必看

- 型号必须对上：先 `cat /tmp/sysinfo/board_name`，应是 `supergateway,s20m`；文件名里的 `supergateway_s20m` 就是要匹配这一段。
- 先备份：`sysupgrade -b /tmp/backup-$(date +%F).tar.gz`，再用 scp 拿出来。
- 从快照版换到这次编的版本，建议先 `sysupgrade -n`（不保留配置）跑通，确认正常再恢复配置；内核换代时保留旧配置容易残留旧默认值。
- **两条线只差无线驱动**：`MEDIATEK-WIFI-NO` 用负包把 `kmod-mt76*`、`mt7986-wo-firmware` 剔掉（无射频，省 3MB 左右），编 s20l/s20m/s20p；`MEDIATEK-WIFI-YES` 保留无线驱动，编 s20l/s20p，默认 SSID `OWRT`、密码 `12345678`。
- **s20m 没有无线**：上游 `target/linux/mediatek/image/filogic.mk` 里 `Device/supergateway_s20m` 直接写了 `DEVICE_PACKAGES += -kmod-mt76 ...`，`dts/mt7986a-supergateway-s20m.dts` 里 `&wifi` 是 `status = "disabled"`，硬件上也没贴射频器件。所以 s20m 只能刷 WIFI-NO，刷 YES 版对不上设备名也刷不进去。
- 刷错版本不会变砖：sysupgrade 会先校验设备名，对不上直接拒。

## 注意

- 这份 CI 用 `VIKINGYFY/immortalwrt` 分支，不是官方 25.12.2。要换官方源码，得先把三个 supergateway 设备的 dts、`image/filogic.mk` 定义、`02_network` 网口映射移植过去，否则编不出 s20m 镜像。
- `Config/GENERAL.txt`、`Scripts/*.sh`、`.github/scripts/*` 保持原作者逻辑，只做了上表列的改动。
- 上游仓库更新（新增包、修 workflow）时，可以覆盖 `Scripts/`、`.github/scripts/`，注意别把 `dwarves` 依赖和 BTF 校验步骤冲掉。
