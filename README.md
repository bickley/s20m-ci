# MTK 固件云编译（supergateway s20l/s20m/s20p + zyxel ex5700，带/不带 WIFI 两条线）

基于 [VIKINGYFY/OpenWRT-CI](https://github.com/VIKINGYFY/OpenWRT-CI)（MIT）裁剪，只保留联发科 MT7986 这一平台，分成 **不带 WIFI（MEDIATEK-WIFI-NO）** 和 **带 WIFI（MEDIATEK-WIFI-YES）** 两套配置，源码用 `VIKINGYFY/immortalwrt` 的 `owrt` 分支——也就是你现在这台 S20M 上跑的那套源码，因为 `supergateway_s20l/s20m/s20p` 这些设备只存在于这个分支，官方 ImmortalWrt 25.12.2 里没有。

产物文件名规则：`设备名-源码所有者-分支-WIFI标记-时间.扩展名`，即

```
mediatek-filogic-supergateway_s20m-squashfs-sysupgrade-VIKINGYFY-owrt-WIFI-NO-<时间>.bin
mediatek-filogic-supergateway_s20m-squashfs-sysupgrade-VIKINGYFY-owrt-WIFI-YES-<时间>.bin
```

`WIFI-NO` / `WIFI-YES` 由配置文件名里的后缀决定，两套配置只有无线驱动这一处差异。

## 相对原仓库改了什么

| 改动 | 说明 |
|---|---|
| 两条线分开 | `MTK-NOWIFI` 工作流编 `MEDIATEK-WIFI-NO`（负包剔除 mt76 驱动）；新增 `MTK-WIFI-YES` 工作流编 `MEDIATEK-WIFI-YES`（保留设备默认无线驱动）。分开是为了让手动触发一次只编一个变体，不用等另一条 |
| 设备表 | 两套配置都只留 `supergateway_s20l/s20m/s20p` 和 `zyxel_ex5700-telenor` 四个设备 |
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
3. 进仓库 → **Actions** → 左侧选 **MTK-NOWIFI**（无路由驱动）或 **MTK-WIFI-YES**（带无线驱动）→ **Run workflow**。
   - 勾 `TEST` 只输出配置文件、不编固件，可以先用它验证配置能不能解析。
   - `PACKAGE` 可临时追加 `.config` 片段（换行分隔），比如加自己想要的插件。
4. 首次没缓存约 2–4 小时；之后命中 `staging_dir` 缓存会快不少。
5. 编完自动建 Release（tag 形如 `MEDIATEK-WIFI-NO-VIKINGYFY-owrt-<时间>`），固件在 Release 和该次 run 的 artifact 里都有。

## 刷机前必看

- 型号必须对上：先 `cat /tmp/sysinfo/board_name`，应是 `supergateway,s20m`；文件名里的 `supergateway_s20m` 就是要匹配这一段。
- 先备份：`sysupgrade -b /tmp/backup-$(date +%F).tar.gz`，再用 scp 拿出来。
- 从快照版换到这次编的版本，建议先 `sysupgrade -n`（不保留配置）跑通，确认正常再恢复配置；内核换代时保留旧配置容易残留旧默认值。
- 这次用负包剔掉了 wifi 驱动，机器上不会再有无线射频，LuCI 里 wifi 相关菜单可能还在但为空，属正常。
- **两条线只差无线驱动**：`MEDIATEK-WIFI-NO` 用负包把 `kmod-mt76*`、`mt7986-wo-firmware` 剔掉（无射频，省 3MB 左右）；`MEDIATEK-WIFI-YES` 保留，默认 SSID `OWRT`、密码 `12345678`。
- **s20m 要特别说明**：上游源码本身就把 s20m 定义成无 WIFI 的——`target/linux/mediatek/image/filogic.mk` 里 `Device/supergateway_s20m` 单独加了 `DEVICE_PACKAGES += -kmod-mt76 ...`，`dts/mt7986a-supergateway-s20m.dts` 里 `&wifi` 是 `status = "disabled"`。所以光靠 `.config` 改不出来，`Scripts/Settings.sh` 里加了 `WRT_WIFI == WIFI-YES` 的分支，构建时把这两处还原（删掉那两行负包、`&wifi` 改成 `okay`），s20l/s20p 本来就带无线，不受影响。
- 但 MT7986 的无线是 SoC 内置 + 板上外置 FEM：如果这台 s20m 的板子压根没贴射频器件，驱动能加载、`iw dev` 也可能什么都没有，那就是硬件没做，不是固件问题。刷错版本不会变砖，最多无线起不来或 LuCI 无线菜单空着。

## 刷完之后

1. 确认 BTF 生效：

   ```sh
   ls -l /sys/kernel/btf/vmlinux
   ```

   有文件才能跑 honk / dae 这类 CO-RE eBPF 程序。没有的话看 Actions 日志 “Verify Kernel BTF” 那段：如果 `.config` 里 `CONFIG_DEBUG_INFO_BTF` 不是 `y`，说明被 target 的内核配置顶掉了，需要在 `Scripts/Settings.sh` 里补一行：

   ```sh
   echo 'CONFIG_DEBUG_INFO_BTF=y' >> target/linux/mediatek/filogic/config-6.12
   ```

2. honk 已内置（`honk` + `luci-app-honk`），不用再配 daeuniverse 软件源。开机自启，`/etc/honk/config.dae` 是官方最小配置（全部 `direct`，不带任何节点/订阅）。用法：

   - 面板两条路：LuCI 里「服务 → Honk」；或者直接开 `http://192.168.10.1:9527/`（首次访问创建管理员）。两条关的是同一个 honk-core 实例。
   - 代理配置要自己填：把订阅（`subscription { ... }`）或节点（`node { ... }`）写进 `/etc/honk/config.dae`，`lan_interface` 保持 `br-lan`。
   - **注意 `config_write`**：默认配置里是 `true`，honk 退出时会把内存里的配置回写 `config.dae`，内联节点和订阅段容易被清掉（现象是重启后只剩两个节点、DNS 报 `no leaf node is available`）。要长期稳定就把 `global { config_write: false }` 写死，改配置只走文件。

3. lucky、rtp2httpd、Docker 都已内置，LuCI「服务」里直接有入口（Docker 面板是中文的 dockerman）；WireGuard 的入口在「网络 → 接口 → 添加新接口 → 协议选 WireGuard」。

4. Docker 默认数据目录在 `/opt/docker`（overlay，1.9G 左右），镜像多了会紧张。S20M 上有 114G 的 `/mnt/data`，建议指过去：

   ```sh
   mkdir -p /mnt/data/docker
   uci set dockerd.globals.data_root='/mnt/data/docker'
   uci commit dockerd
   /etc/init.d/dockerd restart
   ```

## 注意

- 这份 CI 用 `VIKINGYFY/immortalwrt` 分支，不是官方 25.12.2。要换官方源码，得先把三个 supergateway 设备的 dts、`image/filogic.mk` 定义、`02_network` 网口映射移植过去，否则编不出 s20m 镜像。
- `Config/GENERAL.txt`、`Scripts/*.sh`、`.github/scripts/*` 保持原作者逻辑，只做了上表列的改动。
- 上游仓库更新（新增包、修 workflow）时，可以覆盖 `Scripts/`、`.github/scripts/`，注意别把 `dwarves` 依赖和 BTF 校验步骤冲掉。
