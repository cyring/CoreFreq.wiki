## _CoreFreq_ is incompatible with the below softwares.  
(mostly due to processor registers usage conflicts)

### VirtualBox
`0x40000010` counter, aka [`HV_X64_MSR_VP_RUNTIME`](https://fossies.org/linux/qemu/docs/hyperv.txt), is no more available.

### nmi_watchdog  
  * symptoms  
    PMC fixed counters `CORE_PERF_FIXED_CTR1` and `CORE_PERF_FIXED_CTR2` usage conflict.  
      * see [watchdog_hld.c](https://elixir.bootlin.com/linux/latest/source/kernel/watchdog_hld.c)  
```c
int watchdog_nmi_enable(unsigned int cpu)
```
  * workaround: two solutions.
1. In your kernel boot loader (SysLinux, Grub) add:
```
nmi_watchdog=0
```
  2. Build _CoreFreq_ with APERF and MPERF registers.  
   _remark: this is since the default configuration_  
```
make MSR_CORE_PERF_UCC=MSR_IA32_APERF MSR_CORE_PERF_URC=MSR_IA32_MPERF
```


### pmu_intel  
  * symptoms  

    PMC fixed counters `CORE_PERF_FIXED_CTR1` and `CORE_PERF_FIXED_CTR2` usage conflict.  

  * see `pmu_intel.c`  

```c
static void reprogram_fixed_counters(struct kvm_pmu *pmu, u64 data)
```  

  * see `core.c`  

```c
static void intel_pmu_nhm_workaround(void)
```  

  * workaround  

```
make MSR_CORE_PERF_UCC=MSR_IA32_APERF MSR_CORE_PERF_URC=MSR_IA32_MPERF
```

### numatop
  * symptoms  
    tbd
  * workaround  
    tbd

## _CoreFreq_ does not run well with the followings:  

### Kernel Crash Dump  
  * symptoms  
  using kernel 3.10 , issues happen in kmem_cache_alloc() and kmem_cache_destroy() functions  
  * workaround  
    disable crashkernel from the Kernel command line  
```
# edit /etc/default/grub and append the following arguments to GRUB_CMDLINE_LINUX
GRUB_CMDLINE_LINUX="nmi_watchdog=0 crashkernel=0"
# update Grub configuration and reboot
grub2-mkconfig -o /boot/grub2/grub.cfg
shutdown -r now
```

### qemu-system-x86_64  
  * symptoms  
    when running qemu with argument -cpu <model> , QEMU takes the leadership on the PMC counters;
some MSR registers are not implemented thus ratios are unavailable.  
  * workaround  
```
qemu-system-x86_64 -enable-kvm -cpu max,hv-runtime
```

### perf  
  * symptoms  
    PMC fixed counters `MSR_CORE_PERF_FIXED_CTR0`, `CORE_PERF_FIXED_CTR1` and `CORE_PERF_FIXED_CTR2` usage conflict.  
  * workaround  
```
make MSR_CORE_PERF_UCC=MSR_IA32_APERF MSR_CORE_PERF_URC=MSR_IA32_MPERF
```  
   _remark: this will only solve the UCC and URC counters, not the INST counter_  


### `k10temp`, `edac`, and other `Zenpower` kernel modules
  * symptoms  
   AMD processors of Zen architecture will freeze after a while.  

    _CoreFreq_ **must not share** the **SMU registers** access with any module that makes use of the Linux kernel function [`amd_smn_read()`](https://elixir.bootlin.com/linux/latest/A/ident/amd_smn_read), like `k10temp`; or which directly addresses the SMU.  
    The same issue may happen with `amd64_edac` kernel module (ECC enabled in EPYC, Threadripper)  

  * workaround  
  1. avoid running a hardware monitoring tool, based on the Linux `hwmon`, in parallel of _CoreFreq_
  2. unload or blacklist any SMU driver before starting `corefreqk.ko`  

  _CoreFreq_ claims a **unique access** to the AMD Zen architecture for thermal sensors, voltages and so on.

## Tracing issue
### Valgrind
  * symptoms
> lax-ioctls Reduce accuracy of ioctl checking.

  * workaround
```
valgrind --sim-hints=lax-ioctls -v corefreqd
```
