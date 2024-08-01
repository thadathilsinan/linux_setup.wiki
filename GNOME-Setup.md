# Set the Screen scaling
Since the fractional scaling will make the XWayland apps blurry, its always better to adjust the size of the font to make the scaling comfortable.

To do this follow the steps below:
1. Install the "Tweaks" app
2. Change the font scaling to 1.2 (This value looks better in a 1080p display)

# Set the mouse scrolling speed
By default the mouse scrolling may be not good, and may feel like the scroll speed too fast. To fix this there is no GUI way or method provided by the GNOME DE. We need to install and setup an extrnal tool for this.

Link to the tool git repo: [libinput-config](https://gitlab.com/warningnonpotablewater/libinput-config)

We need to build, install the tool from the source code and then do:
1. Create a new file "/etc/libinput.conf"
2. Add the content given below to that file
```
override-compositor=enabled
scroll-factor=0.2
```

# Customize theme
We need to install a tool to set the theme for both GTK3 and GTK4 apps.

Link to the tool: [Evolve 1.2](https://www.patreon.com/posts/evolve-v1-2-98779456?l=it)