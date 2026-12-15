# Linux 桌面构建（fork 专属）

上游从 `0.3.0-alpha.1` 起自带 Linux x64 桌面目标：`package:linux:x64` 脚本、electron-builder
的 `linux` 配置、Linux preset 与 `.env.linux`、`<channel>-linux.yml` feed，以及
`apps/desktop/packaging/README.md` 的 Linux 章节。这个 fork 不再自带 Linux 构建补丁，
只在上面叠加四件上游没有的能力：

1. **deb 安装包**（上游只产出 AppImage）
2. **产物 GPG 签名**（上游明确不签名）
3. **公网滚动 feed + 版本归档**：把 AppImage/deb 发布到本仓库的 `linux-nightly` release，
   并保留最近 6 个 `linux-v<buildVersion>` 版本归档供手动回滚
4. **Linux 托盘**：关窗隐藏到托盘，面板没有 StatusNotifier 时关窗直接退出

其余（原生 Linux Office 引擎、托盘之外的窗口行为、更新检查）跟随上游，不再本地维护。

## 构建

前置条件与上游一致，见 `apps/desktop/packaging/README.md` 的 Linux 章节：Ubuntu 24.04 系、
Node 满足根 `package.json` 的 `engines`、pnpm `11.28.5`、`zip`（Actions 侧）、可访问
npm registry 与 GitHub。

本地产出 AppImage + deb（unsigned）：

```sh
pnpm install --frozen-lockfile
DSH_DESKTOP_TARGET_PLATFORM=linux DSH_DESKTOP_TARGET_ARCH=x64 \
DSH_DESKTOP_UNSIGNED=1 DSH_DESKTOP_APP_ID=com.deepseek.harness.linux \
DSH_DESKTOP_LINUX_FEED_URL=https://github.com/catwithoutear/deepseek-harness/releases/download/linux-nightly \
pnpm --dir apps/desktop exec tsx scripts/package-target.ts linux-x64 --unsigned \
  --build-version "0.3.0-rc.1.$(date -u +%Y%m%d).1"
```

产物在 `apps/desktop/.desktop-build/targets/linux-x64/unsigned-artifacts/`：

- `deepseek-harness-<版本>-linux-x86_64-unsigned.AppImage`
- `deepseek-harness-<版本>-linux-amd64-unsigned.deb`
- 设置了 `DSH_DESKTOP_LINUX_FEED_URL` 时，electron-builder 同时生成 `nightly-linux.yml`
  并写入 `resources/app-update.yml`（generic provider，channel `nightly`）

不设置该变量时不生成 feed，更新功能关闭。

## 运行与安装

AppImage：

```sh
chmod +x deepseek-harness-*-linux-x86_64-unsigned.AppImage
./deepseek-harness-*-linux-x86_64-unsigned.AppImage
```

没有 FUSE 时加 `--appimage-extract-and-run`；装了 AppImageLauncher 时双击可能被它接管。

deb（Debian / Ubuntu / Mint）：

```sh
sudo apt install ./deepseek-harness-*-linux-amd64-unsigned.deb
```

安装后应用位于 `/opt/DeepSeek Harness/`，菜单项是 “DeepSeek Harness”，
卸载用 `sudo apt remove deepseek-harness`；deb 会注册 `dsh://` 协议处理。

窗口行为：关闭窗口隐藏到系统托盘（需要支持 StatusNotifier / appindicator 的面板，
Cinnamon、KDE、装了 AppIndicator 扩展的 GNOME 都可以）；托盘提供“打开 / 退出”，
单击图标重新显示窗口。面板没有 StatusNotifier 主机时托盘创建失败，此时关闭窗口直接退出，
不会留下找不到入口的后台进程。

首次启动在 `$DSH_HOME`（默认 `~/.dsh`）下准备 `profiles/desktop`，与 CLI `dsh`
共享会话、凭据和工作区，但可执行包与插件锁文件相互独立。

