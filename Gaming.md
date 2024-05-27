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

## Install Vulkan

### NVIDIA GPUs

```bash
sudo pacman -S --needed nvidia-dkms nvidia-utils lib32-nvidia-utils nvidia-settings vulkan-icd-loader lib32-vulkan-icd-loader
```

### AMD GPUs

```bash
sudo pacman -S --needed lib32-mesa vulkan-radeon lib32-vulkan-radeon vulkan-icd-loader lib32-vulkan-icd-loader
```

### Intel GPUs

```bash
sudo pacman -S --needed lib32-mesa vulkan-intel lib32-vulkan-intel vulkan-icd-loader lib32-vulkan-icd-loader
```

## Steam and Lutris

To install Windows games in Linux, we need to have a windows runtime, for this we are using Wine. WineTricks program is used to install any dependencies into our Wine Prefix. (like VSCpp 2012, etc.)

```bash
yay -S wine winetricks
```

We are using proton to install our games in a default wine prefix, to install any version of proton, we have to install 'protonup-qt'

```bash
yay -S protonup-qt
```

Finally we have to install Lutris and Steam as the launchers for the games
(Some games requires Steam to launch the game. So install both Lutris and Steam)

```bash
yay -S steam lutris
```

### Install Proton Versions

Once steam/lutris is installed, Install the required version of Proton to Lutris or Steam using ProtonUp-Qt tool.
(Use the ProtonGE for FSR support for the games)

## APP ID issues in some games

If you face any launch issues related to the APP ID for steam supported games, Add a new parameter while launching the game

STEAM_COMPAT_APP_ID=0