# FQA | 知识星球

**URL:** https://wiki.abitacc.com/home/Qemu/FQA

**Path:** home/Qemu/FQA

---

 

FQA

 

How to pass Ctrl-C to the guest when running qemu with -nographic?

https://unix.stackexchange.com/questions/167165/how-to-pass-ctrl-c-to-the-guest-when-running-qemu-with-nographic

In your shell, before you run qemu, run "stty intr ^]" to change the interrupt key from ^c to ctrl-]

That way, ctrl-c will be passed through to qemu, but you can still interrupt qemu itself by pressing ctrl-]


Qemu upstream Patch追踪

Support of Virtual CPU Hotplug for ARMv8 Arch
https://lore.kernel.org/qemu-devel/c2dce623-ee44-47d5-b9cb-73481a86b75f@redhat.com/T/#t
ARM Cortex-R52 Support
[PATCH v6 0/7] Add ARM Cortex-R52 CPU
https://lore.kernel.org/qemu-devel/3132236c-93f6-70fa-a10b-b7bdf5afbc92@linaro.org/T/#t
Run XEN or Zephyr on Cortex-R52
https://lore.kernel.org/qemu-devel/28bfa9ad-f8dd-d195-ec66-fbd2d78d170c@rwth-aachen.de/T/#t