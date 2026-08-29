# ipset + BBR（R2 修复）

R2 将 20 项配置直接持久化进 gki_defconfig（不再依赖 jiuxia_r6.fragment——
make gki_defconfig 从不合并 fragment）。含 TCP_CONG_ADVANCED 门控。
BBR 为默认拥塞算法（DEFAULT_TCP_CONG=bbr）。与 Sew 正式版 R7.7 同款修复。
