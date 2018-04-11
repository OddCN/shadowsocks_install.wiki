
# 重新设置root密码

https://jitui.org/archives/78

进入vultr的VPS控制面板，进入view console

![img](https://jitui.org/wp-content/uploads/2016/12/11.png)

点击右上角的Send CtrlAltDel重启VPS，当然你也可以手动重启或者reboot

![img](https://jitui.org/wp-content/uploads/2016/12/2..png)

一旦引导过程开始，按ESC键调出GRUB引导提示。

进入GRUB引导以后点击E键编辑第一个引导

找到kernel行（用“linux16”开头），改ro到rw init=/sysroot/bin/sh

![img](https://jitui.org/wp-content/uploads/2016/12/4.png)

更改后：

![img](https://jitui.org/wp-content/uploads/2016/12/5.png)

按Ctrl-X或F10来引导单用户模式。

![img](https://jitui.org/wp-content/uploads/2016/12/6.png)

用命令访问系统：chroot /sysroot。

运行passwd更改根密码。

![img](https://jitui.org/wp-content/uploads/2016/12/7.png)

接着输入新密码就行了，默认密码是隐藏的看不见

重新启动系统：reboot -f。

完成！