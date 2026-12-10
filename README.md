# PKX110 SM8750 OGKI 云编译内核

专为一加 **OnePlus 13T (`PKX110`) / ColorOS 16 (SM8750)** 打造的精简、稳健、低功耗 OGKI 内核云编译流水线。

## 核心设计原则
1. **完整保留原厂风驰/蜂鸟 OGKI**：基于一加 ColorOS 16 SM8750 `6.6.118` 开源底座，保留 `CONFIG_HMBIRD_SCHED=y` 及全部 OGKI 厂商钩子，不阉割原厂稳定性。
2. **正向低功耗不伤体验**：开启 `RCU_LAZY`、`MGLRU`、`Re-Kernel`（配合 NoActive 墓碑冻结）、稳定版 `LZ4 1.10.0 + ZSTD 1.5.7`、`BBR` 及 `IP_SET` / IPv6 NAT（带 VINTF 弹窗隐藏补丁），拒绝不稳定的实验性 Swap 魔改。
3. **纯净隐藏路线**：默认构建**无内置 Root 底座**，并在编译期锁死原厂签名 `android15-8-g29d86c5fc9dd-abogki428889875-4k`、`kleaf@build-host` 与时间戳，刷入后配合 **LKM 方式修补 `init_boot`**；同时保留一键切换内置开源 `KSU` / `SUSFS` 开关。

## 使用方法
- 推送到 `main` 分支会自动跑一轮默认配置（纯净 LKM 底座 + 风驰 + Re-Kernel + 网络增强 + 基带保护）。
- 也可在仓库 **Actions → Build PKX110 SM8750 OGKI Kernel → Run workflow** 按需勾选参数手动触发，编完自动上传至 **Releases**（附带 `.sha256` 校验文件）。
- 刷机前请先备份当前正常的 `boot` 与 `init_boot` 分区。
