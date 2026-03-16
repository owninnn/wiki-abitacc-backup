# Kernel bringup问题 | 知识星球

**URL:** https://wiki.abitacc.com/home/problems/issue1

**Path:** home/problems/issue1

---

介绍

验证启动SPL+ATF+U-Boot+Kernel，内核卡住，无法进入串口命令行，此现象背后隐藏了多处问题，问题主要集中在ATF的GIC和CPU初始化上，我们慢慢地揭开谜底。

~/24-Xen/qemu/build/qemu-system-aarch64 -M lmt-virt,virt=on,secure=on -m 4G -display none -device loader,addr=0x0,file=/home/charleye/25-LMT/uboot/u-boot-2022.10/spl/u-boot-spl.bin,cpu-num=0 -device loader,addr=0x400104000,file=/home/charleye/25-LMT/01-Images/bl31.bin -device loader,addr=0x400200000,file=/home/charleye/25-LMT/uboot/u-boot-2022.10/u-boot.bin -serial stdio -monitor telnet:127.0.0.1:55555,server,nowait -semihosting
Copy

 

现象1

卡在[ 1.569000] printk: console [ttyS0] printing thread started不再继续往下进行，串口输入也没有反应

通过日志，也不能有效看出哪里出现问题了，那我先用gdb看内核卡在哪里，以及栈回溯怎么样？

~/24-Xen/qemu/build/qemu-system-aarch64 -M lmt-virt,virt=on,secure=on -m 4G -display none -device loader,addr=0x0,file=/home/charleye/25-LMT/uboot/u-boot-2022.10/spl/u-boot-spl.bin,cpu-num=0 -device loader,addr=0x400104000,file=/home/charleye/25-LMT/01-Images/bl31.bin -device loader,addr=0x400200000,file=/home/charleye/25-LMT/uboot/u-boot-2022.10/u-boot.bin -serial stdio -monitor telnet:127.0.0.1:55555,server,nowait -semihosting -s -S
Copy

另外开一个终端，执行aarch64-none-linux-gdb vmlinux或者后面用 add-symbol-file /path/to/vmlinux进行加载调试符号