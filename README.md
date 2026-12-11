# PKX110 SM8750 OGKI 云编译内核

专为一加 **OnePlus 13T (`PKX110`) / ColorOS 16 `PKX110_16.0.10.500(CN01)`** 打造的精简、稳健 OGKI 内核云编译流水线。

## 核心设计原则
1. **完整保留原厂风驰/蜂鸟 OGKI**：基于一加 SM8750 `6.6.118` OGKI 开源底座，保留 `CONFIG_HMBIRD_SCHED=y` 及全部 OGKI 厂商钩子；已用真机 1068 个原厂模块离线核验导出符号与 CRC。
2. **不引入不稳定的内存/压缩魔改**：`RCU_LAZY`、`MGLRU`、`BBR` 沿用原厂基线状态，不额外改动；LZ4/ZSTD 升级降为默认关闭的实验选项（本机 zram 使用 zstd）。
3. **纯净隐藏路线**：默认**无内置 Root**，内核版本串锁定为本固件原厂值 `6.6.118-android15-8-g93e223c276e7-abogki500782043-4k`（取自 system_dlkm 模块 vermagic），IKCONFIG 中 `LOCALVERSION`/`LOCALVERSION_AUTO` 与原厂一致；刷入后用 **LKM 修补 `init_boot`**。保留可选内置 `KSU`/`SUSFS` 开关。
4. **可选增强**：Re-Kernel（配合 NoActive，当前仅 binder/信号通知）、IP_SET + IPv6 NAT（适配 box_for_root，隐藏 VINTF 弹窗）、基带保护 BBG（拦截 root 进程写入 modem/persist/recovery 等分区）。

## 构建安全
- 源码、补丁、BBG、AnyKernel3 与 Actions 全部锁定到具体提交；补丁先 `--dry-run`，任何失败即中止构建。
- 构建 job 只读权限，发布由独立 job 完成。
- 编译后自检版本横幅、关键配置与 Root 残留，不符合即不发布。

## 已知限制
- 构建时间戳尚未对齐 16.0.10.500 原厂内核（需原厂 `boot.img` 才能取得）。
- 仅适配 `16.0.10.500`；**OTA 后请勿沿用**，更新固件需重新核验模块兼容性。
- 刷机包开启机型校验（`OP60F5L1` / `PKX110`），部分第三方 Recovery 属性不同可能会被拒绝刷入。

## 使用方法
- 推送 workflow 到 `main` 会自动跑一轮默认配置（纯净 LKM 底座 + 风驰 + Re-Kernel + 网络增强 + 基带保护）。
- 也可在 **Actions → Build PKX110 SM8750 OGKI Kernel → Run workflow** 手动勾选参数，编完自动发布到 **Releases**（附 `.sha256`）。
- 刷机前请先备份当前正常的 `boot` 与 `init_boot` 分区。
