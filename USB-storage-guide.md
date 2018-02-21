Since version 2.30 you can use external USB storage to expand game storage.
What you need:
* Powered Micro USB OTG cable, you can buy it or made it by yourself (guide: https://forum.xda-developers.com/showthread.php?t=1828032)
* Some USB storage device: USB flash, USB hard drive or cardreader
* Good power supply, it's not recommended to power up your NES/SNES mini from TV, PC or other source

First of all, if you just updated to version 2.30, make sure that you installed latest custom kernel:

![Custom kernel](http://clusterrr.com/dump/hakchi2_custom_kernel.png)

Next, enable USB host in settings.

![USB host](http://clusterrr.com/dump/hakchi2_usb_host.png)

After it sync games at least once to save settings or just click on "Save settings".

![Save settings](http://clusterrr.com/dump/hakchi2_save_settings.png)

Now you can disconnect NES/SNES Mini from PC. From this point you need to connect it to PC only to change settings or mods installation.

Add/select/customize games as usual. Now you can ignore progress bar in the bottom. You can add as many games as you want, the only limit is the size of your USB drive.

![Games size](http://clusterrr.com/dump/hakchi2_games_size2.png)

To sync games connect your USB drive to PC. It must be formatted to FAT32 or NTFS. NTFS is better but FAT32 driver is more stable. Then click on "Sync games" button while holding shift key.

![Sync USB](http://clusterrr.com/dump/hakchi2_sync_usb2.png)

In next dialog select your USB drive, press OK and wait.

Now you can connect USB drive to NES/SNES Mini using OTG cable. It should work. Please note that first boot time after sync can be much longer.

Optionally you can create "saves" folder inside "hakchi" folder on your USB drive, so all save-states and configs will be saved there.