# zwrt-build

用 GitHub Actions 编译 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 固件（STAR SG350H / ZX279133），默认跟踪上游 `next` 分支。

本仓库**不含源码**，只放工作流和配置；每次编译都从上游拉取指定提交，编完发布 Release。

## 目录

```
.github/workflows/build.yml   编译流水线
configs/star_sg350h.config    自定义构建选项（默认全部注释，不改变默认配置）
```

## 一、建仓库

1. GitHub 右上角 **New repository**，名字随便（例如 `zwrt-build`），可见性选 **Public**
   （Public 的 Actions 免费；Private 会消耗你的额度，一次完整编译约 3 小时）
2. 建好后点 **Add file → Upload files**，把本目录的 `.github` 和 `configs` 两个文件夹整个拖进去
   - 注意保持 `.github/workflows/build.yml` 这个层级，不能压平
3. Commit

传完后到 **Actions** 标签，应该能看到 `Build ZWRT Firmware`。

## 二、触发编译

Actions → 左侧 `Build ZWRT Firmware` → 右侧 **Run workflow**：

| 输入 | 填什么 |
|---|---|
| `ref` | 留空 = 上游 `next` 分支（已包含 #90 的修复 `292fdf7e3e`）；也可填分支/tag/commit |
| `devices` | 留空 = `star_sg350h`；多机型用空格分隔 |
| `force` | 同版本已构建过时，勾上才会重编 |

**想锁定某个具体修复**，填 commit 短号即可，例如 `292fdf7e3e`。工作流会校验该提交存在，不存在会直接报错退出。

## 三、拿产物

编译成功后会：

1. **Release** 里自动出现 `zwrt-<短号>`，附件是固件
2. **Actions → 本次运行 → Artifacts** 里也有一份（保留 90 天）

产物包含：

- `*-star_sg350h-squashfs-sysupgrade.bin`（刷机用）
- `sha256sums.txt`（校验）
- `version.buildinfo`
- `BUILD-INFO.txt`（本次编译的上游 commit、机型、时间）

刷机前建议先核对：

```sh
sha256sum -c sha256sums.txt
```

## 四、耗时与额度

| 项 | 说明 |
|---|---|
| 首次编译 | 约 2.5–3.5 小时（要编工具链） |
| 后续编译 | 命中 ccache 后通常 40–90 分钟 |
| 定时任务 | 每天 02:00 / 18:00（北京时间）检查上游，**有新提交才编**，没更新直接跳过 |
| 超时 | 单次上限 350 分钟 |

## 五、几个容易踩的坑

**不要开 `CONFIG_TARGET_MULTI_PROFILE`**
开了之后机型符号会全变成 `is not set`，`make defconfig` 仍然返回 0，但实际没选中任何机型。工作流里有断言会拦住这种情况。

**`ref` 填错会浪费一次运行**
分支名/tag 直接用名字，commit 至少 7 位十六进制。填错会在 `prepare` 阶段 10 秒内失败，不会烧 3 小时，但保险起见先确认。

**改配置只改 `configs/star_sg350h.config`**
不要直接改 `build.yml` 里的 heredoc，两者分开是为了升级工作流时不丢你的配置。

**内核级开关改不了**
`CONFIG_PSTORE`、`CONFIG_DETECT_HUNG_TASK` 这类属于内核配置，位于上游 `target/linux/zte/config-7.3`，需要 fork 源码才能改。本工作流只处理顶层包配置。

## 六、和崩溃问题的关系

上游 `292fdf7e3e` 修的是 `zx279133_pon_hw_init()` 运行期整机挂死（[#90](https://github.com/fxfall/ZWRT/issues/90)）。
`next` 分支已包含这个修复，用默认 `ref` 编出来的固件就带有它，刷入后可以观察 `/etc/boot-history.log` 里的重启记录有没有停止增长。

如果刷了带修复的固件后仍按 2 小时节拍重启，那说明触发源不是 `hw_init`，需要继续查 IPTV DHCP renew 那条链路。
