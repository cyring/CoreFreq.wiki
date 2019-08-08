_CoreFreq_ is incompatible with the below softwares.  
(due to processor registers conflicts)

- numatop

- nmi_watchdog  
In [watchdog_hld.c](http://lxr.free-electrons.com/source/kernel/watchdog_hld.c#L142)  
`int watchdog_nmi_enable(unsigned int cpu)`

- perf  
- pmu_intel  
In [pmu_intel.c](http://lxr.free-electrons.com/source/arch/x86/kvm/pmu_intel.c#L38)  
`static void reprogram_fixed_counters(struct kvm_pmu *pmu, u64 data)`  
In [core.c](http://lxr.free-electrons.com/source/arch/x86/events/intel/core.c#L1931)  
`static void intel_pmu_nhm_workaround(void)`  

_CoreFreq_ does not run well with the followings:  

- Kernel Crash Dump  
  Using kernel 3.10 , issues happen in kmem_cache_alloc() and kmem_cache_destroy() functions  
```
# edit /etc/default/grub and append the following arguments to GRUB_CMDLINE_LINUX
GRUB_CMDLINE_LINUX="nmi_watchdog=0 crashkernel=0"
# update Grub configuration and reboot
grub2-mkconfig -o /boot/grub2/grub.cfg
shutdown -r now
```

- qemu-system-x86_64  
  when running qemu with argument -cpu <model> , QEMU takes the leadership on the PMC counters;
some MSR registers are not implemented thus ratios are unavailable.  

- k10temp module: _CoreFreq_ claims an exclusive access to the SMU thermal sensors registers