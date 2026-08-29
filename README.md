# Sew-Kernel-OKI

Sew Kernel 移植到一加（OPLUS）设备的独立产品线。与主线 Sew Kernel
（android_gki_kernel_5.15_common，小米 nuwa/vermeer）**完全独立维护**。

## 当前目标设备

**一加 Ace 2 Pro**（PJA110，SM8550 / 骁龙 8 Gen 2，ColorOS 16）

## 源码架构说明（重要）

一加/OPPO 的 GKI 开源体系是**三层结构**，本仓库对应的是 common 层：

| 仓 | 内容 | WALT |
|---|---|---|
| `android_kernel_common_oneplus_sm8550`（本仓库基线） | GKI common（Linux 5.15.180，QCOM release `android13-5.15-2025-05_r6`，含 qcom KMI 符号表） | ❌ 无 |
| `android_kernel_oneplus_sm8550` | **完整 vendor 内核源码**（含 `kernel/sched/walt/`、完整 sched/cpufreq） | ✅ 有 |
| `android_kernel_modules_and_devicetree_oneplus_sm8550` | vendor 模块 + DTS | — |

官方 boot.img 内核产自设备仓（带 WALT）。本仓库基于 common 层构建，
**真机 vendor 调度模块（依赖 WALT vendor hook）的兼容性待实机验证**——
这是当前已知的最大风险点。若验证失败，正确路径是迁移到设备仓基线重做移植。

## 5.15 世代 OKI 源码图谱（OnePlusOSS）

5.15 内核世代（SM8550/骁龙 8g2）**只有 sm8550 一个 common 仓**：

- sm8450（8g1）/ sm8475（8+g1）→ Linux 5.10
- sm8550（8g2）→ Linux **5.15** ← 本仓库
- sm8650（8g3）及以后 → Linux 6.1+

sm8550 common 仓分支按机型 × 系统代：
`oneplus/sm8550_{t_13.1|u_14.0.0|v_15.0.0|b_16.0.0}_{ace_2_pro|oneplus11|oneplus_12r|ace_3|oneplus_open}`

OPPO 品牌（Find X6 Pro / Find N3，同 SM8550）在 oppo-source 有孪生仓
`android_kernel_common_oppo_sm8550`（同为 5.15.180 系）。

## 移植的 Sew 特性

- binder_sched_opt（R7.6 重写版，transaction_received/restore_priority hooks）
- sew_audit LSM（重复模块拦截 + 模块路径拦截）
- KSHRINK_SLABD / KSHRINK_LRUVECD（memcg 所有权收缩）
- SEW_MMAP_BYPASS（interactive cpuset 限定）
- MI_RMAP_EFFICIENCY（回收期 rmap 优化）
- SEW_ALLOC_ADJUST、throttle bypass hook、binder kvcalloc
- ZSTDH 压缩、LZ4HC zram 后端
- ipset 全家桶 + BBR TCP（默认拥塞算法，含 TCP_CONG_ADVANCED 门控）
- CRC 校验移除（vendor 模块版本不符放行）
- ThinLTO 构建

有意不移植：DRM 校验移除（5.15.180 无目标函数）、unionpower（小米 mihw 专属）、
lz4jo（已废弃）、OPLUS_SCHED_TUNE（依赖未开源 vendor 仓）。

## 对一加开源树的修复（原版不可编译）

OnePlusOSS 的 common 仓直接编译 gki_defconfig 必挂，本仓库移除了四处
指向未开源 vendor 仓的死引用：

1. `init/Kconfig` source `kernel/oplus_cpu/sched/Kconfig`（gitlink 占位）
2. `drivers/soc/Kconfig` source `drivers/soc/oplus/storage/Kconfig`
3. `drivers/soc/Makefile` `obj-y += oplus/storage/`
4. `gki_defconfig` `CONFIG_OPLUS_SCHED_TUNE=y`

## 构建

```bash
make ARCH=arm64 LLVM=1 O=out gki_defconfig
make ARCH=arm64 LLVM=1 -j16 O=out
```

WSL clang 19 实测可用（官方指定 r450784e）。

## Releases

见 [Releases](https://github.com/djt889/Sew-Kernel-OKI/releases)。
刷入前务必备份原 boot.img / 确认可 fastboot 回滚；需解锁 BL。
