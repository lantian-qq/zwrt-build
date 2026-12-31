# zwrt-build

用 GitHub Actions 编译 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 固件（ZTE ZX279133 平台），默认跟踪上游 `master` 分支。

当前机型：

| 机型 | 上游机型名 | 说明 |
|---|---|---|
| STAR SG350H | `star_sg350h` | ZX279133 |
| ZTE ZXHN G7615 V1 | `zte_g7615` | ZX279132，含电信 CT / 联通 CU / 移动版；Syzygy 双 UBI |
| ZTE ZXSLC SR1010 | `zte_zxslc-sr1010` | ZX279133 路由器（非 Max 版；Max 版是 `zte_zxslc-sr1010-max`） |

本仓库**不含源码**，只放工作流和配置；每次编译都从上游拉取指定提交，编完发布 Release。

## 目录

```
.github/workflows/build.yml        编译流水线
configs/star_sg350h.config         STAR SG350H 插件配置
configs/zte_g7615.config           ZTE ZXHN G7615 V1 插件配置
configs/zte_zxslc-sr1010.config    ZTE ZXSLC SR1010 插件配置
```

三款机型共同编入的插件（按上游 `docs/build-and-packages/packages-matrix.md`，平台支持即编入）：

- ZTE IPTV：`luci-app-zte-iptv`、`zte-iptv-omcproxy`、`zte-iptv-msd`
- `luci-app-flowproxy`、`luci-app-ttyd`、`luci-app-ddns`
- `luci-app-zte-audit` + `zte-audit`、`luci-app-zmesh` + `zmeshd`、`luci-app-zte-oc`
- `luci-app-zte-ip6-mtu` + `zte-ip6-mtu`、`luci-app-zte-ops` + `zte-ops`（上游 `master` 新增）
- `luci-app-prism`、`luci-app-lumen`、`dae`、`mcfast`
- `fwupdate` + `luci-app-fwupdate`、`luci-theme-aerowrt`

机型差异：

- **G7615 V1（`zte_g7615`）**额外编入 FTTR 下行套件：`zte-fttrd`、`luci-app-zte-fttr`、`zte-miniolt`
- **SG350H、SR1010** 不支持 FTTR，不编入上述 FTTR 套件

> 注：上游 `packages-matrix.md` 的 FTTR 默认装配表目前列出的是 G7615AV5 / G7615V2 等机型；本仓库按 G7615 V1 支持 FTTR 的硬件判断，手动在 `zte_g7615.config` 中编入。

**所有机型都显式排除 `luci-app-lxc` 与内置 `zerotier`**（写入 `# CONFIG_PACKAGE_luci-app-lxc is not set`、`CONFIG_PACKAGE_luci-app-zerotier=n`、`CONFIG_PACKAGE_luci-i18n-zerotier-zh-cn=n`），工作流在 `make defconfig` 后还会断言 `luci-app-lxc` 没有被选上。

上游按机型自动装配的组件（ZTE PON 套件、NPU SQM、CPUFreq、DSA 交换机驱动、SR1010 双槽固件管理等）由 `DEVICE_PACKAGES` / `target.mk` 自动选中，配置文件中不重复写。

> 旧的 `luci-app-zte-mesh` / `zte-meshd` 已在上游 2026-12-20 迁移为 `luci-app-zmesh` / `zmeshd`，配置已跟随新包名。
>
> 上游 2026-12-24 新增 `luci-app-zte-oc`（NPU / CCI / NPPT 频率调节），2026-12-25 增加 ZX279132 支持；三款机型均已编入。
> 上游 2026-12-25 新增可选包 `zte-loopd`（LAN 环路检测，安装即默认启用），默认未编入，需要时在对应 config 中取消注释。
>
> 2026-12-31 上游默认分支已从 `next` 切到 `master`（仅剩 `master` 分支，`next` 已删除），工作流默认 `ref` 与本文档均已改为 `master`。`master` 与旧 `next` 已分叉，旧 `next` 上的 #90 修复在 `master` 上对应 `889853d8`（内容相同）。
>
> `master` 相比旧 `next` 新增的可选包及本仓库处理：
> - 三款机型均已编入：`luci-app-zte-ip6-mtu` + `zte-ip6-mtu`（IPv6 路径 MTU 探测）、`luci-app-zte-ops` + `zte-ops`（只读 NPU / 流量诊断）
> - 默认未编入：`zte-iptv-epg-shanghai`（上海电信 EPG 列表与网页播放扩展，按需在对应 config 中取消注释）
> - 不适用：`luci-app-sfp`（仅 G100 / G100-nowifi / SR7420 光口管理）；`nnp-ctl`（NNP 调试 CLI / NAT46、NAT64 同步守护进程，可按需编入）

## 一、建仓库

1. GitHub 右上角 **New repository**，名字随便（例如 `zwrt-build`），可见性选 **Public**
   （Public 的 Actions 免费；Private 会消耗你的额度，一次完整编译约 3 小时）
2. 建好后点 **Add file → Upload files**，把本目录的 `.github` 和 `configs` 两个文件夹整个拖进去
   - 注意保持 `.github/workflows/build.yml` 这个层级，不能压平
3. Commit

传完后到 **Actions** 标签，应该能看到 `Build ZWRT Firmware`。

## 二、触发编译

### 手动触发

Actions → 左侧 `Build ZWRT Firmware` → 右侧 **Run workflow**：

