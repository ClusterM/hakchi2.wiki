Since version 2.30 you can turn your SNES Mini into NES Mini/Famicom Mini and vice-versa on the fly!

![Multiboot](http://clusterrr.com/dump/hakchi2_multiboot.jpg)

It's easy to do. First of all, you need firmware image (NAND-B partition image) of target console (don't confuse it with kernel image!). So if you want to boot NES Mini image on SNES Mini you need firmware image of NES Mini. Usually it has "*.hsqs*" extension. It's not legit to share it on the net because it contains games and other copyrighted data. You can dump it yourself using "*Kernel -> Dump decrypted NAND-B partition*" command in menu. 

![Dumping NAND-B](http://clusterrr.com/dump/dump_nandb.png)

Of course you need real console to do it. So if you want to boot NES Mini on SNES Mini, you need to dump decrypted NAND-B  partition image from NES Mini. Probably you don't have NES Mini if you want to do it, so you can just find this image on torrents or ask your friends with target console to dump it.

Add this "*.hsqs*" file as usual game: via "*Add more games*" button or just drag'n'drop it on hakchi2 window.

![.hsqs added](http://clusterrr.com/dump/hakchi2_hsqs_added.png)

You can rename it or assign image to it, just like with any game.

![.hsqs added](http://clusterrr.com/dump/hakchi2_hsqs_added2.png)

Please note that command line **must** begin with "*/bin/hsqs*".

Now, sync. It should work already.

![Multiboot](http://clusterrr.com/dump/hakchi2_multiboot.jpg)

But you want to customize your virtual console too, isn't it? At least you should add shortcut to return to original firmware. To do it select your **target** console using menu:

![Console type](http://clusterrr.com/dump/hakchi2_console_type.png)

So if you have SNES Mini and want to boot NES Mini firmware on it, select "*NES Mini*" in menu. Now you can customize games for target console. You can add any games as usual.

![Other console mode](http://clusterrr.com/dump/hakchi2_nes_mini.png)

But first of all, do right click on games list and select "*Create custom command*".

![Other console mode](http://clusterrr.com/dump/hakchi2_custom_command.png)

Now type into command line field "*/bin/hsqs auto*" (without quotes). This command will return your console to original firmware. Also you can change name and image for this menu item.

![Other console mode](http://clusterrr.com/dump/hakchi2_return.png)

Connect your console to PC, turn it on, wait for green icon in lower left corner and sync. Now you can switch back to original firmware.

![Return icon](http://clusterrr.com/dump/hakchi2_return.jpg)

That's all! Now you can switch between different consoles and customize every virtual console individually.

Please note:
- All consoles/firmwares shares additional modules, so you don't need to install them multiple times.
- All consoles/firmwares shares same configuration with one exception: global command line arguments.