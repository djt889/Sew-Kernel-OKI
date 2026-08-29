# trace hooks 对齐

include/trace/hooks/vmscan.h 与 mm.h 从 Sew 最终态对齐拷贝，
补齐 throttle_direct_reclaim_bypass 等 hook 声明（编译期暴露的缺失）。
