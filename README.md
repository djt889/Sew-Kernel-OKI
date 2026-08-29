# Sew-OKI 修改整理（R1 → R2）

> 本分支（customizations-docs）为 **orphan 文档分支**，不含内核源码。
> 按**特性**整理 OKI 线（main 分支）相对一加原版基线的全部修改。
> 基线：OnePlusOSS `android_kernel_common_oneplus_sm8550`（`oneplus/sm8550_b_16.0.0_ace_2_pro`，Linux 5.15.180，QCOM release android13-5.15-2025-05_r6，ColorOS 16.0.3.500 CN01）
> 主分支 main 为 R2 快照（单 commit 起点历史，逐 commit 审计链见本分支 features/）

## 特性总览

| # | 特性 | 移植方式 | 来源 |
|---|---|---|---|
| 01 | CRC 校验移除 | patch 干净 apply | Sew/hfdem 87a75c23a445 |
| 02 | binder_sched_opt（R7.6 重写版） | 最终态整文件拷贝（536 行） | Sew R2 引入→R7.6 重写 |
| 03 | KSHRINK_SLABD | 最终态整文件拷贝（slabd.c/slabd.h） | Sew R3 |
| 04 | KSHRINK_LRUVECD | 最终态整文件拷贝（kshrink_lruvecd.c/.h） | Sew R7.4 |
| 05 | SEW_AUDIT_LSM | 最终态整文件拷贝 + 集成点手工 | Sew R7.2 |
| 06 | SEW_MMAP_BYPASS | 最终态整文件拷贝 | Sew R7（0c31f9041bf2） |
| 07 | MI_RMAP_EFFICIENCY | 最终态整文件拷贝 | Sew R5（通用 mm 代码） |
| 08 | SEW_ALLOC_ADJUST | patch（fuzz） | Sew R7 |
| 09 | ZSTDH 压缩 | patch 链（C1）+ defconfig 开关 | Sew R6.3/R7/R7.1 |
| 10 | LZ4HC zram | patch（C1） | Sew R6.2 |
| 11 | ipset + BBR | R2 直接持久化进 defconfig | Sew R6/R7.7 同款修复 |
| 12 | throttle bypass + binder kvcalloc | patch 核心 hunks 精准提取（--include） | Sew R7 |
| 13 | trace hooks（vmscan.h/mm.h） | 最终态对齐 | Sew 08/14/22 补丁 |
| 14 | ThinLTO | patch（C1） | Sew R7.6 |
| 15 | 一加开源坑修复 | 手工（4 处 vendor 占位死引用） | 本项目发现 |
| 16 | LOCALVERSION / defconfig 收口 | 手工 | 本项目 |

## 有意不移植

- DRM 校验移除：5.15.180 无目标函数（5.15.184 才进上游），天然无此问题
- unionpower：小米 mihw 专属（drivers/mihw/）
- lz4jo：Sew 已废弃
- OPLUS_SCHED_TUNE：依赖一加未开源 vendor 仓（kernel/oplus_cpu 为 gitlink 占位）

## R1 → R2 修复记录

- R2（2026-08-29）：ipset+BBR 持久化进 gki_defconfig，含 TCP_CONG_ADVANCED
  门控（不开此项 BBR 符号在 Kconfig 不可见，配置静默丢弃）。与 Sew 正式版
  R7.7 同款修复。

## 一加开源树修复明细（原版不可编译）

1. init/Kconfig: source kernel/oplus_cpu/sched/Kconfig → 移除（gitlink 占位）
2. drivers/soc/Kconfig: source drivers/soc/oplus/storage/Kconfig → 移除
3. drivers/soc/Makefile: obj-y += oplus/storage/ → 移除
4. gki_defconfig: CONFIG_OPLUS_SCHED_TUNE=y → 移除

## 逐 commit 审计链（快照前的移植历史）

R6 ipset+BBR 结构 → R6.2 LZ4HC → CRC 移除 → zstdh → zstdh hash 修复 →
alloc_adjust → ThinLTO → 核心特性手术移植（6 文件最终态+hooks+集成+defconfig）→
trace hooks 对齐 → oplus 占位修复 → kshrink_lruvecd.h 补齐 →
defconfig ZSTDH/LOCALVERSION 收口 → slabd.h + oplus/storage Makefile 修复 →
R2 ipset/BBR 持久化
