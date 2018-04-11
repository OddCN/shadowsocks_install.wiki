# 1
进入vultr的VPS控制面板，进入view console

点击右上角的Send CtrlAltDel重启VPS，当然你也可以手动重启或者reboot

# 2

一旦引导过程开始，按ESC键调出GRUB引导提示。

进入GRUB引导以后点击E键编辑第一个引导

# 3

找到kernel行（用“linux16”开头），把ro改成rw init=/sysroot/bin/sh 

按Ctrl-X或F10来引导单用户模式。

# 4

`chroot /sysroot`

`passwd`

接着输入新密码就行了，默认密码是隐藏的看不见

再输入一遍密码

重新启动系统：reboot -f。

完成！