| 输入 | 填什么 |
|---|---|
| `ref` | 留空 = 上游 `master` 分支（已包含 #90 的修复 `889853d8`）；也可填分支/tag/commit |
| `devices` | 下拉选择主机型，默认 `star_sg350h`（含三款主力机型和其他上游机型） |
| `extra_devices` | 可选，额外机型；允许多个，用空格或逗号分隔，与下拉所选叠加并去重 |
| `force` | 同版本已构建过时，勾上才会重编 |

**想锁定某个具体修复**，填 commit 短号即可，例如 `889853d8`。工作流会校验该提交存在，不存在会直接报错退出。

> GitHub Actions 的 `workflow_dispatch` 下拉框不支持多选，所以多机型这样选：下拉选主机型（必选一款），在 `extra_devices` 输入框里填其余机型。只想编 G7615 和 SR1010 时，下拉选 `zte_g7615`，`extra_devices` 填 `zte_zxslc-sr1010`；三款全编则下拉选 `star_sg350h`，`extra_devices` 填 `zte_g7615 zte_zxslc-sr1010`。

### 定时任务按机型选择开启

定时触发（每天 02:00 / 18:00 北京时间）不读手动输入，只读仓库变量 `SCHEDULE_DEVICES`：

1. 仓库 **Settings → Secrets and variables → Actions → Variables → New repository variable**
2. 变量名 `SCHEDULE_DEVICES`，值填这次要开启的机型（空格分隔）：

| 变量值 | 定时构建的机型 |
|---|---|
| 不设置变量 | 仅 `star_sg350h`（保持原默认，不会自动全开） |
| `star_sg350h` | 仅 `star_sg350h` |
| `zte_g7615` | 仅 G7615 V1 |
| `zte_zxslc-sr1010` | 仅 SR1010 |
| `star_sg350h zte_g7615` | 两款一起编 |
| `star_sg350h zte_g7615 zte_zxslc-sr1010` | 三款全编（并发上限 2，耗时翻倍） |

3. Release 已存在时按机型核对产物：本次所选机型都已有产物才跳过；Release 存在但缺某款（例如后来才启用），会继续补编。

## 三、拿产物

编译成功后会：

1. **Release** 里自动出现 `zwrt-<短号>`，附件是固件
2. **Actions → 本次运行 → Artifacts** 里也有一份（保留 90 天）

产物按机型生成，包含：

- `*-<机型>-squashfs-sysupgrade.bin`（刷机用，例如 `*-star_sg350h-squashfs-sysupgrade.bin`）
- `*-<机型>-initramfs.itb`（内存引导用，有则包含）
- `<机型>-sha256sums.txt`（校验）
- `<机型>-version.buildinfo`
- `<机型>-BUILD-INFO.txt`（本次编译的上游 commit、机型、时间）

每款机型的校验文件、构建信息都带机型前缀，多机型一起编时不会互相覆盖。

刷机前建议先核对（在产物目录执行）：

```sh
sha256sum -c star_sg350h-sha256sums.txt
```

## 四、耗时与额度

| 项 | 说明 |
|---|---|
| 首次编译 | 约 2.5–3.5 小时（要编工具链） |
| 后续编译 | 命中 ccache 后通常 40–90 分钟 |
| 定时任务 | 每天 02:00 / 18:00（北京时间）检查上游，**有新提交才编**，没更新直接跳过 |
| 并发 | 多机型按 matrix 并行，`max-parallel: 2` |
| 超时 | 单次上限 350 分钟 |

## 五、几个容易踩的坑

**不要开 `CONFIG_TARGET_MULTI_PROFILE`**
开了之后机型符号会全变成 `is not set`，`make defconfig` 仍然返回 0，但实际没选中任何机型。工作流里有断言会拦住这种情况。

**`ref` 填错会浪费一次运行**
分支名/tag 直接用名字，commit 至少 7 位十六进制。填错会在 `prepare` 阶段 10 秒内失败，不会烧 3 小时，但保险起见先确认。

**改配置只改 `configs/<机型>.config`**
每款机型一个文件，文件名必须等于上游机型名（`star_sg350h`、`zte_g7615`、`zte_zxslc-sr1010` 等）；不要直接改 `build.yml` 里的 heredoc，两者分开是为了升级工作流时不丢你的配置。

**G7615 V1（`zte_g7615`）的上游要求要先满足**
该机型是 Syzygy `prod-single-104` 双 UBI 布局，需要先刷 Syzygy U-Boot 才能直刷 `sysupgrade.bin`；TTL 内存引导步骤见上游 `docs/flashing/ttl-flash-g7615.md`。

**内核级开关改不了**
`CONFIG_PSTORE`、`CONFIG_DETECT_HUNG_TASK` 这类属于内核配置，位于上游 `target/linux/zte/config-7.3`，需要 fork 源码才能改。本工作流只处理顶层包配置。

## 六、和崩溃问题的关系

上游 `master` 的 `889853d8`（等价于旧 `next` 的 `292fdf7e3e`，两者提交说明与改动一致）修的是 `zx279133_pon_hw_init()` 运行期整机挂死（[#90](https://github.com/fxfall/ZWRT/issues/90)）。
`master` 分支已包含这个修复，用默认 `ref` 编出来的固件就带有它，刷入后可以观察 `/etc/boot-history.log` 里的重启记录有没有停止增长。

如果刷了带修复的固件后仍按 2 小时节拍重启，那说明触发源不是 `hw_init`，需要继续查 IPTV DHCP renew 那条链路。
