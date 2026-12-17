# MTK-WIFI-NO 固件云编译（supergateway s20m）

基于 [VIKINGYFY/OpenWRT-CI](https://github.com/VIKINGYFY/OpenWRT-CI)（MIT）裁剪，只保留联发科 MT7986 无 WIFI（NOWIFI）这一条线，源码用 `VIKINGYFY/immortalwrt` 的 `owrt` 分支——也就是你现在这台 S20M 上跑的那套源码，因为 `supergateway_s20l/s20m/s20p` 这些设备只存在于这个分支，官方 ImmortalWrt 25.12.2 里没有。

产物文件名规则：`设备名-源码所有者-分支-WIFI标记-时间.扩展名`，即

```
mediatek-filogic-supergateway_s20m-squashfs-sysupgrade-VIKINGYFY-owrt-WIFI-NO-<时间>.bin
```

## 相对原仓库改了什么

| 改动 | 说明 |
|---|---|
| 只编 WIFI-NO | `MTK-NOWIFI` 工作流里 matrix 只留 `MEDIATEK-WIFI-NO`，省掉 WIFI-YES 那一轮 |
| 内核打开 BTF | `Config/MEDIATEK-WIFI-NO.txt` 末尾加了 `CONFIG_KERNEL_DEBUG_INFO(_BTF)` 等四行，编出来的内核才有 `/sys/kernel/btf/vmlinux` |
| 编译机加 dwarves | `WRT-CORE.yml` 的 apt 依赖里补了 `dwarves`（提供 pahole），否则生成 BTF 会失败 |
| 编译后校验 BTF | 新增 “Verify Kernel BTF” 步骤，日志里会打印内核 `.config` 的 `CONFIG_DEBUG_INFO*` 以及 vmlinux 有没有 `.BTF` 段 |
| 内置 lucky / rtp2httpd | 配置里加了 `lucky`、`luci-app-lucky`、`rtp2httpd`、`luci-app-rtp2httpd`，`Scripts/Packages.sh` 增加 `sirpdboy/luci-app-lucky` 源 |
| 触发方式 | 只保留手动 `workflow_dispatch` 和打 tag 触发，去掉了 `Auto-Clean` 依赖链 |

## 怎么用

1. 在 GitHub 新建一个空仓库（私有仓库的 Actions 有免费额度限制，公开仓库更省事）。
2. 把本目录下所有文件（含 `.github`、`Config`、`Scripts`）推到仓库根目录。
3. 进仓库 → **Actions** → 左侧 **MTK-NOWIFI** → **Run workflow**。
   - 勾 `TEST` 只输出配置文件、不编固件，可以先用它验证配置能不能解析。
   - `PACKAGE` 可临时追加 `.config` 片段（换行分隔），比如加自己想要的插件。
4. 首次没缓存约 2–4 小时；之后命中 `staging_dir` 缓存会快不少。
5. 编完自动建 Release（tag 形如 `MEDIATEK-WIFI-NO-VIKINGYFY-owrt-<时间>`），固件在 Release 和该次 run 的 artifact 里都有。

## 刷机前必看

- 型号必须对上：先 `cat /tmp/sysinfo/board_name`，应是 `supergateway,s20m`；文件名里的 `supergateway_s20m` 就是要匹配这一段。
- 先备份：`sysupgrade -b /tmp/backup-$(date +%F).tar.gz`，再用 scp 拿出来。
- 从快照版换到这次编的版本，建议先 `sysupgrade -n`（不保留配置）跑通，确认正常再恢复配置；内核换代时保留旧配置容易残留旧默认值。
- 这次用负包剔掉了 wifi 驱动，机器上不会再有无线射频，LuCI 里 wifi 相关菜单可能还在但为空，属正常。

## 刷完之后

1. 确认 BTF 生效：

   ```sh
   ls -l /sys/kernel/btf/vmlinux
   ```

   有文件才能跑 honk / dae 这类 CO-RE eBPF 程序。没有的话看 Actions 日志 “Verify Kernel BTF” 那段：如果 `.config` 里 `CONFIG_DEBUG_INFO_BTF` 不是 `y`，说明被 target 的内核配置顶掉了，需要在 `Scripts/Settings.sh` 里补一行：

   ```sh
   echo 'CONFIG_DEBUG_INFO_BTF=y' >> target/linux/mediatek/filogic/config-6.12
   ```

2. honk 可以这样装：

   ```sh
   wget -O /etc/apk/keys/daeuniverse.pem https://openwrt.daeuniverse.org/public-key.pem
   echo '@daeuniverse https://openwrt.daeuniverse.org/25.12/packages/aarch64_cortex-a53/packages.adb' > /etc/apk/repositories.d/daeuniverse.list
   apk update && apk add honk@daeuniverse luci-app-honk@daeuniverse
   ```

   再把之前留的 `config.dae` 放回 `/etc/honk/`（`lan_interface` 保持 `br-lan`），启用即可。

3. lucky、rtp2httpd 已内置，LuCI 的“服务”里直接有入口。

## 注意

- 这份 CI 用 `VIKINGYFY/immortalwrt` 分支，不是官方 25.12.2。要换官方源码，得先把三个 supergateway 设备的 dts、`image/filogic.mk` 定义、`02_network` 网口映射移植过去，否则编不出 s20m 镜像。
- `Config/GENERAL.txt`、`Scripts/*.sh`、`.github/scripts/*` 保持原作者逻辑，只做了上表列的改动。
- 上游仓库更新（新增包、修 workflow）时，可以覆盖 `Scripts/`、`.github/scripts/`，注意别把 `dwarves` 依赖和 BTF 校验步骤冲掉。
