
To eliminate segmentation faults, be sure to *deactivate nmi_watchdog*, before starting corefreqk.ko driver : this lets the driver access the cores counters without conflict on msr registers.

In your kernel boot loader (SysLinux, Grub) add :
nmi_watchdog=0
