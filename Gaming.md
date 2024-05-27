## AMD GPU Drivers
The drivers for the AMD GPU are available in the kernel itself.

To check all the available devices connected through the PCI,
```bash
lspci -k
```

From the output of this command, find the AMD GPU device and make sure that the Kernel driver that is in use is 'amdgpu' (not 'radeon')

If the kernel driver used is 'radeon', we need to modify the GRUB entry for the system and add few kernel arguments when loading the OS.
Below are the kernel arguments to add in GRUB.

```
radeon.si_support=0 radeon.cik_support=0 amdgpu.si_support=1 amdgpu.cik_support=1 amdgpu.dc=1 amdgpu.dpm=1 amdgpu.modeset=1
```