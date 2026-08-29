# 03-kshrink_slabd

移植方式：从 Sew 主线 HEAD 最终态整文件拷贝（跳过历史演进链，等效于全部中间补丁之和）。

涉及文件：mm/slabd.c + mm/slabd.h

集成点：对应 Makefile/Kconfig 行由 15-base-fixes 中的集成提交加入。
