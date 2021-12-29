# Boot _Bare-Metal_
* Add the following arguments in the Kernel boot command line
## Intel
* Prerequisites
```
modprobe.blacklist=acpi_cpufreq,pcc_cpufreq intel_pstate=disable idle=halt tsc=unstable
```
* Recommended
```
nmi_watchdog=0 modprobe.blacklist=k10temp,i5500_temp,coretemp,intel_idle,intel_cstate,intel_uncore,acpi_cpufreq,pcc_cpufreq,intel_powerclamp,i7core_edac,intel_rapl_msr,intel_rapl_common,intel_pmc_bxt idle=halt intel_pstate=disable intel_idle.max_cstate=0 cpufreq.off=0 tsc=unstable nowatchdog
```

## AMD
* Prerequisites
```
modprobe.blacklist=acpi_cpufreq idle=halt tsc=unstable
```
* Recommended
```
nmi_watchdog=0 modprobe.blacklist=k10temp,acpi_cpufreq,rapl,intel_rapl_msr,intel_rapl_common,sp5100_tco,wmi,eeepc_wmi,asus_wmi idle=halt tsc=unstable nowatchdog
```
# TSC built-in
```
make DELAY_TSC=1 clean all
```

# Clock-Source, CPU-Freq and CPU-Idle
## Registration
* Start the _CoreFreq_ module as the clock-source provider, cpufreq and cpuidle driver
```
insmod corefreqk.ko Register_ClockSource=1 Register_CPU_Freq=1 Register_Governor=1 Register_CPU_Idle=1
```
## Control
* Inform the Kernel to switch to the _CoreFreq_' clock-source
```
echo "corefreq" > /sys/devices/system/clocksource/clocksource0/current_clocksource
```
* Start the Daemon and the Client
```
corefreqd
```
```
corefreq-cli
```
## Verification
* `Client>Settings` window
```
 CPU-IDLE driver          < ON>
 CPU-FREQ driver          < ON>
 Governor driver          < ON>
 Clock Source             < ON>
```
* `Client>Kernel` window
```
CPU-Freq driver                                            [  corefreqk-perf]
Governor                                                   [ corefreq-policy]
CPU-Idle driver                                            [  corefreqk-idle]
  Idle Limit                                               <              C7>
```