## 自动更新（nightly 通道）

- 发布位置：GitHub Release 固定 tag `linux-nightly`（滚动覆盖），feed 名 `nightly-linux.yml`
- 同一份 feed 也以 `stable-linux.yml` 发布：桌面端默认更新通道是 `stable`，只有显式解锁才切到
  `nightly`；fork 只有一个滚动通道，两个文件名指向完全相同的字节和签名
- feed 同时列出 `.AppImage` 和 `.deb`，各自的 updater 读取自己那一项
- deb 安装：electron-builder 写入 `resources/package-type=deb`，electron-updater 选
  `DebUpdater`，下载后通过 `pkexec`/`sudo` 执行 `dpkg -i` 并重启。
  Electron 的 Linux sandbox 会让主进程带 `NoNewPrivs=1`，直接 spawn `pkexec` 会得到
  `pkexec must be setuid root`（exit 127）；本 fork 的 electron-updater 工作区补丁检测到
  该标志时改走 `systemd-run --user --wait --pipe --collect`，因此 deb 自动安装需要
  systemd 用户实例和一个图形 polkit agent
- AppImage 安装：`AppImageUpdater` 依赖 `APPIMAGE` 环境变量原位置换文件
- 版本号：`<上游 productVersion>.<UTC 日期>.<run number>`，semver 上严格递增；
  `latest` 通道不接受 prerelease，所以固定用 `nightly`
- 首次必须手动安装一个带 feed 的发布版；更早的手工构建没有 `app-update.yml`

## 包签名

- 密钥：`DeepSeek Harness Linux Builds (catwithoutear fork)`，指纹
  `F1160134168931A19A907B397BD571A1F9DACC1B`，公钥 `apps/desktop/linux-signing-key.asc`
- 私钥只在 Actions secret `LINUX_GPG_PRIVATE_KEY`；密钥 ID 在仓库 variable `LINUX_GPG_KEY_ID`
- 每个 `.AppImage`、`.deb`、`nightly-linux.yml`、`SHA256SUMS` 都有 detached `.asc`
- 手动签名：`pnpm --dir apps/desktop exec tsx scripts/sign-linux-artifacts.mjs`
- 验证：

```sh
gpg --import linux-signing-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c SHA256SUMS
```

限制：electron-updater 自身只校验 feed 里的 sha512，不校验 GPG；签名用于人工/脚本验证与
发布链溯源，不是应用内强制的安装门槛。

## 发布流程（GitHub Actions）

`.github/workflows/linux-release.yml`：

1. **每天 02:00（Asia/Shanghai）** 判定一次，另有手动 dispatch（`force=true` 强制重发）
2. checkout `linux`，fetch `upstream/master`，统计领先/落后并写进 run summary
3. 计算构建指纹 `<upstream commit> <patch digest>`（`git diff --binary upstream/master...HEAD`
   的 sha1）：与滚动 release 里的 `build-fingerprint.txt` 相同且未 force 时跳过
4. `linux` 还没包含当前上游 base 时**直接失败**，并在 run summary 写明该往哪个提交 rebase
5. `package` job 固定 checkout `prepare` 记录的精确 `build_commit`，在 `ubuntu-24.04` 上
   构建 AppImage + deb 并注入 feed 与 build version
6. 导入 GPG 私钥，签名全部产物并生成 `SHA256SUMS`
7. 先创建绑定构建 commit 的 `linux-v<buildVersion>` 草稿，上传安装包、签名、公钥、feed、
   校验和与构建指纹，逐个比对资产 SHA-256 与大小后发布归档
8. 更新 `linux-nightly` 滚动 release：先补传带版本二进制与签名，再以
   `staged-<buildVersion>-*` 上传小型元数据并核验，通过资产 ID 把旧文件改名为
   `previous-<buildVersion>-*` 后再改名切换；失败按资产 ID 逆序恢复。GitHub 没有多资产
   原子切换，切换窗口内可能短暂缺文件
