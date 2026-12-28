# K90 零虚拟机 FairPlay / APNs / NAC 移植 — 构建阶段

## 当前阶段

Stage 0：在公开 fork 上用 GitHub Actions 构建 **未修改的 v0.3.9 K90 内核基线**，先证明 macOS 构建链路可用。

- 目标仓库：`lulululu0811/hackios-redmi-k90-annibale`（公开 fork）
- 分支：`ci/kernel-baseline`
- 内核源：`iola1999/hackios-xnu-kernel-redmi-k90-annibale` @ `2e41e14988f7c60a456a567a0230074489e6ae61`（v0.3.9）
- Workflow：`.github/workflows/kernel-baseline.yml`
- 触发：推送该 workflow 到 `ci/kernel-baseline`（push 事件）或手动 `workflow_dispatch`
- 产物：`mach.development.bcm2837` + `kernel-build.log`

## 本机已完成

- v0.3.9 镜像已合成并交付：`D:\hackios-k90\upgrade-v0.3.9\`，尚未刷入。
- 参考仓库与 K90 源码已 clone 到 `D:\hackios-k90\ref-nx789j-src`、`D:\hackios-k90\k90-userland-039`、`D:\hackios-k90\k90-kernel-039`。
- 设计依据：内核构建需要 macOS + Xcode（`xnu26/apply.sh` → `deps-macos.sh` → `exporthdrs` → `stage2` → `mk-ath12k.sh` → `build-macos.sh`）；用户态完整构建需要 iOS 26 的 `ios26` 树，后续阶段单独处理。

## 推送

Git 数据写工具已启用。将本 README 与 workflow 一起推送到 `ci/kernel-baseline`（从 `main` 创建），push 即触发 macOS 构建。首次运行如失败，按 Actions 日志修 workflow，再继续 Stage 1。

1. 创建分支 `ci/kernel-baseline`。
2. 推送两个文件：`.github/workflows/kernel-baseline.yml`、`port-nx789j/README.md`。
3. 推送后 workflow 在 macOS runner 上启动；构建结果见该仓库 Actions 页面。

## 运行记录

- 2026-12-28：首轮 run `52297687139` 未获得 runner，任务在 15 分钟后被取消。检查标注为 `The job was not acquired by Runner of type hosted even after multiple attempts`，附注提示 `macos arm64` runner 容量紧张。曾改用 `macos-26` 并重新触发，但后来核对标签表发现它仍是 arm64。

- 2026-12-28：核对 actions/runner-images 标签表后确认：`macos-latest`、`macos-15`、`macos-26` 实际都指向 **arm64** 镜像；x64 镜像是 `macos-latest-large`、`macos-26-intel`、`macos-26-large`、`macos-15-large`、`macos-15-intel`。因此前三次排队都落在 arm64 池。已改为标准 x64 的 `macos-15-intel`，并在构建前显式 `xcode-select` 到镜像自带的 Xcode 26.3。

- 2026-12-28：`macos-15-intel` 的 run `52305343194`（job `161762172669`）也在 15 分钟后被取消，标注同样是 `The job was not acquired by Runner of type hosted even after multiple attempts`。公开仓库普遍报告 macOS hosted runner 容量不足（如 thelfer/tfel#1557、hunterphillips/scout#59、Sanne/incus-spawn#2298）。已改试 `macos-26-intel`（同为标准 x64），并把 Xcode 选择改为自动选择已安装的 Xcode 26.x。

## Workflow 说明

- runner：`macos-26-intel`（x64，默认 Xcode 26.6）；新增“Select Xcode 26”步骤会自动选择任意已安装的 Xcode 26.x，然后由“Verify Xcode 26”校验。
- 安装 `make`、`unifdef`、`coreutils`；若 macOS 自带 `readlink` 不支持 `-f`，给 `tools/mk-ath12k.sh` 注入 GNU `readlink` shim。
- 所有命令 tee 到 `kernel-build.log`；即使失败也上传日志。
- 首次运行约需数十分钟到数小时；上传产物保留 14 天。
