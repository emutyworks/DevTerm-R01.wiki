## Create OS image
* [Clockwork OS download](http://dl.clockworkpi.com/)
* [Create DevTerm R01 OS image from scratch](https://github.com/clockworkpi/DevTerm/wiki/Create-DevTerm-R01-OS-image-from-scratch)
* [Debian on Devterm R-01](https://www.stewarts.org.uk/project/debianondevtermr01/)
* [cuu/last_linux-5.4](https://github.com/cuu/last_linux-5.4)

Patch
* [DevTerm/Code/kernel](https://github.com/clockworkpi/DevTerm/tree/main/Code/kernel)
* [DevTerm/Code/patch/d1](https://github.com/clockworkpi/DevTerm/tree/main/Code/patch/d1)

## Schematics
* [LCD panel ICNL9707 Datasheet](https://github.com/clockworkpi/DevTerm/blob/main/Schematics/ICNL9707_Datasheet.pdf)
* [clockwork_Mainboard_V3.14_Schematic.pdf](https://github.com/clockworkpi/DevTerm/blob/main/Schematics/clockwork_Mainboard_V3.14_Schematic.pdf)
* [DevTerm_Ext_Schematic Mainboard_V3.14_Schematic pdf](https://github.com/clockworkpi/DevTerm/blob/main/Schematics/clockwork_Mainboard_V3.14_Schematic.pdf)

## Tools
* [JOE](https://joe-editor.sourceforge.io/)  
JOE is a full featured terminal-based screen editor.
* [balenaEtcher](https://www.balena.io/etcher/)  
Flash OS images to SD cards & USB drives, safely and easily.
* [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)  
A Windows tool for writing images to USB sticks or SD/CF cards.

## Tips
```
- Do this if you don't see the cursor in the CLI.  
printf '\033[?24;64c'
```
https://forum.clockworkpi.com/t/ro1-no-software-cursor-displayed-on-fbcon/8659/11