9. 切换成功后按 run 号保留最近 **6 个** `linux-v*` 归档（含本次），删更老的；最后提交
   `build-fingerprint.txt`，避免失败后被下次判定误跳过；随后清理滚动通道多余资产（只告警）

workflow **不回推分支提交**，`contents: write` 只用于发布 release 与 tag。`linux` 的 rebase
是人工动作：`git fetch upstream master && git rebase upstream/master` 后
`git push --force-with-lease`。

## 回滚到历史构建

从 GitHub Releases 选保留范围内的 `linux-v<buildVersion>`，下载该版 `.deb` 或 `.AppImage`、
对应 `.asc`、公钥与 `SHA256SUMS`，按上面的步骤验证后安装。deb 可在完全退出应用后用
`sudo dpkg -i ./<旧版本>.deb` 降级；AppImage 可直接启动保留的旧文件。归档里的 feed 记录的是
该版资产，不是独立通道；安装包内的更新源仍指向 `linux-nightly`。

保留安装包不等于能回退数据格式：升级前备份 DSH HOME（通常 `~/.dsh`）与桌面端用户数据；
若新版已迁移数据，回滚要用兼容备份。历史保留从启用归档时开始。

## 已知限制

- 未做平台代码签名（产物名仍带 `-unsigned`），只有 GPG detached 签名，`apt` 不会自动校验
- 应用内更新不校验 GPG（只校验 sha512）；AppImage 更新要求以 AppImage 方式启动；
  deb 更新需要 `pkexec`/`sudo` 授权
- 自动更新跟随滚动 `linux-nightly`；最近 6 个构建另存归档供手动回滚，不提供应用内一键降级
- 只验证 x64；`linux-arm64` 未加入构建目标
- 菜单快捷键、zenity/kdialog 目录选择等 Linux 分支沿用上游实现，未做发布级 QA
- 版本号是“上游 productVersion + UTC 日期 + run number”，不是上游版本号本身

## 相对上游的改动

| 文件 | 改动 |
| --- | --- |
| `apps/desktop/scripts/electron-builder-config.mjs` | `linux` 增加 `deb` 目标、deb 维护者/分类、`syncDesktopName`，附带 `tray.png`；`DSH_DESKTOP_LINUX_FEED_URL` 为 unsigned Linux 构建注入 generic feed（channel `nightly`） |
| `apps/desktop/src/main.ts` | Linux 也创建托盘、为窗口设置 `_NET_WM_ICON`（任务栏图标）；面板无 StatusNotifier 导致托盘缺失时，关窗直接退出而非隐藏 |
| `apps/desktop/resources/tray.png`、`resources/linux-icons/`、`scripts/render-linux-icons.ts` | Linux 托盘位图与 16–512 px 的 hicolor 应用图标集（`pnpm --dir apps/desktop run render:linux-icons` 重新生成） |
| `apps/desktop/scripts/sign-linux-artifacts.mjs`、`linux-signing-key.asc` | AppImage/deb/feed/SHA256SUMS 的 detached GPG 签名与公钥 |
| `apps/desktop/scripts/publish-linux-release.mjs` | 先验证版本归档、再切换滚动通道、最后保留最近 6 个版本；`--archive-only` 只为历史产物补归档 |
| `.github/workflows/linux-release.yml` | 每天检测上游与基座 → 固定构建 SHA 打包 → 签名 → 双轨发布；不回推 `linux` |
| `pnpm-workspace.yaml`、`patches/electron-updater@6.8.9.patch` | deb 自动安装绕开 Electron 的 `no_new_privs`（否则 pkexec 必然 exit 127） |
| `apps/desktop/tests/installer-packaging.spec.ts`、`main-startup.spec.ts`、`prepare-runtime-patches.spec.ts` | 随 deb 目标、Linux 托盘菜单与本地较慢的工作区补丁分类更新断言 |
