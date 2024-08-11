## Easy install
Install the dotfiles using the command below
```bash
curl -o- https://raw.githubusercontent.com/thadathilsinan/linux_setup/main/install.sh > install_dot.sh && bash install_dot.sh
```

If evolve is not working properly, then do
```bash
sudo chown -R $USER:$USER <flutter-installation-home-dir>
```

If there are any errors related to wal package,
Try to install wal using yay

### Screensharing issue
After the installation make sure that the `,bitdepth,10` at the end of the monitor configuration. Otherwise screenshare will not work properly.

### Bluetooth issues
If bluetooth is not properly working, then check if the bluetooth.service is enabled and running in your system using the 'systemctl' tool

### Fix Android emulator issues
Add the belo lines as custom config in hyprland

```
env = QT_QPA_PLATFORM,wayland;xcb
env = WLR_NO_HARDWARE_CURSORS, 1
env = WLR_RENDERER_ALLOW_SOFTWARE, 1
```

## Packages to install

xdg-user-dirs (For some apps that depends on the application directories to work)

unzip (Archive unzip tool)

hyprland (window manager)

xdg-desktop-portal-hyprland

ttf-firacode-nerd (Font)

ttf-fira-sans (Font)

xdg-desktop-portal

pavucontrol (audio control)

xautolock (Auto lock screen)

polkit-gnome

libnotify

gum

fontconfig

pacman-contrib

trizen

neovim

starship (Terminal shell customizations)

picom
***
 (X Compositor)

grim (screenshot utility)

slurp (Select a region in wayland screen)

xclip (Clipboard)

swappy (Snapshot editing tool)

python

python-pywal (Change color scheme)

sed (Stream editor)

libpulse (Volume control utils)

wireplumber (Volume control)

piperwire

pulseaudio

playerctl (Audio/ video controls)

qalculate-gtk (calculator)

rofi-wayland (App menu, Clipboard history,etc)

alacritty (terminal)

adobe-source-code-pro-fonts (fonts)

blueman (bluetooth manager)

bluez (Bluetoothe utils)

bluez-utils

bluetuith-bin (TUI for bluetooth)

brightnessctl (Brightness control)

cliphist (Clipboard history)

dunst (Notification daemon)

emote (Emoji picker)

enchant (Spell check)

figlet

fuse2 (To execute app images)

fuse3

git

hypridle (Lock screen idle state management)

hyprcursor

hyprlang

hyprlock (Lock screen)

hyprpaper (Wallpaper engine)

imagemagick

icu

jansson (JSON encode/decode)

karchive

lame (Audio player)

media-player-info

mousepad (Text editor)

mpv (media player)

nautilus (File manager)

networkmanager (network manager)

network-manager-applet

nwg-look (GTK theme manager)

evolve (GTK theme manger, THIS IS NOT AVAILABLE IN ARCH REPO SEPERATE DOWNLOAD NEEDED)

otf-font-awesome

pango

pfetch (Terminal OS details viewer)

swww (Wallpaper manager)

swww-debug

upower

waybar (Top bar)

wlogout (Logout screen)

wal (Color schemes generator)

